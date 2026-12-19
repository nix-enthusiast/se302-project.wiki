# Testing

Run the full test suite with:

```bash
mvn clean verify
```

Expected result: **203 tests, 0 failures, 0 errors, 0 skipped**.

---

## Tests by class

| Test class | Tests | Area |
|---|---|---|
| `EndToEndTest` | 4 | Full pipeline: import → generate → validate → save → reload |
| `ClassroomFileParserTest` | 5 | Classroom file parsing, error cases |
| `EnrollmentFileParserTest` | 5 | Enrollment file parsing, error cases |
| `ReferenceListParserTest` | 6 | Reference list parsing, cross-check errors |
| `ScheduleRepositoryTest` | 5 | JSON save/load round-trip, CSV export |
| `ConflictGraphBuilderTest` | 9 | Conflict graph construction from enrollment data |
| `ConstraintCheckerTest` | 25 | All FR8/FR9/OFR1 rules, valid and invalid schedules |
| `DataImporterTest` | 4 | All-or-nothing import transaction |
| `PartialTimetableTest` | 7 | Internal scheduling state during search |
| `RelaxationPolicyTest` | 9 | Infeasibility detection and relaxation suggestions |
| `RoomAssignerTest` | 11 | Room allocation, capacity, same-floor constraint |
| `SchedulerEngineTest` | 23 | Feasibility check, successful generation, cancellation, search limits |
| `ValidationReportTest` | 8 | `ValidationReport` aggregation and querying |
| `ViolationTest` | 6 | `Violation` construction and message formatting |
| `SkeletonTest` | 1 | Build sanity check |
| `GenerationWorkflowTest` | 14 | UI integration: generate, adjust period, compare alternatives |
| `InputWorkflowTest` | 7 | UI integration: import and period-settings dialogs |
| `ViewDataTest` | 11 | `ViewRows` data builders (no JavaFX toolkit required) |
| `ViewsWorkflowTest` | 16 | UI integration: all four timetable views via headless JavaFX |
| `AppPathsTest` | 9 | Path resolution in dev-mode and packaged-mode |
| `MessagesTest` | 18 | Every user-facing key present in `labels.properties`, no blank values |
| **Total** | **203** | |

---

## Test categories

**Unit tests** (no JavaFX toolkit required): `model`, `persistence`, `service`, `util`, and `ViewDataTest`. These run fast and can be executed in any environment.

**UI integration tests** (require a headless JavaFX toolkit): `GenerationWorkflowTest`, `InputWorkflowTest`, `ViewsWorkflowTest`. These use the JavaFX test harness and are slower (5–15 seconds each) but exercise real controller and FXML wiring.

**End-to-end test**: `EndToEndTest` exercises the complete pipeline with real file I/O and a temporary directory.

---

## Sample datasets

Tests use two main data sets defined in `src/test/resources/sample/`:

| Dataset | Courses | Classrooms | Outcome |
|---|---|---|---|
| Feasible (10-day period) | Several with shared students | Multiple rooms | `SchedulerEngine` finds a valid timetable; `ConstraintChecker` confirms validity. |
| Infeasible (5-day period) | Same data, too few slots | Same rooms | `SchedulerEngine` pre-check detects infeasibility before full search. |

`ConstraintCheckerTest` builds synthetic `Schedule` objects in-memory to test each rule in isolation without needing the scheduler.

---

## Running a subset

Run only the service-layer tests:

```bash
mvn test -Dtest="**/service/*Test"
```

Run only the UI integration tests:

```bash
mvn test -Dtest="GenerationWorkflowTest,InputWorkflowTest,ViewsWorkflowTest"
```
