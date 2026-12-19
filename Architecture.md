# Architecture

AESS follows a layered MVC design. The five main Java packages map directly to the layers described in the Design Document.

## Package overview

| Package | Layer | Responsibilities |
|---|---|---|
| `edu.ieu.se302.examscheduler` | Entry point | `AessApp` (JavaFX `Application` subclass), `AppLauncher` (plain `main` for jpackage) |
| `model` | Domain model | Immutable-ish data classes shared across all layers |
| `persistence` | Persistence | File parsers and JSON serialization / deserialization |
| `service` | Business logic | Conflict-graph building, scheduling engine, room assignment, constraint checking, relaxation analysis |
| `ui` | Presentation | JavaFX controllers, FXML views, view-data builders |
| `util` | Utilities | File-system path resolution (`AppPaths`), user-facing string catalogue (`Messages`) |

---

## Key classes

### model

| Class | Purpose |
|---|---|
| `Schedule` | The root result object: a list of `Exam` objects plus validity flag. Only `ConstraintChecker` may call `setValid`. |
| `Exam` | One exam: a `Course`, a `TimeSlot`, and a list of `ExamAssignment` objects (one per classroom used). |
| `ExamAssignment` | Maps one classroom to its assigned student subset for a given exam. |
| `ExamPeriod` | The configured exam window: start date, number of days, available slots and their start times per day. |
| `TimeSlot` | A specific date + slot-index + start-time combination. |
| `Classroom` / `Course` / `Student` | Simple value objects with optional metadata (building block/floor for `Classroom`, priority for `Course`). |

### persistence

| Class | Purpose |
|---|---|
| `ClassroomFileParser` | Parses the semicolon/colon-delimited classroom file. |
| `EnrollmentFileParser` | Parses the bracket-based course enrollment file. |
| `ReferenceListParser` | Parses optional student and course reference lists. |
| `ScheduleRepository` | Saves a `Schedule` to JSON (`saveSchedule`), loads and deserializes it (`loadSchedule`), and exports to CSV (`exportToCsv`). Uses Gson. |
| `FileFormatException` | Checked exception carrying the file name and line number of a parse error. |

### service

| Class | Purpose |
|---|---|
| `DataImporter` | Orchestrates all four parsers in one all-or-nothing transaction. |
| `ConflictGraphBuilder` | Builds a `ConflictGraph` from enrollment data: nodes = courses, edges = shared students. |
| `SchedulerEngine` | Runs the depth-first backtracking search with a pre-feasibility check. Returns a `SchedulingResult`. |
| `RoomAssigner` | Assigns classrooms to a time-slot assignment, respecting capacity and the optional same-floor constraint. |
| `ConstraintChecker` | The sole authority for calling `Schedule.setValid`. Checks all FR8/FR9/OFR1 rules; produces a `ValidationReport`. |
| `RelaxationPolicy` | Analyses an infeasible result and suggests concrete changes to the exam period. |
| `ScheduleOptimizer` | **Stub — not implemented.** Would apply an `OptimizationGoal` to an already-valid schedule. |

### ui

| Class | Purpose |
|---|---|
| `MainController` | Root controller for `MainView.fxml`. Owns the committed `ImportedData`, `ExamPeriod`, and `validatedSchedule`. Submits generation, open, and comparison tasks to a background `ExecutorService`. |
| `ImportController` | Drives the import dialog. |
| `PeriodSettingsController` | Drives the period-settings dialog including unavailability blocks. |
| `ClassroomViewController` | `TimetableView` for the Classroom tab. Uses `ViewRows.classroomRows()`. |
| `StudentViewController` | `TimetableView` for the Student tab. Uses `ViewRows.studentRows()`. |
| `CourseViewController` | `TimetableView` for the Course tab. Uses `ViewRows.courseRows()`. |
| `DayViewController` | `TimetableView` for the Day / slot tab. Uses `ViewRows.dayRows()`. |
| `HelpController` | Loads `docs/help/index.html` into a JavaFX `WebView`. |
| `ComparisonController` | Presents alternative timetables found by a background search. |
| `ViewRows` | Pure static data builders (no JavaFX types) for the four views. Testable without a JavaFX toolkit. |
| `TimetableView` | Interface implemented by all four view controllers; wired to the main controller's `ObjectBinding<Schedule>`. |

### util

| Class | Purpose |
|---|---|
| `AppPaths` | Resolves `%LOCALAPPDATA%\AESS\`, the installation root, and the Help file path consistently across dev-mode and packaged-mode runs. |
| `Messages` | Loads user-facing strings from `ui/labels.properties`. All user-visible text lives here (NFR3). |

---

## Data-flow diagram

```mermaid
flowchart LR
    A[Classroom file\nEnrollment file\nReference lists] --> B[DataImporter\nClassroomFileParser\nEnrollmentFileParser\nReferenceListParser]
    B --> C[ImportedData]
    C --> D[ConflictGraphBuilder]
    D --> E[ConflictGraph]
    E --> F[SchedulerEngine\nbacktracking search]
    F --> G[RoomAssigner\nroom allocation]
    G --> H[ConstraintChecker\nvalidation]
    H -->|valid| I[Schedule\nisValid=true]
    H -->|invalid| J[Error report\nRelaxationPolicy]
    I --> K[MainController\npublishes schedule]
    K --> L[ClassroomViewController]
    K --> M[StudentViewController]
    K --> N[CourseViewController]
    K --> O[DayViewController]
    I --> P[ScheduleRepository\nJSON save / CSV export]
```

---

## Threading model

All long-running operations (generation, open/validate, comparison search) run inside a `javafx.concurrent.Task` submitted to a single-thread `ExecutorService` (`worker`). The JavaFX Application Thread is never blocked. `MainController` calls `refreshCommands()` on task start and completion to enable/disable UI controls.
