# Placement & Career Services — User Guide

This module manages campus recruitment — from bringing companies on campus to tracking job applications and finalizing offers for graduating students.

---

## Overview

```
1. Register Recruiting Companies  →  Build a database of employers
2. Create Placement Drives        →  Organize campus recruitment events
3. Post Job Openings              →  Specific positions companies are hiring for
4. Manage Applications            →  Students apply, get shortlisted, interview, get selected
5. Record Offers                  →  Track salary offers, acceptance, and joining dates
```

---

## Recruiting Company

A **Recruiting Company** is any employer that recruits from your campus.

### What You Fill In

- **Company Name** — the organisation's name
- **Industry** — what sector they're in (e.g., IT, Manufacturing, Banking)
- **Website** — company website URL
- **Contact Person** — the recruitment coordinator's name
- **Contact Email** and **Phone** — how to reach them
- **Address** — company address

### Company Status

| Status | Meaning |
|--------|---------|
| **Active** | Currently recruiting or available for future drives |
| **Blacklisted** | Barred from recruiting (e.g., unprofessional conduct, offer withdrawals) |

---

## Placement Drive

A **Placement Drive** is an organized recruitment event — one company visiting campus on a specific date to interview and select students.

### What You Fill In

- **Drive Name** — e.g., "TechCorp Campus Drive — Spring 2026"
- **Company** — which company is recruiting
- **Drive Date** — when it's scheduled
- **Campus** — where it's happening
- **Academic Year** — which graduating class
- **Minimum CGPA** — eligibility criteria (students below this can't apply)

### Drive Status

| Status | Meaning |
|--------|---------|
| **Scheduled** | The drive is planned for a future date |
| **In Progress** | The drive is currently underway |
| **Completed** | The drive has finished |

### Rounds

Most drives have multiple selection rounds. The rounds table lets you define each stage:

| Round Name | Round Type | Date | Venue |
|-----------|-----------|------|-------|
| Written Test | Technical | 15 Mar 2026 | Hall A |
| Technical Interview | Interview | 16 Mar 2026 | Meeting Rooms |
| HR Interview | Interview | 16 Mar 2026 | Conference Room |

---

## Job Opening

A **Job Opening** is a specific position that a company wants to fill.

### What You Fill In

- **Company** — which recruiting company
- **Job Title** — the position name (e.g., "Software Engineer," "Management Trainee")
- **Minimum CGPA** — academic eligibility
- **Positions Available** — how many they're hiring
- **Salary Range** — expected compensation (e.g., "Rs. 80,000 – 120,000/month")
- **Application Deadline** — last date to apply
- **Description** — full job description
- **Required Skills** — what the company is looking for

### Job Status

| Status | Meaning |
|--------|---------|
| **Open** | Accepting applications |
| **Closed** | No longer accepting applications (deadline passed or positions filled) |

---

## Placement Application

A **Placement Application** records a student's interest in a specific job opening.

### What Gets Recorded

- **Student** — who is applying
- **Job Opening** — which position they're applying for
- **Application Date** — when they applied
- **Resume** — uploaded CV/resume file

### Application Status

| Status | Meaning |
|--------|---------|
| **Applied** | Application submitted |
| **Shortlisted** | Passed initial screening — eligible for interviews |
| **Interview Scheduled** | Interview date has been set |
| **Selected** | Chosen by the company |
| **Rejected** | Not selected |

---

## Placement Offer

When a company selects a student, a **Placement Offer** records the details.

### What Gets Recorded

- **Student** — who received the offer
- **Company** — which company made the offer
- **Job Opening** — which position
- **Offer Date** — when the offer was made
- **Salary Offered** — the actual compensation offered
- **Joining Date** — when the student should start work

### Offer Status

| Status | Meaning |
|--------|---------|
| **Offered** | Company has made the offer, awaiting student's response |
| **Accepted** | Student has accepted the offer |
| **Declined** | Student has turned down the offer |

---

## Step-by-Step: Running a Placement Season

### 1. Build Your Company Database
Add or update all companies that will recruit this year. Include contact details for coordination.

### 2. Create Job Openings
For each company, create one or more Job Opening records with position details, eligibility criteria, and deadlines.

### 3. Organize Placement Drives
Schedule campus visits with date, venue, and selection rounds. Set the minimum CGPA so only eligible students can participate.

### 4. Receive Applications
Students apply for job openings. Review applications and shortlist candidates based on their CGPA, resume, and other criteria.

### 5. Conduct Selection Rounds
As each round (written test, technical interview, HR interview) is completed, update application statuses — shortlisted students move forward, others are marked as rejected.

### 6. Record Offers
For selected students, create Placement Offer records with the salary offered and joining date. Track whether students accept or decline.

---

## Reports

| Report | What It Shows |
|--------|--------------|
| **Placement Report** | Summary of placement activities — number of companies visited, students placed, average salary offered. Filterable by academic year, program, and campus |

---

## Tips

- **CGPA enforcement:** When a placement drive has a minimum CGPA, only students meeting that threshold should be considered. Cross-reference with the Student CGPA records in the Examination module
- **Multiple offers:** A student may receive offers from multiple companies — track each one separately to understand acceptance patterns
- **Blacklisting companies:** If a company behaves unprofessionally (withdraws offers, poor treatment of candidates), change their status to "Blacklisted" so they won't be invited for future drives
