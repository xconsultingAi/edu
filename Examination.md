# Examinations & Grading — User Guide

This module manages the entire assessment lifecycle — from defining grading scales and assessment plans, through recording individual results, all the way to generating course results, semester GPAs, cumulative CGPAs, and transcripts.

---

## Overview

The assessment workflow follows this sequence:

```
1. Set up Grading Scale          →  Define grade codes and GPA values
2. Define Assessment Criteria    →  Exam, quiz, assignment types with weightages
3. Create Assessment Plans       →  Schedule specific assessments for a course
4. Record Assessment Results     →  Enter student scores (individually or in bulk)
5. Generate Course Results       →  Calculate final grade per student per course
6. Generate Semester Results     →  Calculate semester GPA from all course results
7. Calculate CGPA               →  Cumulative GPA across all semesters
8. Print Transcripts            →  Official academic record
```

---

## Grading Scale

A **Grading Scale** defines how numerical scores translate into letter grades and grade points. You might use different scales for different programs or follow a standard like the HEC 4.0 GPA scale.

### What You Set Up

- **Grading Scale Name** — e.g., "Pakistan HEC GPA 4.0" or "Letter Grade A-F"
- **Max GPA** — the highest possible GPA (e.g., 4.0)
- **Is Default** — tick to use this scale when no other is specified

### Grade Intervals

In the intervals table, you define each grade band:

| Grade Code | Lower Score (%) | Upper Score (%) | Grade Point | Description |
|-----------|----------------|-----------------|-------------|-------------|
| A+ | 90 | 100 | 4.00 | Outstanding |
| A | 85 | 89 | 4.00 | Excellent |
| A- | 80 | 84 | 3.67 | Very Good |
| B+ | 75 | 79 | 3.33 | Good |
| B | 70 | 74 | 3.00 | Above Average |
| B- | 65 | 69 | 2.67 | Average |
| C+ | 60 | 64 | 2.33 | Satisfactory |
| C | 55 | 59 | 2.00 | Pass |
| D | 50 | 54 | 1.67 | Below Average |
| F | 0 | 49 | 0.00 | Fail |

The system automatically looks up the correct grade when you enter a score.

---

## Assessment Criteria

**Assessment Criteria** define the types of assessments used to evaluate students — for example, "Mid-Term Exam," "Final Exam," "Assignments," or "Lab Work."

### What You Set Up

- **Criteria Name** — e.g., "Mid-Term Examination"
- **Assessment Type** — either "Exam" (formal examination) or "Continuous" (ongoing assessment like assignments, quizzes, participation)
- **Default Weightage (%)** — how much this criteria typically counts towards the final grade (e.g., Mid-Term = 30%, Final = 50%, Assignments = 20%)

### Common Examples

| Criteria | Type | Weightage |
|----------|------|-----------|
| Mid-Term Examination | Exam | 30% |
| Final Examination | Exam | 50% |
| Assignments | Continuous | 10% |
| Lab Work | Continuous | 10% |

---

## Assessment Plan

An **Assessment Plan** is a scheduled assessment event — "CS-101 Mid-Term on 15 October in Room 201."

### What You Fill In

- **Course** — which course is being assessed
- **Assessment Criteria** — which type (Mid-Term, Final, etc.)
- **Student Group** — which group of students will take this assessment
- **Academic Year** and **Term** — when it takes place
- **Assessment Date** — the actual date
- **Start Time** and **End Time** — the exam slot
- **Room** — where the exam will be held
- **Maximum Score** — the total marks (e.g., 100)
- **Weightage (%)** — how much this counts (from the criteria, can be overridden)
- **Grading Scale** — which scale to use for grade conversion
- **Examiner** — the instructor setting/checking the paper
- **Supervisor** — the instructor supervising the exam hall

---

## Assessment Result

An **Assessment Result** records one student's score on one assessment.

### What Gets Recorded

- **Student** — who took the assessment
- **Course** and **Assessment Plan** — what they were assessed on
- **Score** — the marks obtained
- **Maximum Score** — total possible marks
- **Percentage** — calculated automatically (score ÷ max × 100)
- **Grade** and **Grade Point** — determined automatically from the grading scale
- **Comment** — optional remarks from the examiner

### Assessment Result Tool

Instead of entering results one student at a time, the **Assessment Result Tool** lets you enter scores for an entire class at once:

1. Select the **Assessment Plan**
2. Click **Get Students** — a list appears with all students in the group
3. Enter each student's score
4. Click **Submit Results** — all records are created at once

This is the recommended way to enter results — much faster than individual entry.

---

## Course Result

A **Course Result** is the final outcome for one student in one course, combining all their assessment results.

### What Gets Calculated

- **Total Score** — weighted combination of all assessments for that course
- **Percentage** — overall percentage
- **Grade** and **Grade Point** — from the grading scale
- **Credit Hours** — from the course definition
- **Quality Points** — Grade Point × Credit Hours (used for GPA calculation)

### Course Status

| Status | Meaning |
|--------|---------|
| **Pass** | Student achieved the minimum passing grade |
| **Fail** | Student did not meet the passing criteria |
| **Withdrawn** | Student withdrew from the course |
| **Incomplete** | Assessment is not yet complete |

---

## Semester Result

A **Semester Result** summarises a student's performance for an entire semester — it's their semester report card.

### What Gets Calculated

- **Student** and **Program** — who and what
- **Semester Number** — which semester (1st, 2nd, etc.)
- **Academic Year** and **Term** — when
- **Total Credit Hours** — sum of credit hours for all courses taken
- **Total Quality Points** — sum of quality points from all courses
- **GPA** — Total Quality Points ÷ Total Credit Hours

### Courses Table

Each row shows one course with its grade, grade point, credit hours, and quality points:

| Course | Grade | Grade Point | Credit Hours | Quality Points |
|--------|-------|-------------|-------------|----------------|
| CS-101 Programming | A | 4.00 | 3 | 12.00 |
| MATH-201 Calculus | B+ | 3.33 | 3 | 9.99 |
| ENG-101 English | A- | 3.67 | 3 | 11.01 |
| **Totals** | | | **9** | **33.00** |
| **Semester GPA** | | | | **3.67** |

---

## Student CGPA

The **Student CGPA** record tracks a student's cumulative grade point average across all semesters.

### What Gets Tracked

- **Cumulative Credit Hours** — total credit hours across all semesters
- **Cumulative Quality Points** — total quality points across all semesters
- **CGPA** — Cumulative Quality Points ÷ Cumulative Credit Hours
- **Last Updated** — when the CGPA was last recalculated

### Academic Standing

Based on the CGPA, a student is assigned an academic standing:

| Standing | Typical CGPA Range |
|----------|-------------------|
| **Dean's List** | 3.50 and above |
| **Good Standing** | 2.00 to 3.49 |
| **Academic Probation** | Below 2.00 |
| **Terminated** | Cannot continue in the program |

---

## Transcript

A **Transcript** is the official academic record that can be printed or exported as a PDF. It shows:

- **Student details** — name, program, student ID
- **All semesters** — with every course, grade, credit hours
- **Cumulative CGPA** and **Total Credit Hours**
- **Print Date** — when the transcript was issued
- **Authorized By** — the official who signed it

Use the standard Print Format to generate a professional transcript document.

---

## Exam Schedule

An **Exam Schedule** is a timetable for a set of exams — for example, "Fall 2025 Final Examinations."

### What You Fill In

- **Exam Name** — e.g., "Fall 2025 Finals"
- **Academic Year** and **Term**
- **Campus**
- **Start Date** and **End Date** — the examination period

### Exam Timetable

In the courses table, you list each exam:

| Course | Date | Start Time | End Time | Room |
|--------|------|-----------|---------|------|
| CS-101 Programming | 15 Dec 2025 | 09:00 | 12:00 | Hall A |
| MATH-201 Calculus | 17 Dec 2025 | 09:00 | 12:00 | Hall B |
| ENG-101 English | 19 Dec 2025 | 14:00 | 17:00 | Hall A |

---

## Step-by-Step: Running End-of-Semester Assessments

### 1. Create Assessment Plans
For each course, create assessment plans for the final exam (and any remaining continuous assessments).

### 2. Enter Results
Use the **Assessment Result Tool** to quickly enter scores for each assessment plan:
- Select the plan → Get Students → Enter scores → Submit

### 3. Generate Course Results
After all assessments are in, course results are calculated combining all weighted scores. Each student gets a final grade per course.

### 4. Generate Semester Results
Semester results aggregate all course results for the term, calculating the semester GPA.

### 5. Update CGPAs
Student CGPA records are recalculated to reflect the latest semester's results.

### 6. Print Transcripts
Create transcript records for students who need official copies — these can be printed as PDF documents.

---

## Reports

| Report | What It Shows |
|--------|--------------|
| **GPA/CGPA Report** | GPA and CGPA for students, filterable by program, batch, campus, and academic year |
| **Exam Result Analysis** | Statistical analysis of assessment results — average scores, pass rates, grade distribution by course |
