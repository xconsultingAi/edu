# Fee Management — User Guide

This module handles student fees from structure creation through to payment tracking — including fee categories, structures, schedules, concessions, scholarships, and integration with ERPNext accounting.

---

## Overview

The fee workflow follows these steps:

```
1. Define Fee Categories        →  Tuition, Lab Fee, Library Fee, Hostel charges, etc.
2. Create Fee Structures        →  Combine categories into a template per program/category/year
3. Schedule Fees                →  Set a due date and generate individual student fee records
4. Track Payments               →  Payments flow through ERPNext Sales Invoices
5. Apply Concessions            →  Reduce fees for specific students (percentage or fixed)
6. Award Scholarships           →  Merit, need-based, or sports scholarships
```

---

## Fee Category

A **Fee Category** is a type of charge — the simplest building block:

| Examples |
|---------|
| Tuition Fee |
| Lab Fee |
| Library Fee |
| Examination Fee |
| Hostel Fee |
| Transport Fee |
| Activity Fee |

Just give each category a name and an optional description. These are then used as line items in Fee Structures.

---

## Fee Structure

A **Fee Structure** is a template that defines what a group of students should be charged. Think of it as a price list for one program.

### What You Fill In

- **Program** — which program this applies to (e.g., BS Computer Science)
- **Student Category** — optional; if set, this structure only applies to students in that category (e.g., Self-Finance students might have a different fee than Regular students)
- **Academic Year** — which year this structure is for
- **Campus** — optional campus filter

### Components Table

The heart of the fee structure — a table where you list each charge:

| Fee Category | Amount |
|-------------|--------|
| Tuition Fee | 50,000 |
| Lab Fee | 5,000 |
| Library Fee | 2,000 |
| Examination Fee | 3,000 |

The **Total Amount** is calculated automatically by adding all components.

### Example

You might create these structures for one year:

| Structure | Program | Category | Total |
|----------|---------|----------|-------|
| BSCS Regular 2025-2026 | BS Computer Science | Regular | 60,000 |
| BSCS Self-Finance 2025-2026 | BS Computer Science | Self-Finance | 90,000 |
| MBA Regular 2025-2026 | MBA | Regular | 80,000 |

---

## Fee Schedule

A **Fee Schedule** is what triggers the creation of individual fee records for students. It's a **submittable** document — once submitted, the fee records are generated and can't be casually changed.

### What You Fill In

- **Fee Structure** — which template to use
- **Academic Year** and **Academic Term** — when this fee applies
- **Due Date** — deadline for payment
- **Penalty After Due Date** — late fee amount (optional)
- **Posting Date** — the date the fees are considered issued
- **Company** — the ERPNext company for accounting

### How It Works

1. Create a new Fee Schedule and link it to a Fee Structure
2. Set the due date and any late penalty
3. **Submit** the schedule
4. Click **Create Student Fees** — the system:
   - Finds all students enrolled in the matching program, category, year, and campus
   - Creates an individual **Student Fee** record for each student
   - Each record contains the same components (from the Fee Structure) with the amounts and due date

This saves you from creating fee records one by one for hundreds of students.

---

## Student Fee

The **Student Fee** is the individual bill for one student. It's also **submittable** — submission locks the amounts and creates a linked Sales Invoice in ERPNext for proper accounting.

### What Gets Recorded

**Student Details:**
- Student name and ID
- Program enrollment, category
- Academic year and term, campus

**Fee Breakdown:**
A table of individual charges:

| Fee Category | Amount | Waiver | Net Amount |
|-------------|--------|--------|-----------|
| Tuition Fee | 50,000 | 5,000 | 45,000 |
| Lab Fee | 5,000 | 0 | 5,000 |
| Library Fee | 2,000 | 0 | 2,000 |

**Totals (all calculated automatically):**
- **Total Amount** — sum before any waivers
- **Total Waiver** — sum of all waiver amounts
- **Grand Total** — total after waivers
- **Paid Amount** — how much has been received so far
- **Outstanding Amount** — what's still due

### Fee Status

| Status | Meaning |
|--------|---------|
| **Unpaid** | No payment received yet |
| **Partially Paid** | Some payment received but balance remains |
| **Paid** | Fully paid |
| **Overdue** | Due date has passed with outstanding balance |
| **Waived** | Fee has been waived entirely |

### Accounting Integration

When you **Submit** a Student Fee:
- A **Sales Invoice** is automatically created in ERPNext
- Payments against the invoice (via Payment Entry or Payment Reconciliation) automatically update the Student Fee's paid and outstanding amounts
- The status updates accordingly (Partially Paid → Paid)

---

## Fee Concession

A **Fee Concession** reduces a specific fee category for a specific student — for example, a 50% tuition discount or a fixed Rs. 10,000 reduction.

### What You Fill In

- **Student** — who gets the concession
- **Fee Category** — which fee to reduce (e.g., Tuition Fee)
- **Concession Type** — "Percentage" or "Fixed"
- **Value** — the percentage (e.g., 50) or the fixed amount (e.g., 10,000)
- **Academic Year** — which year it applies to
- **Reason** — why the concession was given
- **Approved By** — which staff member approved it

### How It Affects Fees

When a Student Fee is generated, the system checks if the student has any active concessions. If so, the corresponding fee line gets a waiver applied automatically. The waiver column in the Student Fee shows the reduction, and the Grand Total reflects the discounted amount.

---

## Scholarship

A **Scholarship** defines an award that can be given to students:

| What You Set | Example |
|-------------|---------|
| Scholarship Name | Vice Chancellor's Merit Scholarship |
| Type | Merit / Need-Based / Sports / Government / External |
| Amount | Fixed amount (e.g., Rs. 100,000) |
| Percentage of Fee | Or a percentage discount (e.g., 100% = full scholarship) |
| Max Recipients | Maximum number of students who can receive this |
| Eligibility Criteria | Rich text describing requirements (GPA > 3.5, family income < X, etc.) |
| Academic Year | Which year it's available |
| Campus | Optional campus restriction |

---

## Scholarship Award

A **Scholarship Award** grants a specific scholarship to a specific student. It's **submittable** — submission makes the award official.

### What You Fill In

- **Student** — the recipient
- **Scholarship** — which scholarship to award
- **Academic Year** and **Term** — when it applies
- **Program** — optional, for reference
- **Amount Awarded** — the actual amount being given

### Award Status

| Status | Meaning |
|--------|---------|
| **Applied** | Student has applied or been nominated |
| **Approved** | Award has been approved by administration |
| **Disbursed** | The scholarship money has been applied to the student's fees |
| **Revoked** | The award has been withdrawn |

---

## Step-by-Step: Setting Up Fees for a New Semester

### 1. Check Fee Categories
Make sure all your fee types exist (Tuition, Lab, Library, etc.). Create any new ones needed.

### 2. Create Fee Structures
- Go to **Fee Structure** → New
- Select the program and academic year
- Add each fee component with its amount
- Create separate structures if different student categories pay different amounts

### 3. Create a Fee Schedule
- Go to **Fee Schedule** → New
- Select the fee structure
- Set the academic term, due date, and any late penalty
- **Submit** the schedule
- Click **Create Student Fees**

### 4. Review Individual Student Fees
- Open the **Student Fee** list to see all generated records
- Check that concessions and scholarships have been applied correctly
- Submit individual fees (or use bulk submit) to create Sales Invoices

### 5. Collect Payments
- Payments are recorded through ERPNext's Payment Entry against the Sales Invoice
- The Student Fee automatically updates its paid amount and status
- Students with outstanding balances are visible in the **Fee Defaulter** report

---

## Reports

| Report | What It Shows |
|--------|--------------|
| **Fee Collection** | Total fees collected, filterable by program, campus, year, and term — shows total billed vs. total received |
| **Fee Defaulter** | Students with overdue or unpaid fees — useful for sending reminders and tracking outstanding balances |

---

## Tips

- **Automatic reminders:** The system can automatically send fee reminders to students with overdue balances (configured in Campus Settings)
- **Different fees per category:** Create separate Fee Structures for Regular and Self-Finance students in the same program — the system will match the right structure to each student based on their category
- **Mid-year concessions:** You can add a Fee Concession at any time. If the student already has a generated fee, you'll need to adjust the waiver manually on their Student Fee record
- **Scholarship amount vs. percentage:** You can define a scholarship as either a fixed amount or a percentage of total fees — use whichever is more appropriate for that award
