# Campus Management System — User Guide

Welcome to the Campus Management System. This application manages the complete student lifecycle — from the moment a prospective student applies for admission through graduation and beyond as an alumni member.

---

## How the System Works

The Campus app is organised into modules, each handling a specific area of campus operations. Here is the journey a student takes through the system:

```
Prospective student visits the Admissions Portal
        ↓
Submits an application online
        ↓
Admin reviews the application, conducts interviews
        ↓
Student is approved and enrolled in a program
        ↓
Attends classes, takes exams, pays fees
        ↓
Receives grades, a transcript, and graduates
        ↓
Joins the Alumni network
```

---

## Modules at a Glance

| Module | What It Does |
|--------|-------------|
| **[Admission Management](campus_admission/README.md)** | Publish admission cycles, accept online applications, conduct interviews, generate merit lists |
| **[Student Registration](../docs/registration.md)** | Manage student records, programs, courses, enrollments, and academic structure |
| **[Fee Management](campus_fee/README.md)** | Define fee structures, generate bills, track payments, award scholarships |
| **[Examination & Results](campus_examination/README.md)** | Plan assessments, record marks, calculate grades, GPAs, and issue transcripts |
| **[Schedule & Attendance](campus_schedule/README.md)** | Create class timetables, mark daily attendance, manage student leave |
| **[Library](campus_library/README.md)** | Track books, manage memberships, handle issue/return, and calculate overdue fines |
| **[Hostel](campus_hostel/README.md)** | Manage hostel buildings, rooms, bed assignments, complaints, and visitor logs |
| **[Transport](campus_transport/README.md)** | Define bus routes, assign students to routes, track vehicles and maintenance |
| **[Placement & Career](campus_placement/README.md)** | Organise recruitment drives, list job openings, track student applications and offers |
| **[Alumni](campus_alumni/README.md)** | Maintain graduate records, plan alumni events, track donations |
| **[LMS — Learning Management](campus_lms/README.md)** | Deliver online course content, assignments, quizzes, and discussions |
| **[Certificates & Degrees](campus_certificate/README.md)** | Handle certificate requests, manage degree records, and print certificates |

---

## Getting Started

### Step 1 — Configure Campus Settings

Go to the search bar and type **Campus Settings**. This is where you set up the basics:

- **Institution Name** and details
- **Current Academic Year** and **Term** — the system uses these as defaults everywhere
- **Default Grading Scale** — used for automatic grade calculation
- **Default Company** — links to your ERPNext accounting for fee integration
- **Attendance Threshold** — minimum attendance percentage before students are flagged (default: 75%)
- **Module Switches** — enable or disable Hostel, Library, Transport, LMS, Placement, and Alumni modules as needed

### Step 2 — Set Up Academic Structure

1. Create your **Institution** record with address and accreditation details
2. Create **Campus Locations** if you have multiple campuses
3. Create **Academic Departments** (these can be nested — e.g., Faculty of Engineering → Computer Science)
4. Create an **Academic Year** (e.g., 2026-2027) and mark it as default
5. Create **Academic Terms** within the year (e.g., Fall 2026, Spring 2027)

### Step 3 — Create Programs and Courses

1. Create **Courses** with their credit hours (e.g., CS101 — Introduction to Programming, 3 credit hours)
2. Create **Programs** (e.g., BS Computer Science) and add courses to each
3. Optionally create a **Curriculum** for each program/year combination to version your course offerings
4. Set up a **Grading Scale** with grade bands (A = 90-100, B = 80-89, etc.)

### Step 4 — Open Admissions

1. Create a **Student Admission** for each intake
2. Set the program, dates, fee, and eligibility criteria
3. Publish it — applicants can now apply online
4. See the [Admission Management guide](campus_admission/README.md) for the full process

---

## Key Concepts

### Academic Calendar

The academic calendar has two levels:
- **Academic Year** — the full calendar year (e.g., 2026-2027), with start and end dates
- **Academic Term** — a subdivision (Semester, Quarter, or Trimester) within the year

Most records in the system — enrollments, fees, schedules, results — are tied to a specific year and term.

### Student Status Lifecycle

A student goes through these statuses during their time at the institution:

| Status | Meaning |
|--------|---------|
| **Not Enrolled** | Record exists but not enrolled in any program |
| **Active** | Currently enrolled and studying |
| **Graduated** | Completed the program and received a degree |
| **Withdrawn** | Left the institution |

### Programs and Courses

- A **Program** is a complete degree path (e.g., BS Computer Science, MBA)
- A **Course** is a single subject (e.g., Database Systems, 3 credit hours)
- Programs contain multiple courses; each program has a total credit-hour requirement
- A **Curriculum** versions the course list — so the 2025 curriculum can differ from 2026

### Student Categories

Students can be classified into categories like Regular, Self-Finance, Scholarship, or Sports Quota. These categories can affect fee structures (different fees for different categories) and admission criteria.

---

## Automatic System Tasks

The system runs these daily tasks automatically:

| Task | What It Does |
|------|-------------|
| Close Expired Admissions | Automatically marks admission cycles as "Closed" when their deadline passes |
| Check Library Overdue | Flags overdue library books and calculates accumulated fines |
| Check Attendance Shortage | Alerts when students fall below the minimum attendance threshold |
| Send Fee Reminders | Emails students who have overdue unpaid fees |

---

## Reports

| Report | Module | What It Shows |
|--------|--------|--------------|
| Fee Collection Report | Fees | Summary of fees collected by period, program, or student |
| Fee Defaulter Report | Fees | Students with unpaid or overdue fees |
| GPA/CGPA Report | Examination | Student academic performance across terms |
| Exam Result Analysis | Examination | Grade distribution and pass/fail rates per course |
| Attendance Report | Attendance | Student attendance percentages and absences |
| Library Report | Library | Book circulation history and overdue books |
| Hostel Occupancy Report | Hostel | Room and bed occupancy rates |
| Placement Report | Placement | Recruitment drive results and placement statistics |

---

## Need Help?

- Use the **search bar** at the top of any page to find any form or record
- Every form has a **Help** link at the bottom that links back to the documentation
- Breadcrumbs at the top of each page show you where you are in the system
