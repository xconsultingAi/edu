# Library Management — User Guide

This module manages the campus library — cataloguing books and materials, managing memberships, tracking borrowing and returns, and calculating overdue fines.

---

## Overview

```
1. Add articles to the catalogue    →  Books, journals, theses, etc.
2. Register library members         →  Students, instructors, employees
3. Issue books                      →  Record who borrowed what and when it's due
4. Track returns                    →  Mark books as returned, calculate fines
5. Monitor overdue items            →  System checks daily and flags overdue books
```

---

## Article

An **Article** is any item in the library collection — a book, journal, thesis, magazine, or digital resource.

### What You Fill In

- **Article Name** — the title of the work
- **Author** — who wrote it
- **ISBN** — International Standard Book Number (for books)
- **Publisher** and **Publication Year**
- **Language** — the language the item is written in
- **Subject** — the topic area (e.g., Computer Science, Mathematics)
- **Category** — what kind of item it is:

| Category | Examples |
|----------|---------|
| **Textbook** | Standard course textbooks |
| **Reference** | Encyclopedias, dictionaries, manuals |
| **Journal** | Academic journals and papers |
| **Thesis** | Student dissertations and theses |
| **Magazine** | Periodicals and magazines |
| **Digital** | E-books, online resources |

- **Shelf Location** — where to find it physically (e.g., "Section B, Shelf 3")
- **Campus** — which campus library this item belongs to
- **Total Copies** — how many copies the library owns
- **Available Copies** — how many are currently on the shelf (updated automatically as books are issued and returned)
- **Image** — a cover photo (optional)
- **Description** — additional details about the item

---

## Library Member

A **Library Member** record grants someone access to borrow from the library.

### What You Fill In

- **Member Type** — Student, Instructor, or Employee
- **Member** — the specific person (links to the Student, Instructor, or Employee record)
- **Membership Start** and **End** dates — when the membership is valid

### Membership Status

| Status | Meaning |
|--------|---------|
| **Active** | Can borrow books |
| **Expired** | Membership period has ended — cannot borrow until renewed |
| **Suspended** | Temporarily blocked (e.g., unpaid fines or disciplinary reasons) |

---

## Library Transaction

A **Library Transaction** records every borrowing activity — issuing a book, returning it, or renewing the loan.

### Transaction Types

| Type | What It Does |
|------|-------------|
| **Issue** | Book is lent to a member. Available copies decrease by 1 |
| **Return** | Book is brought back. Available copies increase by 1 |
| **Renew** | Extends the due date without returning the physical book |

### What Gets Recorded

- **Article** — which book or item
- **Library Member** — who is borrowing
- **Transaction Date** — when it happened
- **Due Date** — when the book must be returned
- **Return Date** — when it was actually returned (filled on return)
- **Is Overdue** — automatically marked if the due date has passed
- **Fine Amount** — calculated based on days overdue × fine rate per day

### Transaction Status

| Status | Meaning |
|--------|---------|
| **Issued** | Book is currently with the member |
| **Returned** | Book has been returned |
| **Overdue** | Due date passed and book is still out |
| **Lost** | Member has reported or declared the item lost |

---

## Library Settings

A single settings page that controls library rules for your campus:

| Setting | What It Controls | Example |
|---------|-----------------|---------|
| **Max Books Per Student** | How many books a student can borrow at once | 3 |
| **Max Books Per Faculty** | How many books faculty/staff can borrow at once | 5 |
| **Max Borrow Days** | How long someone can keep a book before it's due | 14 days |
| **Fine Per Day** | Daily fine for overdue books | Rs. 10 |
| **Campus** | Which campus these settings apply to | Main Campus |

---

## Step-by-Step: Managing Library Operations

### Adding New Books

1. Go to **Article** → New
2. Enter the book details — title, author, ISBN, publisher, etc.
3. Set the category and shelf location
4. Enter the number of copies you have
5. Save

### Registering a Member

1. Go to **Library Member** → New
2. Select the member type (Student, Instructor, or Employee)
3. Choose the person from the dropdown
4. Set start and end dates for the membership
5. Save

### Issuing a Book

1. Go to **Library Transaction** → New
2. Set transaction type to **Issue**
3. Select the article and the library member
4. The system sets today as the transaction date
5. The due date is calculated automatically based on Library Settings
6. Submit — the article's available copies decrease by 1

### Returning a Book

1. Open the existing Issue transaction for that book
2. Create a new **Library Transaction** with type **Return**
3. Select the same article and member
4. The return date is set to today
5. If the book is overdue, the fine is calculated automatically
6. Submit — the article's available copies increase by 1

### Renewing a Book

1. Create a new **Library Transaction** with type **Renew**
2. Select the article and member
3. The due date is extended by the number of borrow days from Library Settings
4. Submit

---

## Automatic Daily Checks

The system runs a daily check on all issued books. Any book past its due date is automatically flagged as **Overdue**, and the fine amount is updated based on the number of days overdue multiplied by the fine-per-day rate from Library Settings.

---

## Reports

| Report | What It Shows |
|--------|--------------|
| **Library Report** | Current status of all library operations — books issued, returned, overdue items, and fines collected. Filterable by campus, member type, and date range |

---

## Tips

- **Lost books:** Mark the transaction status as "Lost" — this keeps the available copies count accurate
- **Different limits for staff:** Faculty typically get more books and longer borrow periods — configure these separately in Library Settings
- **Renewing vs. returning:** Renewing keeps the same transaction active with a new due date; returning closes one transaction and requires a fresh issue if the member wants the book again
