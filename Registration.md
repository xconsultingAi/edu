# Registration & Academic Setup — User Guide

This is the core of the Campus system. It covers setting up your academic structure (years, terms, programs, courses), enrolling students, and managing their records throughout their academic journey.

---

## Overview

Before you do anything else in the Campus system, you need to set up these building blocks:

```
1. Institution & Campus Location    →  Your university or college details
2. Academic Years & Terms           →  Calendar structure (e.g., 2025-2026, Fall 2025)
3. Academic Departments             →  Organizational units (CS, EE, Business, etc.)
4. Programs                         →  Degree programs (BS Computer Science, MBA)
5. Courses                          →  Individual subjects (CS-101 Programming, MATH-201)
6. Curriculum                       →  Which courses belong to which program, per year
7. Batches & Sections               →  Groups of students for scheduling and management
```

Once the structure is ready, you can enroll students and manage their records.

---

## Academic Structure

### Institution

Your top-level entity — the university or college itself. Set up the institution name, accreditation details, website, and contact information. You typically have only one Institution record.

### Campus Location

If your institution has multiple campuses (Main Campus, City Campus, Satellite Campus), create a record for each. Each campus can have:

- **Campus Name** and **Code** — for identification
- **Institution** — which institution it belongs to
- **Company** — links to your ERPNext company for accounting (so fees from this campus go to the right books)
- **Address** — full postal address
- **Head of Campus** — the employee in charge
- **Contact** — email and phone

One campus can be marked as the **Default Campus** — it's used when no campus is specified.

---

### Academic Year

An **Academic Year** defines a full academic calendar cycle, for example:

- **2025-2026** — starts 1 September 2025, ends 30 June 2026

| What You Set | Example |
|-------------|---------|
| Academic Year | 2025-2026 |
| Year Start Date | 1 September 2025 |
| Year End Date | 30 June 2026 |
| Is Default | Yes (for the current active year) |
| Enabled | Yes |

Only one year should be marked as **Default** at a time — this is used as the fallback year throughout the system.

### Academic Term

Each year is divided into **Terms** — the periods when teaching happens:

| What You Set | Example |
|-------------|---------|
| Term Name | Fall 2025 |
| Academic Year | 2025-2026 |
| Term Type | Semester, Trimester, Quarter, or Annual |
| Start & End Dates | 1 Sep – 31 Dec 2025 |
| Campus | (optional — if this term applies to a specific campus) |

Mark the current term as **Default** so forms auto-populate correctly.

---

### Academic Department

Departments organize your faculty and programs. They support a **tree structure**, so you can have parent and child departments:

```
Faculty of Engineering
├── Computer Science
├── Electrical Engineering
└── Mechanical Engineering

Faculty of Business
├── Finance
└── Marketing
```

Each department can have:
- **Head of Department** — linked to an employee record
- **Abbreviation** — short code for reports
- **Campus** and **Institution** — where it's located

---

## Programs & Courses

### Program

A **Program** is a degree — like "BS Computer Science" or "MBA Finance." Here's what you define:

| What You Set | Example |
|-------------|---------|
| Program Name | BS Computer Science |
| Program Code | BSCS (must be unique) |
| Department | Computer Science |
| Degree Type | Certificate / Diploma / Associate / Bachelor / Master / PhD / Postdoc |
| Duration | 4 years |
| Total Credit Hours | 136 (auto-calculated if you add courses, or set manually) |
| Campus | Main Campus (optional) |
| Courses | The list of courses in this program |

Each program has a table of **courses** with their semester number, whether they're required or elective, and their credit hours.

### Course

A **Course** is an individual subject. Here's what you define:

| What You Set | Example |
|-------------|---------|
| Course Name | Introduction to Programming |
| Course Code | CS-101 (must be unique) |
| Department | Computer Science |
| Course Type | Theory / Lab / Theory + Lab / Project / Thesis / Internship |
| Credit Hours | 3 |
| Contact Hours | Lecture: 3, Lab: 0, Tutorial: 0 |
| Prerequisites | List of courses a student must complete first |
| Syllabus | Rich text describing what the course covers |

### Curriculum

A **Curriculum** is a versioned snapshot of which courses belong to a program in a specific year. This lets you change a program's course list each year without affecting previous batches.

For example:
- **BS Computer Science — 2024-2025** might have Python as its first programming course
- **BS Computer Science — 2025-2026** might switch to Java

Each student follows the curriculum that was active when they enrolled. Fill in:
- **Program** — which program
- **Academic Year** — which year this version applies to
- **Courses** — the complete list of courses with semester number and credit hours

---

## Student Categories, Groups & Batches

### Student Category

Simple labels to classify students — for example:
- **Regular** — standard admitted students
- **Self-Finance** — paying full tuition
- **Scholarship** — on a scholarship
- **Sports Quota** — admitted through sports

Categories are used throughout the system for fee structures, reports, and filtering.

### Batch

A **Batch** groups students who started the same program in the same year:

| What You Set | Example |
|-------------|---------|
| Batch Name | BSCS Fall 2025 |
| Program | BS Computer Science |
| Academic Year | 2025-2026 |
| Campus | Main Campus |
| Max Students | 60 |

### Section

Within a batch, you can divide students into **Sections** (A, B, C, etc.) for scheduling:

| What You Set | Example |
|-------------|---------|
| Section Name | A |
| Batch | BSCS Fall 2025 |
| Instructor | Dr. Ahmed |
| Max Students | 30 |

### Student Group

A flexible way to group students for any purpose:

| Group Type | Used For |
|-----------|---------|
| **Batch** | All students in a batch — auto-links to the batch |
| **Section** | All students in a section within a batch |
| **Activity** | Students doing a specific activity (sports team, lab group) |
| **Custom** | Any other grouping you need |

Each group has a **Students** table where you add members.

---

## Student Records

### Student

The **Student** record is the central record for any person enrolled at your institution. It's created automatically when an applicant is admitted (see [Admission Guide](../campus_admission/README.md)), or can be created manually.

**Personal Information:**
- Full name, gender, date of birth, blood group
- CNIC / passport number
- Nationality, photo
- Contact details (email, mobile)
- Full postal address

**Academic Information:**
- Campus, department, program, batch
- Student category (Regular, Self-Finance, etc.)
- Current semester number
- Joining date

**Enrollment Status** tracks where the student is in their academic life:

| Status | Meaning |
|--------|---------|
| **Not Enrolled** | Record created but not yet in a program |
| **Active** | Currently enrolled and studying |
| **Suspended** | Temporarily suspended |
| **Withdrawn** | Left the institution voluntarily |
| **Graduated** | Completed their program |
| **Alumni** | Former student (post-graduation) |

**Related Records:**
- **Guardians** — parents or guardians with their contact and employment details
- **Siblings** — brothers and sisters, optionally their institution/program
- **Previous Education** — schools/colleges attended before joining

**Portal Access:**
If you tick **Enabled** and link a **User** account, the student can log in to the student portal to view their grades, attendance, and fee status.

### Guardian

A **Guardian** record stores parents' or guardians' details:
- Name, email, mobile phone, CNIC
- Occupation, employer, annual income
- Address

Guardians can be linked to multiple students (e.g., siblings). If you create a User account for a guardian, they can access the portal to check their children's information.

### Student Log

Keep a chronological record of anything noteworthy about a student:

| Log Type | Use For |
|----------|---------|
| **Academic** | Grade changes, course withdrawals, academic warnings |
| **General** | General notes, meetings, communications |
| **Medical** | Health-related notes or accommodations |
| **Disciplinary** | Conduct issues, warnings, suspensions |
| **Achievement** | Awards, competitions, publications |

Each log entry records the student, date, type, and rich-text details.

---

## Enrollment

### Program Enrollment

A **Program Enrollment** records that a specific student has enrolled in a specific program for a given academic year. This is a **submittable** document — once submitted, it's official.

| What You Fill In | Example |
|-----------------|---------|
| Student | STU-2025-0042 |
| Program | BS Computer Science |
| Academic Year | 2025-2026 |
| Academic Term | Fall 2025 |
| Enrollment Date | 1 September 2025 |
| Batch | BSCS Fall 2025 |
| Student Category | Regular |
| Courses | List of courses the student is taking this semester |

**What happens when you submit:**
- The student's status automatically changes to **Active**
- Course Enrollment records are created for each course in the list
- The student appears in batch and section lists

### Course Enrollment

Created automatically when a Program Enrollment is submitted. Each record links one student to one course for one term. You can also create these manually for special cases (extra courses, remedial courses).

### Program Enrollment Tool

A time-saver for bulk operations. Instead of creating enrollment records one by one:

1. Select the **Program**, **Academic Year**, and optionally a **Batch** or **Category**
2. Click **Get Students** — the tool fetches all matching students
3. Review the list, remove any students who shouldn't be enrolled
4. Click **Enroll Students** — creates Program Enrollment records for everyone at once

This is especially useful at the start of a new semester when hundreds of students need to be enrolled simultaneously.

---

## Step-by-Step: Setting Up a New Academic Year

### 1. Create the Academic Year
Go to **Academic Year** → New → enter "2025-2026" with start and end dates → mark as Default.

### 2. Create Terms
Go to **Academic Term** → New → create "Fall 2025" and "Spring 2026" under the year → mark the current one as Default.

### 3. Review Programs and Courses
Check that all programs and courses are active and up to date. Create new courses if the curriculum has changed.

### 4. Update or Create Curriculum
Go to **Curriculum** → New → link to the program and new academic year → add the course list for this year's intake.

### 5. Create Batches
Go to **Batch** → New → create batches for each new intake (e.g., "BSCS Fall 2025," "BBA Fall 2025").

### 6. Create Sections
Go to **Section** → New → create sections (A, B, C) within each batch as needed.

### 7. Enroll Students
Use the **Program Enrollment Tool** to bulk-enroll continuing students, or create individual enrollments for new admits.

---

## Reports

| Report | What It Shows |
|--------|--------------|
| **Student List** | Complete directory of students, filterable by program, batch, campus, category, and status |
| **Enrollment Statistics** | Numbers of enrolled students by program, year, campus, and category — useful for planning |
