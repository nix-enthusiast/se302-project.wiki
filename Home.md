# Automated Exam Scheduling System (AESS)

**AESS** is a standalone, offline Windows desktop application developed for the **Student Affairs Office** to automate the generation, independent validation, inspection, and export of university examination timetables.

Developed as the term project for **SE302 — Principles of Software Engineering** at **Izmir University of Economics** (Section 2, Team 9).

---

## Key Features

* **Plain-Text Data Import & Strict Validation:** Imports classroom files (`;` or `:` delimiters), course enrollment files, and optional valid student/course reference lists. Malformed files are rejected completely with exact file name and line number diagnostics while preserving the last valid dataset and timetable.
* **Mandatory Scheduling Guarantees (Never Relaxed):**
  * Exactly one simultaneous exam per imported course.
  * No overlapping exams for any student.
  * No consecutive same-day exams for any student (at least one full free slot in between; last slot of one day and first slot of the next day are not consecutive).
  * Maximum of two exams per student per calendar day.
  * Strict room capacity and exclusivity enforcement, with automatic multi-room splitting and individual student classroom assignment when needed.
* **Independent Final Verification:** Every candidate timetable passes an independent validation pass (`ConstraintChecker`) before it can be displayed, saved, or exported. Infeasible periods report unscheduled exams and offer period expansion instead of showing invalid results.
* **Four Coordinated Timetable Views:** Inspect the active validated schedule by **Classroom**, **Student ID**, **Course Code**, or **Day / Time Slot**.
* **Local Save, CSV Export & Offline Help:** Save schedules locally as UTF-8 JSON, export spreadsheet-ready CSV files with English headings, and access the bundled offline English Help manual directly from the **Help** menu.
* **Zero External Dependencies:** Distributed as a single 64-bit Windows installer bundling a private Java 21 + JavaFX 21 runtime—no external database, internet connection, or separate JRE installation is required.

---

## System Requirements & Installation

| Requirement | Specification |
|---|---|
| Operating System | 64-bit Windows 10 (1903+) or Windows 11 |
| Internet / Database | Not required (100% offline, local file storage) |
| Java Runtime | Bundled inside the installer (no pre-installed JDK/JRE needed) |

### How to Install
1. Open the **[Releases](../../releases)** page of this repository.
2. Download **`AESS-Setup-1.0.0.exe`**.
3. Double-click the setup file and follow the English installation wizard.
4. Launch **Automated Exam Scheduling System** from the Start Menu (or optional Desktop shortcut).

*(All saved `.json` timetables and exported `.csv` files default to `%USERPROFILE%\Documents\`; internal logs and preferences are stored under `%LOCALAPPDATA%\AESS\`.)*

---

## Quick Start Workflow

1. **Import Data:** Open *File → Import / Re-import Data* and select your classroom and course enrollment files (plus optional student/course reference lists).
2. **Configure Exam Period:** Open *Schedule → Exam Period Settings*, set the start date, number of days, and daily 120-minute time slots.
3. **Generate Timetable:** Click **Generate**. If the period is too short to satisfy all mandatory rules, click **Edit period** to add days or slots and retry.
4. **Inspect & Export:** Switch across the four views (**Classroom**, **Student**, **Course**, **Day / slot**), then save locally or export to CSV.
5. **Need Help?** Open *Help → Help* at any time to browse the built-in offline manual (including input file formats and troubleshooting).

---

## Architecture & Technology Stack

AESS follows a **four-layer MVC architecture** under `edu.ieu.se302.examscheduler`:

| Layer (`package`) | Responsibilities |
|---|---|
| **Presentation (`ui`)** | JavaFX 21 / FXML windows, dialogs, four read-only timetable views, and offline Help viewer (`WebView`). |
| **Service (`service`)** | Transactional import (`DataImporter`), conflict graph construction, DFS scheduling (`SchedulerEngine`), room allocation (`RoomAssigner`), period relaxation, and independent validation (`ConstraintChecker`). |
| **Model (`model`)** | Pure domain objects (`Classroom`, `Course`, `Student`, `ExamPeriod`, `TimeSlot`, `Exam`, `ExamAssignment`, `Schedule`) with no GUI or file I/O dependencies. |
| **Persistence (`persistence`)** | Line-numbered input parsers, UTF-8 JSON schedule save/load, and English-headed CSV export (`ScheduleRepository`). |
| **Utility (`util`)** | Standard filesystem paths (`AppPaths`) and centralized English UI/error messages (`Messages`). |

**Tech Stack:** Java 21 (LTS) · JavaFX 21 (FXML & WebView) · Apache Maven · Gson · JUnit 5 · `jpackage` & Inno Setup 6.

---

## Screenshots

> *Application screenshots (Main Window, Timetable Views, and Offline Help) will be added here upon final v1.0.0 release.*

---

## Team 9 (SE302 — Section 2)

**Supervisor:** İlker Korkmaz

| Member | Primary Area |
|---|---|
| **Ahmet Fatih Ergenekon** | Model, Persistence (parsers, JSON save/load, CSV export), `DataImporter` |
| **Hüseyin Yiğit** | Scheduling Engine (`ConflictGraphBuilder`, `SchedulerEngine`, `RoomAssigner`, `RelaxationPolicy`) |
| **Deniz Gürkan** | Architecture, `ConstraintChecker`, Utilities, Integration & End-to-End Tests |
| **Sepehr Rahimi** | JavaFX / FXML User Interface, Four Timetable Views, Help Viewer |
| **Emre Taşkın** | Build & Packaging Pipeline (`jpackage` / Inno Setup), Offline Help Content, Clean-PC Verification (`DEP-01`–`DEP-07`), Release & Wiki |