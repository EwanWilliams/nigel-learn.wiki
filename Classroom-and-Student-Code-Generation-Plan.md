This feature allows a teacher to create a classroom for the Industrial Consulting Sim without collecting or storing personal student data. Students are identified using anonymous codes so the system is appropriate for ages 11–16 and supports data-minimisation (GDPR-friendly).

# Classroom creation flow (teacher perspective)

1. Teacher selects learning module (e.g., Industrial Consulting Sim)
2. Teacher enters number of students (e.g., 28)
3. System creates a classroom record and generates:
    - **Classroom code** (shared with the class to join)
    - **Student codes**: one 3-digit hex code per student
4. The teacher sees a table of student hex codes and can optionally type student “display names”
    - Display names are stored **locally in the teacher’s browser only**, not in MongoDB
5. Students join using classroom code + hex code
6. When students complete the module, a mark is stored against (classroom + hex code)
7. Teachers can download a CSV of marks: hex_code, mark, completion_date.

# Classroom code design

## Format
* 6–8 characters, uppercase letters + digits
* Avoid confusing characters: O/0 and I/1
* Example: **N7K9QF**
* Allowed characters: ABCDEFGHJKLMNPQRSTUVWXYZ23456789

## Generation
* Randomly generate a code (length 6 recommended)
* Check MongoDB for uniqueness using a unique index on classroomCode
* If collision occurs (rare), regenerate

## Why it’s readable
* Short enough to write on a whiteboard
* Uppercase only
* Excludes ambiguous characters

# Student identification (3-digit hex codes)
* A hexadecimal number represented by 3 characters: 000 → FFF (4096 possible values)
* Example codes: 03F, A12, 7C9

## Why it’s anonymous
* It does not contain personal data.
* It is only meaningful inside a specific classroom

## Uniqueness rule
* Student hex codes must be **unique within a classroom**
* They do not need to be unique globally (two different classrooms can both have 03F)

## Generation approach
* Generate N unique numbers from 0–4095, convert to hex, pad to 3 chars
* Reject classroom creation if `numStudents > 100` (practical safeguard)

# Data storage (high level)
## Important privacy decision
* Student names are never stored in MongoDB.
* If teacher wants names displayed, store mapping locally:
    - localStorage key: `names_<classroomCode>`
    - value: `{ "03F": "Alex", "A12": "Sam" }`

### Download marks
Provide a CSV export endpoint returning rows like:
* `studentHex, score, completedAt`