<div align="center">

# 🏫 School Management System

**A console school management app in pure Java — six design patterns working together in one application.**

Final project for the *Software Design Patterns* course at Astana IT University.

![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-success?style=for-the-badge)
![Design Patterns](https://img.shields.io/badge/design%20patterns-6-8A2BE2?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-0078D6?style=for-the-badge)

![Interface](https://img.shields.io/badge/interface-console-black?style=flat-square&logo=gnometerminal&logoColor=white)
![Storage](https://img.shields.io/badge/storage-file%20snapshots-blue?style=flat-square)
![Tests](https://img.shields.io/badge/tests-13%20suites-brightgreen?style=flat-square)
![Last commit](https://img.shields.io/github/last-commit/adilzhandev/school-management-system?style=flat-square)
![Code size](https://img.shields.io/github/languages/code-size/adilzhandev/school-management-system?style=flat-square)

[Quick start](#-quick-start) •
[Patterns](#-design-patterns) •
[Architecture](#-architecture) •
[Features](#-features) •
[Team](#-team)

</div>

---

## 📖 About

A school management application for a single operator: create students, teachers and
administrators, build courses, enroll students, record grades and attendance, and export
student reports. It uses **only the JDK standard library**: no framework, no external
database, no third-party dependencies.

## 🚀 Quick start

Install **JDK 17 or newer** and run from the project directory (same commands on every OS):

```bash
java Run.java          # compile and start the interactive menu
java Run.java demo     # reproducible demo of all six patterns (does not touch saved data)
java Run.java test     # compile and run the test suite (school.AllTests)
java Run.java build    # compile into ./out without starting
```

In **IntelliJ IDEA**: choose a JDK 17+, open the included module, and run `school.Main`
(app) or `school.AllTests` (tests). `src` is the production root and `tests` the test root.

## 🧩 Design patterns

| Pattern | Type | Implementation | Author |
| --- | --- | --- | --- |
| **Factory Method** | Creational | `UserFactory` → `StudentFactory`, `TeacherFactory`, `AdminFactory` | [@Nurlan-byte](https://github.com/Nurlan-byte) |
| **Builder** | Creational | `CourseBuilder` builds an immutable, validated `Course` | [@Asylstyle](https://github.com/Asylstyle) |
| **Facade** | Structural | `SchoolFacade` coordinates enrollment, grading, events and reports | [@adilzhandev](https://github.com/adilzhandev) |
| **Decorator** | Structural | `AttendanceReportDecorator`, `CommentsReportDecorator` extend `BasicStudentReport` | [@adilzhandev](https://github.com/adilzhandev) |
| **Strategy** | Behavioral | `PointsGradeStrategy`, `WeightedGradeStrategy` implement `GradeStrategy` | [@Asylstyle](https://github.com/Asylstyle) |
| **Observer** | Behavioral | `EventPublisher` notifies `NotificationCenter` and `ActivityLogObserver` | [@Nurlan-byte](https://github.com/Nurlan-byte) |

Detailed explanations: [Factory Method & Observer](docs/nurlan-patterns.md) ·
[Builder & Strategy](docs/asyl-patterns.md) · [Facade & Decorator](docs/adil-patterns.md) ·
[Defense walkthrough](docs/defense-demo.md)

## 🏗 Architecture

```mermaid
flowchart LR
    UI[Console menu] --> F[SchoolFacade<br/><i>Facade</i>]
    F --> UF[UserFactory<br/><i>Factory Method</i>]
    F --> CB[CourseBuilder<br/><i>Builder</i>]
    F --> GS[GradeStrategy<br/><i>Strategy</i>]
    F --> EP[EventPublisher<br/><i>Observer</i>]
    EP --> NC[NotificationCenter]
    EP --> AL[ActivityLogObserver]
    F --> R[StudentReport<br/><i>Decorator</i>]
    R --> EX[TXT / CSV export]
    F --> ST[(File snapshot)]
```

```text
Run.java                       Build / test / run launcher
src/school/Main.java           Application entry point
src/school/ui/                 Console menu and input handling
src/school/users/              User profiles and factories
src/school/courses/            Course and builder
src/school/grades/             Assessments and grading strategies
src/school/notifications/      Events and observers
src/school/application/        Facade, enrollment, attendance, demo data
src/school/reports/            Reports, decorators, TXT/CSV export
src/school/storage/            Snapshot persistence and file lock
src/school/validation/         Shared validation and storage limits
tests/school/                  Dependency-free test suite
docs/                          Pattern and storage documentation
```

## ✨ Features

- 👤 Create and list students, teachers and administrators
- 📚 Build courses with a teacher, schedule, capacity and grading scheme
- 📝 Enroll students; duplicate enrollment and capacity overflow are rejected
- 🎯 Record, edit and calculate grades (points-based or weighted)
- 📅 Track attendance
- 🔔 Notifications for students and teachers plus an independent activity log
- 📄 Student reports with optional attendance and comment sections, exported as TXT or CSV
- 💾 Automatic saving to a file snapshot, or a `--memory` mode with no saving

<details>
<summary><b>Detailed usage: modes, menu, grading and storage rules</b></summary>

### Application modes

```text
java Run.java --memory
java Run.java --data "data/my-school.properties"
java Run.java --help
```

The default snapshot is `data/school.properties`. Successful changes are saved
automatically, and the menu also provides **Save** and **Save and exit** actions.
`--memory` keeps all data only until the program exits. `--data` selects another
snapshot file. A missing file starts an empty school; an invalid existing file
is reported rather than replaced with an empty school.

After compiling, the application can also be started directly:

```text
java -cp out school.Main --memory
```

### What the menu can do

- Create and list students, teachers, and administrators.
- Build courses with a teacher, schedule, capacity, and grading scheme.
- Enroll students and view course rosters; duplicate enrollment and capacity
  violations are rejected.
- Add assessment results, edit an existing assessment by its stable ID (menu **15**),
  calculate final grades, and record attendance.
- View student/teacher notifications and an independent activity log.
- Compose a student report with optional attendance and teacher-comment sections.
- Export the report as UTF-8 TXT or CSV (menu **16**).
- Load sample data into an empty school for an interactive demonstration.

This is a **single-operator educational application**. User roles describe school
profiles; there is no login system or authentication. Each new grade is another
assessment. Editing replaces its category, points and/or comment while preserving
its ID, student and course. Blank edit fields keep their existing values;
`/clear` removes the comment. Successful corrections recalculate results and
notify the student and teacher. Attendance replaces an existing entry for the
same student, course, and date.

Invalid field values are requested again without discarding earlier answers.
Enter `/cancel` at any prompt to return to the menu without applying the action.
Memory mode explicitly reports that saving school data is unavailable; report
export still works.

TXT exports match the chosen on-screen report. CSV exports contain a student
row, course summaries and the selected attendance/comment rows. Existing files
are never overwritten: choose a new destination for each export. See
[storage and export details](docs/storage.md) for format and capacity rules.

Points grading uses total earned points divided by total possible points.
Weighted grading applies the configured category percentages; categories without
grades contribute **zero** until graded. Category weights must total 100%.

### Storage

Snapshots are UTF-8 Java Properties files. A session holds an exclusive lock on a
stable `.lock` sidecar so another application instance cannot open the same data
file concurrently. The sidecar remains after exit; its presence does not mean a
lock is still held. Saving replaces the snapshot through a temporary file, using
an atomic move where supported. Notifications and activity logs are reconstructed
from the current saved grade records when loading; the history of individual
corrections is session-only. Version 1 snapshots are read and migrated to version
2, which stores stable grade IDs, on the next successful save.

See [storage and export details](docs/storage.md).

</details>

## 👥 Team

| | Member | Patterns |
| --- | --- | --- |
| <img src="https://github.com/adilzhandev.png" width="40"> | [Adilzhan Kuandykov](https://github.com/adilzhandev) | Facade, Decorator |
| <img src="https://github.com/Asylstyle.png" width="40"> | [Assylzhan Amangeldi](https://github.com/Asylstyle) | Builder, Strategy |
| <img src="https://github.com/Nurlan-byte.png" width="40"> | [Yussupov Nurlan](https://github.com/Nurlan-byte) | Factory Method, Observer |

<div align="center">

Made at **Astana IT University** · Software Design Patterns · 2026

</div>
