# Penlumen Learn (LMS)

The **Learning Management System**: lessons, course materials and
assignments for each class and subject. Teachers publish notes, videos and
files week by week; students work through them, hand in assignments and get
feedback; marked assignments can count towards the CA column of the report
card.

| | |
|---|---|
| **Language** | Java 21 (LTS) |
| **Framework** | Spring Boot 3 (Web MVC, Security, Data JPA) |
| **Database** | PostgreSQL, with Flyway migrations |
| **Pages** | Server-rendered with Thymeleaf and Tailwind |
| **Runs as** | One runnable jar, or a Docker image |
| **Status** | Planned. This README is the plan |
| **Repository** | `penlumen/penlumen.lms` |

Learn connects to [Penlumen School](https://github.com/penlumen/penlumen.sms), like [Exams](https://github.com/penlumen/penlumen.aes). People sign
in through the school portal, Learn copies the school's people, classes,
subjects and terms from it, and assignment scores go to its report cards.
[`sms/docs/integrations.md`](https://github.com/penlumen/penlumen.sms/blob/master/docs/integrations.md) is the contract.
It's already in Penlumen School's catalog as `lms` (**School Settings ›
Integrations**).

---

## What it does

**For teachers**

- **Courses with no setup:** one course per class and subject, from Penlumen
  School (each class's subjects and their teachers). A teacher sees the
  subjects they teach.
- **Lessons by term and week:** formatted text with pictures, files (PDF,
  slides, worksheets), links and video (uploaded, or YouTube and similar).
  Each lesson is a draft, published now, or published on a date.
- **Assignments:** instructions, attachments, due date and marks. Late
  hand-ins are marked as late. Marking adds a score and comments.
- **Scores to the report:** marked assignments can go to the CA column
  (Scores API), as Exams' do.
- **Announcements** to a class or subject.

**For students**

- This week's lessons for each subject, with what's new and what's due.
- Hand in text, photos (from a phone's camera) or files, and read feedback.
- Notifications: new lesson, assignment due soon, feedback ready.

**For administrators**

- **Progress by class:** who opened each lesson and handed in each
  assignment.
- **Gaps:** courses with no lessons yet this term.

**For schools with slow internet**

- Light pages, cached files, and videos that can be kept on the school's own
  server.

Learn is for students and staff only. Parents use the school portal.

---

## Running it in production

### Hosted by Penlumen

Planned: Penlumen runs Learn next to a hosted school portal, and the school
only switches it on under **School Settings › Integrations**.

### Self-hosted on a server

Planned: the Docker image (or the jar) on a Linux server behind HTTPS
(`learn.school.ng`), with PostgreSQL and S3-compatible storage for files. It
has the same shape as Penlumen School's self-hosted set-up:

```bash
docker compose up -d
```

### On a school computer

Planned: one download with a settings page on first run, like Exams, for
schools that want lessons and files on their own network. Files are kept on
that computer's disk.

---

## Running it locally

Planned steps, once the app exists. You'll need Java 21 and Docker.

1. **Start Postgres.**

   ```bash
   docker run -d --name learn-db -e POSTGRES_USER=learn -e POSTGRES_PASSWORD=learn \
     -e POSTGRES_DB=penlumen_lms -p 5434:5432 postgres:16
   ```

2. **Run Penlumen School** (see
   [`sms/README.md`](https://github.com/penlumen/penlumen.sms#running-it-locally)) and connect Learn
   in its **School Settings › Integrations › Learn**, with
   `http://localhost:8081/login/oauth2/code/penlumen` as the redirect URI.

3. **Start Learn.**

   ```bash
   ./mvnw spring-boot:run
   ```

Open http://localhost:8081.

---

## Settings

Planned. Read from environment variables or `application.properties`.

| Setting | Default | What it is |
|---|---|---|
| `SERVER_PORT` | `8081` | Where Learn listens |
| `LMS_BASE_URL` | `http://localhost:8081` | The address people use (sign-in redirects, links) |
| `LMS_TIMEZONE` | `Africa/Lagos` | The school's time zone, for publish and due times |
| `DATABASE_URL` | `jdbc:postgresql://localhost:5434/penlumen_lms` | PostgreSQL address |
| `DATABASE_USER`, `DATABASE_PASSWORD` | `learn`, `learn` | PostgreSQL account |
| `STORAGE` | `disk` | Where files go: `disk` or `s3` |
| `STORAGE_PATH` | `./files` | Folder for files, with `disk` |
| `S3_ENDPOINT`, `S3_BUCKET`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` | | S3-compatible storage, with `s3` |
| `SMS_ISSUER` | | Penlumen School's sign-in issuer: its `API_PUBLIC_URL` + `/api/v1/oidc` |
| `SMS_CLIENT_ID`, `SMS_CLIENT_SECRET` | | From **School Settings › Integrations › Learn** |
| `SMS_WEBHOOK_SECRET` | | Checks Penlumen School's webhooks |

---

## Integrations

| What | How |
|---|---|
| Sign-in | OpenID Connect, authorization code with PKCE, at `SMS_ISSUER` |
| School data | Data API with a client credentials token (`school.read`) |
| Scores | Scores API (`results.write`), one `source_id` per assignment |
| Changes in Penlumen School | Webhooks (`student.*`, `class.*`, `staff.*`), signed with `SMS_WEBHOOK_SECRET` |

Learn keeps its own copy of students, staff, classes, subjects and terms
(synced on start, every few minutes and on webhooks), so it keeps working
when Penlumen School is down. Penlumen School stays the master for people.

---

## Architecture

```
                 ┌──────────────────────────────┐
  Browsers ─────▶│   Learn (Spring Boot)        │
  (staff,        │                              │
   students)     │  pages      Thymeleaf        │
                 │  courses, lessons,           │──────▶ PostgreSQL
                 │  assignments, marking        │
                 │  school sync, scores         │──────▶ Files (disk or S3)
                 └──────┬───────────────▲───────┘
      sign-in, Data API,│               │ webhooks
      Scores API        ▼               │
                     ┌──────────────────┴───┐
                     │   Penlumen School    │
                     └──────────────────────┘
```

- **A modular monolith:** one application and one database, with packages by
  feature. A school's load fits easily in one process, and one jar is easy to
  run.
- **Its own copy of the school,** synced from Penlumen School, so Learn works
  when the portal is down.
- **Server-rendered pages,** with a little JavaScript where it helps (the
  editor, uploads, notifications): fast on cheap phones and slow networks,
  with no separate front-end build.
- **Files behind one storage interface:** disk on a school computer, S3 on a
  server. Downloads are checked against who may see them.
- **Scores sent in the background** and retried until Penlumen School
  accepts them. Each assignment has a stable `source_id`, so sending again
  updates rather than duplicates.

### Main data

| Table | What it holds |
|---|---|
| `classes`, `subjects`, `terms`, `people` | The copy of Penlumen School, with each record's Penlumen UUID |
| `courses` | A class and subject, with its teachers |
| `lessons` | Course, term, week, title, body, status and publish time |
| `attachments` | Files and links of a lesson or assignment |
| `assignments` | Course, instructions, due date, marks, whether it counts to CA |
| `submissions` | A student's hand-in: text, files, when, and whether late |
| `marks` | Score, comments, who marked it, and whether it was sent to the report |
| `lesson_views` | Who opened what, for progress |
| `announcements`, `notifications` | Messages to classes and people |

---

## Project layout

Planned:

```
pom.xml
src/main/java/com/penlumen/learn/
  LearnApplication.java
  config/           security, OIDC, storage, scheduling
  school/           the copy of Penlumen School: sync, webhooks, Data API client
  course/           courses and who teaches them
  lesson/           lessons, weeks, publishing
  assignment/       assignments, hand-ins, marking
  score/            sending marks to report cards (Scores API)
  progress/         progress pages
  notify/           announcements and notifications
  storage/          files on disk or S3
  web/              shared page parts, error pages
src/main/resources/
  templates/        Thymeleaf pages
  static/           CSS and small scripts
  db/migration/     Flyway migrations (V1__init.sql, …)
src/test/java/…     unit and end-to-end tests
```

---

## Development

Planned:

| Command | What it does |
|---|---|
| `./mvnw spring-boot:run` | Runs Learn on http://localhost:8081 |
| `./mvnw verify` | Builds and runs all tests |
| `./mvnw package` | Builds the runnable jar in `target/` |
| `docker build -t penlumen-learn .` | Builds the Docker image |

Tests use JUnit 5, Spring Boot Test and **Testcontainers** (a real Postgres),
with a fake Penlumen School for the end-to-end tests, as Exams does. CI runs
`./mvnw verify` on every push.

---

## Status and plan

Planned: nothing is built yet.

| Phase | What's in it | Done when |
|---|---|---|
| **0. Skeleton** | Spring Boot app, Postgres and Flyway, CI, Docker image | `./mvnw verify` passes in CI |
| **1. Sign-in and sync** | Sign in through Penlumen School; copy classes, subjects, terms, staff and students (Data API, webhooks, regular sync) | A teacher signs in and sees their courses |
| **2. Lessons** | Lessons by term and week, the editor, uploads, video links, publishing now or on a date | Students in a class open its lessons |
| **3. Assignments** | Hand in text, photos or files; late hand-ins; marking with comments | A teacher marks a class's hand-ins |
| **4. Scores** | Send marked assignments to the report's CA column | Scores appear on report cards |
| **5. Progress and notices** | Progress pages, announcements, notifications in the app and by email | Administrators see progress by class |
| **6. Running at schools** | Hosted and self-hosted releases; a school-computer download with a settings page | A school runs it with no IT help |

Later: quizzes (or a link to an Exams test), a discussion per lesson, lesson
templates shared between teachers, and offline downloads for students.
