# Admission Management — User Guide

This module handles everything from publishing admission openings to accepting online applications, conducting interviews, generating merit lists, and creating student records for admitted applicants.

---

## Overview

The admission process follows these steps:

```
1. Create an Admission        →  Define program, dates, fees, documents needed
2. Publish it on the website  →  Applicants can see and apply online
3. Receive applications       →  Review, verify documents, collect fees
4. Conduct interviews         →  Optional step for shortlisted candidates
5. Generate merit lists       →  Rank applicants by score
6. Approve & admit students   →  One click creates the student record
```

---

## Student Admission

A **Student Admission** represents one admission cycle — for example, "BS Computer Science Intake Fall 2026."

### What You Fill In

- **Admission Title** — a descriptive name (e.g., "Fall 2026 — BS Computer Science")
- **Program** — which degree program this admission is for
- **Campus** — optional, if you have multiple campuses
- **Academic Year** and **Academic Term** — when this intake starts
- **Application Start Date** and **End Date** — the window during which students can apply
- **Application Fee** — how much a student needs to pay to submit an application (can be zero)
- **Eligibility Criteria** — rich text describing who can apply (shown on the public page)
- **Required Documents** — a list of documents applicants must upload (mark each as required or optional)
- **Published** — tick this to make the admission visible on your public website

### What Happens Automatically

- The admission appears on the **public Admissions page** at `/admissions`
- When the deadline passes, the status automatically changes to **Closed**
- Each admission gets its own detail page with a direct "Apply Now" link

---

## Student Applicant

A **Student Applicant** is the record created when someone applies — either through the online form or entered manually by staff.

### What Gets Recorded

**Personal Information:**
- First name, middle name, last name (full name is composed automatically)
- Email, mobile phone, national ID (CNIC), date of birth
- Gender, blood group, nationality
- Photo

**Academic Details:**
- Which admission and program they're applying to
- Campus preference, student category (e.g., Merit, Self-Finance)
- Aggregate score from prior education (used for merit ranking)

**Supporting Information:**
- **Guardian details** — name, relationship, phone, email, CNIC for each guardian
- **Education history** — previous schools/colleges, degrees, percentages
- **Uploaded documents** — scanned copies of required documents

**Application Fee Payment:**
- Receiving bank account, payment reference number, and date
- The system validates the bank account is correct and marks the fee as paid
- Once paid, the status automatically moves from "Applied" to "Under Review"

### Application Status Flow

An application moves through these stages:

| Status | What It Means |
|--------|--------------|
| **Applied** | Application received, awaiting fee payment or review |
| **Under Review** | Fee paid (if required), staff is reviewing |
| **Interview Scheduled** | An interview has been created for this applicant |
| **Waitlisted** | Application is on hold pending availability |
| **Approved** | Accepted — ready to create student record |
| **Admitted** | Student record has been created |
| **Rejected** | Application was declined |

### Actions You Can Take

- **Approve & Create Student** — available when status is "Approved." Creates a complete student record with all personal, education, and guardian details copied over. One click does everything.
- **Reject Application** — declines the application with one click.

---

## Admission Interview

An optional step for applicants who require an in-person or virtual interview.

### What You Fill In

- **Student Applicant** — which applicant this interview is for
- **Interview Date** and **Time**
- **Interviewer** — the staff member conducting the interview
- **Venue** — room or location
- **Score** — marks given during the interview
- **Result** — Pass, Fail, or Pending
- **Remarks** — notes from the interviewer

### What Happens Automatically

When you set the result:
- **Pass** → the applicant's status automatically changes to **Approved**
- **Fail** → the applicant's status automatically changes to **Rejected**

---

## Merit List

A **Merit List** is a ranked listing of applicants for a specific program, year, and criteria (Merit, Self-Finance, Sports, or Need-Based).

### What You Fill In

- **Program**, **Academic Year**, **Academic Term**, **Campus**
- **Criteria** — Merit, Self-Finance, Sports, or Need-Based
- **Cutoff Percentage** — applicants scoring below this are placed on the waiting list
- **Published** — tick to publish on the website

### How to Populate It

Click the **Generate from Applicants** button. The system:
1. Finds all submitted applicants for that program and year
2. Sorts them by aggregate score (highest first)
3. Ranks them 1, 2, 3, etc.
4. Marks those above the cutoff as **Selected** and those below as **Waiting**

You can manually adjust individual statuses after generation.

### What the Public Sees

When published, the merit list appears on `/merit-lists` and shows:
- Summary numbers — total applicants, selected, waiting, highest score
- A full ranked table with applicant name, score, and status (colour-coded)

---

## Required Documents List

When setting up a Student Admission, use the **Required Documents** table to list what applicants must upload:

| What You Set | Meaning |
|-------------|---------|
| **Document Name** | What the document is (e.g., "Matric Certificate," "CNIC Copy") |
| **Mandatory** | Whether it's required or optional |
| **Description** | Additional instructions for the applicant |

These appear on the public admission detail page so applicants know exactly what to prepare.

---

## Public Website Pages

The admission module creates these pages automatically on your website:

| Page | URL | What It Shows |
|------|-----|--------------|
| Admissions Portal | `/admissions` | All published admissions — open ones with "Apply Now" buttons, and past (closed) ones for reference |
| Admission Detail | `/admissions/<name>` | Full details of one admission — eligibility, required documents, dates, fee, and an Apply button |
| Merit Lists | `/merit-lists` | All published merit lists grouped by academic year |
| Merit List Detail | `/merit-lists/<name>` | Full ranked table for one merit list |
| Student Application Form | `/student-application` | The online form applicants fill out |

The application form pre-fills the admission and program when an applicant clicks "Apply Now" from the admission detail page.

---

## Step-by-Step: Running an Admission Cycle

### 1. Set Up the Admission

1. Go to **Student Admission** → New
2. Enter the title, program, dates, fee amount
3. Write the eligibility criteria (supports formatting — bold, lists, links)
4. Add required documents to the table
5. Tick **Published** and save

### 2. Receive and Review Applications

1. Applications come in through the online form or can be entered manually
2. Each one appears as a **Student Applicant** record with status "Applied"
3. Check documents, verify scores, confirm fee payment
4. Change status to "Under Review" or "Interview Scheduled" as appropriate

### 3. Conduct Interviews (Optional)

1. Create an **Admission Interview** for the applicant
2. After the interview, record the score and result
3. The applicant's status updates automatically (Pass → Approved, Fail → Rejected)

### 4. Generate Merit Lists

1. Go to **Merit List** → New
2. Select the program, year, and criteria type
3. Click **Generate from Applicants**
4. Review the rankings and adjust if needed
5. Tick **Published** to make it public

### 5. Admit Students

1. Open each approved applicant's record
2. Click **Approve & Create Student**
3. Done — a complete student record is created with all information transferred
4. The student can now be enrolled in a program (see [Registration Guide](docs/registration.md))

---

## Tips

- **Batch approvals:** You can quickly move through applicants using the list view — filter by status "Approved" and open each one to create student records
- **Fee tracking:** If you set an application fee, the system won't let staff mark the fee as paid without providing a valid bank account, reference number, and date
- **Cutoff adjustment:** After generating a merit list, you can change the cutoff percentage and regenerate to see different scenarios
- **Deadline enforcement:** Once an admission closes (manually or auto), new applications cannot be submitted for that cycle
