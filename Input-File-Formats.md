# Input File Formats

AESS reads four plain-text files encoded in **UTF-8**. Blank lines and leading/trailing spaces are ignored. If any file fails validation the entire import is rejected; your previously accepted data is kept.

---

## 1. Classroom file (required)

**Line 1** is a header and is always skipped. Every following non-blank line specifies one classroom using a semicolon (`;`) or colon (`:`) separator:

```
ClassroomID;Capacity
```

**Example** (from the bundled sample):

```
ALL OF THE CLASSROOMS; AND THEIR CAPACITIES IN THE SYSTEM
Classroom_01;40
Classroom_02;40
Classroom_03;40
```

**Rules:**

- The capacity must be a positive whole number. Zero, negative, or non-numeric values are rejected.
- Duplicate classroom IDs in the same file are rejected.
- Both `;` and `:` are accepted as the separator.

**Optional building/floor metadata:** When a classroom ID follows the pattern `<Block><Floor><Room>` (for example `C203` = block C, floor 2, room 03), AESS automatically derives the building block and floor. This enables the optional *same block and floor* restriction. Classrooms without this naming pattern are imported and scheduled normally.

---

## 2. Course enrollment file (required)

The file consists of repeating two-line blocks. The **first line** is the course code; the **second line** is a bracketed, comma-separated list of student IDs. Single quotes around IDs are optional and removed automatically.

```
CourseCode
['StudentID_1', 'StudentID_2', 'StudentID_3']
```

**Example** (from the bundled sample):

```
CourseCode_01
['Std_ID_170', 'Std_ID_077', 'Std_ID_097', 'Std_ID_202', 'Std_ID_080']

CourseCode_02
['Std_ID_238', 'Std_ID_132', 'Std_ID_079', 'Std_ID_139', 'Std_ID_116']
```

**Rules:**

- Duplicate course codes in the same file are rejected.
- Duplicate student IDs within the same course are rejected.
- An empty student list (`[]`) is rejected.

---

## 3. Student reference list (optional)

**Line 1** is a header and is skipped. Each following non-blank line is one valid student ID.

```
ALL OF THE STUDENTS IN THE SYSTEM
Std_ID_001
Std_ID_002
Std_ID_003
```

When this file is provided, every student ID in the enrollment file must appear in this list (case-sensitive). Unknown IDs are reported with the line number.

---

## 4. Course reference list (optional)

**Line 1** is a header and is skipped. Each following non-blank line is one valid course code, optionally followed by a numeric scheduling priority:

```
CourseCode
SE302;1
CENG201;2
MATH101
```

The priority suffix (`CourseCode;Priority`, lower number = higher priority) is parsed and stored but **optimization goals are not implemented in v1.0.0** (see [Scheduling Rules](Scheduling-Rules#optimization-goals-not-implemented-in-v100)). The course code itself is accepted regardless of whether a priority is present.

---

## Error messages

Errors include the file name and the physical line number (blank lines are counted).

| Error | Likely cause |
|---|---|
| `Invalid capacity … at line N` | Capacity is zero, negative, or not a number |
| `Duplicate classroom ID … at line N` | Same room ID appears more than once |
| `Duplicate course code … at line N` | Same course appears more than once |
| `Empty student list … at line N` | Student list is `[]` |
| `Duplicate student ID … at line N` | Same student listed twice in one course |
| `Unknown student ID … at line N` | Student ID not found in the loaded reference list |
| `Unknown course code … at line N` | Course code not found in the loaded reference list |
| `No courses found` | Enrollment file parsed successfully but produced zero courses |

After fixing the external text file, open **Import data** again. The previously accepted data remains intact while you correct the error.
