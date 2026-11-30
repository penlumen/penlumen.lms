# Penlumen Learn (LMS)

The **Learning Management System** for schools that use
[Penlumen School](../sms): lessons, assignments and course materials for each
class. Teachers publish notes, videos and files by subject and week; students
work through them, hand in assignments and see their teacher's feedback; marked
assignments can count towards the CA column of the report card.

Written in **Java**.

Penlumen School is the hub, as for [Exams (AMS)](../ams): people sign in
through it (OpenID Connect), the LMS reads students, staff, classes, subjects
and terms from it, and can write assignment scores back to it.
[`sms/docs/integrations.md`](../sms/docs/integrations.md) is the contract.

## Status

Not started: this folder holds the plan. In the school portal it's already in
the app catalog as `lms` (School Settings › Integrations), with its own client
ID and secret.

## What it does

- **Courses:** one per class and subject, from Penlumen School (a class's
  `subjects`, and the teacher in `subject_teachers`). Nothing to set up by
  hand; a teacher sees the subjects they teach.
- **Lessons:** organised by term and week (terms from Penlumen School).
  Formatted text with pictures, files (PDF, slides, worksheets), links and
  video (uploaded, or YouTube and similar). Lessons can be drafts, published
  now, or published on a date.
- **Assignments:** instructions, attachments, due date and marks. Students hand
  in text, photos or files; late hand-ins are marked as late. Teachers mark
  with a score and comments, and can send scores to the CA column of the
  report (Scores API, `results.write`), the same way Exams does.
- **Progress:** which students opened each lesson and handed in each
  assignment, per class, for the teacher and for administrators.
- **Announcements:** to a class or a subject, shown to its students.
- **Notifications:** new lesson, assignment due, feedback ready.
- **Works offline-friendly:** pages are light and files are cached, for
  schools with slow internet.

Students and staff only: parents use the school portal.

## Connecting to Penlumen School

| What                       | How                                                                 |
| -------------------------- | ------------------------------------------------------------------- |
| Sign-in                    | OpenID Connect, authorization code with PKCE, at `{issuer}`         |
| School data                | Data API with a client credentials token (`school.read`)            |
| Assignment scores          | Scores API (`results.write`), one `source_id` per assignment        |
| Changes in Penlumen School | Webhooks (`student.*`, `class.*`, `staff.*`), signed with a secret  |

The LMS keeps its own copy of students, staff, classes and terms (synced on
start, every few minutes and on webhooks), so it keeps working when Penlumen
School is down.

## Stack (planned)

- **Java 21** (LTS) and **Spring Boot 3**: Spring Web, Spring Security
  (OAuth2 client for sign-in, resource calls with client credentials), Spring
  Data JPA.
- **PostgreSQL**, with **Flyway** migrations.
- Server-rendered pages with **Thymeleaf** and Tailwind, like Exams; a little
  JavaScript where it helps (uploads, the editor).
- Files on disk or S3-compatible storage.
- Build with **Maven** (or Gradle), packaged as one runnable jar and a Docker
  image.

## First milestone

1. Spring Boot app that signs in through Penlumen School and shows the
   signed-in person's courses.
2. Sync of classes, subjects, staff and students (Data API and webhooks).
3. Lessons: create, publish, view.
4. Assignments: hand in, mark, send the score to the report card.

## Running it locally

Not yet. Once the app exists: Java 21 and a local Penlumen School (see
`sms/docs/integrations.md` › Running locally), then

```bash
./mvnw spring-boot:run
```
