# Scheduling Rules

## Hard rules (always enforced)

Every generated timetable is independently validated by `ConstraintChecker` before it can be displayed, saved, or exported. The following rules are **never** relaxed.

### FR8 — Room and slot constraints

| Rule | Detail |
|---|---|
| One exam per course | Every imported course has exactly one exam; all enrolled students sit it in the same time slot. |
| Available slots only | Exams are placed only in slots within the configured exam period. |
| Room capacity | No classroom is assigned more students than its declared seating capacity. |
| Room exclusivity | No classroom holds two exams in the same time slot. |
| One room per student | Every enrolled student is assigned to exactly one specific classroom for each exam. Large courses are split across multiple classrooms in the same slot. |

### FR9 — Student conflict constraints

| Rule | Detail |
|---|---|
| No simultaneous exams | No student is scheduled for two exams in the same time slot. |
| No consecutive-slot exams | On any given day, at least one full free slot must separate any two exams of the same student. The last slot of one day and the first slot of the next day are **not** considered consecutive. |
| Maximum two exams per day | No student is assigned more than two exams on any single calendar day. |

### OFR1 — Same block and floor (optional, default off)

When enabled in **Schedule → Scheduling Options**, all classrooms assigned to a split exam (a course spread across multiple rooms) must share the same building block and floor. This requires that every classroom ID in the import file encodes block and floor in its name (for example `C203` = block C, floor 2). The option is automatically disabled if any classroom lacks this metadata.

---

## How the search works

1. `ConflictGraphBuilder` builds a graph where each node is a course and each edge connects two courses that share at least one enrolled student.
2. `SchedulerEngine` performs a **pre-feasibility check** (`FeasibilityReport`) before the full search. If the conflict graph provably cannot fit within the configured period, it reports the reason immediately without searching.
3. If the period is potentially feasible, `SchedulerEngine` runs a **depth-first backtracking search**. It orders courses by decreasing conflict degree (most-constrained-first) and tries available time slots for each course in turn. When a partial assignment violates a hard rule, it backtracks.
4. `RoomAssigner` assigns classrooms once a valid time-slot assignment is found. It fills classrooms in order of decreasing capacity.
5. `ConstraintChecker` runs a full independent validation pass on the completed schedule. `setValid(true)` is set **only** by `ConstraintChecker`; no other class may mark a schedule valid.

### Search limits

| Limit | Default value |
|---|---|
| Maximum nodes explored | 100 000 |
| Maximum wall-clock time | 30 seconds |

If either limit is reached before a solution is found, AESS reports that no valid timetable was found and that the search was partial (not exhaustive). Adding more days or time slots to the period usually resolves this.

### Infeasibility detection

Before starting the full search, AESS detects provably infeasible cases. A common example: with 4 slots per day and the no-consecutive-slots rule, only 2 mutually conflicting exams can be placed on a single day (e.g., slots 1 and 3). Therefore 20 mutually conflicting courses require at least 10 days. If the configured period is shorter, AESS reports this immediately.

### Relaxation suggestions

When no timetable is found, `RelaxationPolicy` analyses the unscheduled courses and suggests concrete changes to try (for example: add N more days, or add an extra slot per day). These suggestions appear in the result panel under **Edit period**.

---

## Exam slot duration

Each slot is **120 minutes** long. Start times configured on the same day must be at least two hours apart to prevent overlap. This is enforced in the period settings dialog.

---

## Optimization goals (not implemented in v1.0.0)

The `OptimizationGoal` interface and five implementing classes (`BalancedSpreadGoal`, `FewestDaysGoal`, `FewestRoomsGoal`, `LeastUnusedSeatsGoal`, `PriorityOrderGoal`) and `ScheduleOptimizer` are present in the codebase as stubs but are **not implemented**. The Scheduling Options dialog shows "Optimization goals are unavailable in this build." No optimization runs during generation.

This corresponds to **OFR2** in the requirements. It is out of scope for v1.0.0.

---

## Compare alternatives

The **Compare** button (enabled after a valid timetable is on screen) triggers a background search for additional valid timetables. `ComparisonController` presents the alternatives side by side and reports whether the search was exhaustive or hit the node/time limit.
