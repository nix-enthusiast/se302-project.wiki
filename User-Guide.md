# User Guide

This guide walks through the full workflow from importing data to saving the final timetable.

## 1. Import data

Select **File → Import / Re-import Data** or click the **Import data** button in the main window.

In the import dialog:

- **Classroom file** (required) — a semicolon-delimited text file listing room IDs and capacities.
- **Course enrollment file** (required) — a text file with course codes and enrolled student IDs.
- **Student reference list** (optional) — a text file of valid student IDs for cross-checking.
- **Course reference list** (optional) — a text file of valid course codes for cross-checking.

Click **Import**. If any file contains a formatting or reference error, the entire import is rejected with the exact file name and line number; your previously accepted data is preserved. After a successful import the previous timetable (if any) is cleared.

Sample files are bundled in `C:\Program Files\AESS\samples\` and can be used as a starting point. See [Input File Formats](Input-File-Formats) for the exact syntax.

## 2. Set the exam period

Select **Schedule → Exam Period Settings** or click the **Exam period** button.

- **Start date** — the first day of the exam window.
- **Number of days** — how many consecutive calendar days the window spans.
- **Daily slots** — for each day, configure which time slots are available and their start times. Each slot is **120 minutes** long. Start times on the same day must be at least two hours apart.
- **Unavailable periods** — mark whole days or time ranges as blocked.

Click **Apply**. If a valid timetable was already on screen it is cleared.

## 3. Generate

Click **Generate** (or **Schedule → Generate**). The search runs in the background; the UI remains responsive and shows a progress indicator.

AESS:

1. Builds a student-conflict graph from the enrollment data.
2. Runs a depth-first backtracking search, stopping at 100 000 nodes or 30 seconds.
3. Assigns classrooms to each exam.
4. Runs a full independent validation pass against all mandatory rules.

If the search succeeds and validation passes, the four timetable views become active.

**If no timetable is found:** The result panel shows the reason (infeasible, search limit reached, or insufficient room capacity). Click **Edit period** to extend the window and try again.

## 4. The four timetable views

Once a valid timetable is on screen, use the tab panel on the right side of the main window.

| View | How to use |
|---|---|
| **Classroom** | Select a classroom ID from the drop-down. See all exams in that room with date, slot, start time, course code, and assigned student count. |
| **Student** | Search or select a student ID. See that student's exams in date/time order, including the specific classroom assigned to that student. |
| **Course** | Search or select a course code. See the exam date, start time, total enrolled count, and one row per assigned classroom with its student count and capacity. |
| **Day / slot** | Select a date and optionally a specific slot. See all exams on that day with their classrooms. |

All four views read from the same validated schedule; switching views never re-runs the search.

## 5. Invalid timetable warning (opening a saved file)

When you open a JSON file via **File → Open Timetable**, AESS validates it against the current data and period. If validation fails (for example because the enrollment data has changed), a **preview dialog** opens showing the views with a red warning banner at the top. The invalid timetable is **not** published to the main window and cannot be saved or exported.

## 6. Extending the exam period after generation

If AESS finds a valid timetable but you want to try different parameters:

- Select **Schedule → Exam Period Settings**, adjust the period, and click **Apply**. The current timetable is cleared.
- Click **Generate** again.

If the search failed, the result panel shows an **Edit period** button. Clicking it pre-populates the period dialog with the current settings so you can add days or slots and retry immediately.

## 7. Save, open, and export

**Save and Export CSV are enabled only when a valid timetable is active.**

| Action | Menu | What it produces |
|---|---|---|
| Save | File → Save Timetable | A `.json` file storing the full schedule (period, exams, rooms, student assignments). Can be reopened with File → Open Timetable. |
| Open | File → Open Timetable | Loads and re-validates a previously saved `.json` file. |
| Export CSV | File → Export CSV | A UTF-8 `.csv` file with columns `Date,Slot,StartTime,CourseCode,ClassroomID,AssignedStudentCount`. Opens directly in Excel or LibreOffice. |

Before writing any file, AESS re-validates the timetable against all mandatory rules. The default save folder is `Documents\`; you may choose any writable folder.

## 8. Help

Select **Help → AESS Help** to open the offline user manual in a built-in browser window. The manual covers file formats, the scheduling workflow, the four views, saving and exporting, and troubleshooting. It is available even without an internet connection.
