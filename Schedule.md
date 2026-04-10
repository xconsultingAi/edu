# Class Scheduling & Attendance — User Guide

This module handles timetable creation, classroom and instructor management, and student attendance tracking.

---

## Overview

```
1. Set up Instructors & Rooms     →  Who teaches and where
2. Create Course Schedules        →  Weekly timetable (or use the bulk scheduling tool)
3. Mark Attendance                →  Per class or in bulk using the attendance tool
```

---

## Instructor

An **Instructor** record represents a teaching staff member.

### What You Fill In

- **Instructor Name** — full name
- **Employee** — links to the employee record in HR (for payroll and leave integration)
- **Department** — which academic department they belong to
- **Designation** — their academic title (e.g., Professor, Lecturer, Lab Engineer)
- **Campus** — which campus they teach at
- **Email** and **Mobile** — contact details
- **Image** — a profile photo (optional)

### Instructor Status

| Status | Meaning |
|--------|---------|
| **Active** | Currently teaching |
| **On Leave** | Temporarily away |
| **Retired** | No longer teaching |

### Courses Taught

Each instructor has a table listing the courses they teach. This is used by the scheduling system to check for conflicts.

---

## Room

A **Room** represents any physical or virtual space where classes can be held.

### What You Fill In

- **Room Name** — descriptive name (e.g., "Computer Lab 1," "Lecture Hall A")
- **Room Number** — the official room number
- **Building** — which building it's in
- **Campus** — which campus
- **Room Type** — one of:

| Type | Use |
|------|-----|
| **Classroom** | Regular lectures |
| **Lab** | Practical/lab sessions |
| **Auditorium** | Large gatherings, presentations |
| **Seminar Hall** | Seminars and workshops |
| **Online** | Virtual classes |

- **Capacity** — how many students it can hold
- **Is Active** — whether it's currently available for scheduling
- **Facilities** — notes about equipment (e.g., "Projector, Whiteboard, 30 PCs")

---

## Course Schedule

A **Course Schedule** is a single recurring class slot on the weekly timetable — for example, "CS-101 Lecture, Monday 9:00–10:30, Room 201."

### What You Fill In

- **Course** — which course
- **Instructor** — who teaches this slot
- **Student Group** — which group of students attends
- **Academic Year** and **Term**
- **Campus**
- **Schedule Type** — Lecture, Lab, or Tutorial
- **Day of Week** — Monday through Sunday
- **From Time** and **To Time** — the time slot
- **Room** — where the class meets

### Conflict Detection

The system automatically checks for scheduling conflicts:
- **Room conflicts** — the same room booked at the same time
- **Instructor conflicts** — the same instructor assigned to overlapping classes
- **Student group conflicts** — the same group of students in two places at once

If a conflict is found, you'll get a warning before you can save.

---

## Course Scheduling Tool

Instead of creating course schedules one by one, the **Course Scheduling Tool** lets you create them quickly:

1. Select the **Academic Year**, **Term**, and optionally a **Program** or **Batch**
2. Choose the **Course**, **Instructor**, and **Room**
3. Pick the **Day**, **Time Slot**, and **Schedule Type** (Lecture/Lab/Tutorial)
4. Click **Schedule Course**

The tool creates the Course Schedule record and checks for conflicts automatically. This is faster when you're building the entire timetable at the start of a semester.

---

## Student Attendance

Each **Student Attendance** record captures whether a specific student was present, absent, or on leave for a particular class on a particular date.

### What Gets Recorded

- **Student** — who
- **Course Schedule** — which class
- **Date** — when
- **Status** — Present, Absent, or Leave

### Student Attendance Tool

The **Student Attendance Tool** lets you mark attendance for an entire class at once:

1. Select the **Course Schedule** (the class slot)
2. Select the **Date**
3. The system loads all students in that student group
4. Mark each student as Present, Absent, or Leave
5. Click **Mark Attendance** — creates individual records for everyone

This is the recommended way to take attendance — much faster than creating records one by one.

---

## Student Leave Application

When a student needs to be officially excused from classes, they (or staff on their behalf) can submit a **Student Leave Application**:

- **Student** — who is requesting leave
- **From Date** and **To Date** — the leave period
- **Reason** — why they need leave
- **Status** — Pending, Approved, or Rejected

When a leave application is approved, the student's attendance records for that period are automatically updated to show "Leave" instead of "Absent."

---

## Step-by-Step: Setting Up a New Semester's Timetable

### 1. Update Instructor Records
Make sure all instructors are marked as Active and their course assignments are up to date.

### 2. Check Room Availability
Verify that all classrooms and labs are marked as Active and their capacity information is accurate.

### 3. Build the Timetable
Use the **Course Scheduling Tool** to create weekly class slots:
- Work through each program and batch
- Assign courses to instructors, rooms, and time slots
- The tool will alert you to any conflicts

### 4. Review the Schedule
Open the **Course Schedule** list to see the complete timetable. Filter by instructor, room, or student group to check for gaps or issues.

### 5. Start Taking Attendance
Once classes begin, use the **Student Attendance Tool** daily (or each class period) to record attendance.

---

## Automatic Daily Checks

The system can automatically check student attendance records and flag students who fall below a minimum attendance threshold. This is configured in Campus Settings.

---

## Reports

| Report | What It Shows |
|--------|--------------|
| **Student Attendance Report** | Attendance percentage per student, filterable by course, program, batch, and date range — highlights students with low attendance |
