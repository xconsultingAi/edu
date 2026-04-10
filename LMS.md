# Learning Management System (LMS) — User Guide

This module provides online learning tools — instructors can publish course content, assignments, and quizzes; students can access materials, submit work, and take assessments online.

---

## Overview

```
1. Create LMS Courses         →  Link to academic courses and assign instructors
2. Build Modules & Content    →  Organize materials into units with videos, documents, articles
3. Create Assignments         →  Set tasks with due dates and submission types
4. Create Quizzes             →  Auto-graded assessments with multiple question types
5. Communicate                →  Post announcements and host discussions
```

---

## LMS Course

An **LMS Course** is the online learning space for an academic course. It links to the Course record from the academic system and adds the online layer.

### What You Fill In

- **Course** — which academic course this covers (e.g., CS-101 Programming)
- **Instructor** — who manages the online content
- **Academic Year** and **Term** — when this LMS course is active
- **Is Published** — tick to make it visible to enrolled students
- **Description** — overview of what the online component covers

---

## LMS Module

Each LMS Course is divided into **Modules** — think of them as chapters or units:

| Module | Sequence |
|--------|----------|
| Module 1: Introduction to Python | 1 |
| Module 2: Data Types and Variables | 2 |
| Module 3: Control Flow | 3 |
| Module 4: Functions | 4 |

### What You Fill In

- **LMS Course** — which course this module belongs to
- **Module Name** — the title of this unit
- **Sequence** — the order in which modules appear (1, 2, 3, etc.)
- **Description** — what this module covers

---

## LMS Content

**LMS Content** is the actual learning material within a module — a video lecture, a document, an article, or a set of slides.

### Content Types

| Type | What It Is | How to Add |
|------|-----------|-----------|
| **Video** | A recorded lecture or tutorial | Paste the video URL |
| **Document** | A PDF, Word doc, or other file | Upload the file |
| **Article** | Written content like a textbook chapter | Type or paste the text directly |
| **Link** | A link to an external resource | Provide the URL |
| **Slide** | A presentation file | Upload the file |

### What You Fill In

- **LMS Module** — which module this content belongs to
- **Content Title** — what the material is called
- **Content Type** — one of the types above
- **Sequence** — the order within the module
- **Duration (Minutes)** — estimated time to complete (helps students plan their study time)
- **Content** — the actual material (text for articles, URL for videos/links, file attachment for documents/slides)

---

## LMS Assignment

An **LMS Assignment** is a task assigned to students with a deadline and grading criteria.

### What You Fill In

- **LMS Course** — which course
- **Title** — the assignment name (e.g., "Lab 3: Functions and Recursion")
- **Due Date** — when it must be submitted
- **Max Score** — the maximum marks
- **Submission Type** — how students should submit:

| Type | Students Submit |
|------|----------------|
| **File Upload** | A document or file |
| **Text** | Written text directly in the form |
| **Link** | A URL (e.g., to a GitHub repo or online document) |

- **Description** — detailed instructions, requirements, rubric
- **Attachment** — optional supporting file (e.g., starter code, template)

---

## LMS Assignment Submission

When a student submits their work, a **Submission** record is created.

### What Gets Recorded

**From the Student:**
- **Student** — who submitted
- **Submission Date** — when they submitted (date and time)
- **Content** — their written response (for text submissions)
- **Attachment** — their uploaded file (for file submissions)

**From the Instructor (after grading):**
- **Score** — marks awarded
- **Graded By** — which instructor or TA graded it
- **Graded Date** — when it was graded
- **Feedback** — comments and suggestions for the student

---

## LMS Quiz

An **LMS Quiz** is an auto-graded assessment with questions.

### What You Fill In

- **LMS Course** — which course
- **Quiz Title** — e.g., "Quiz 2: Data Types"
- **Duration (Minutes)** — time limit (if timed)
- **Max Score** — auto-calculated from question marks
- **Passing Score** — minimum score to pass

### Quiz Settings

| Setting | What It Does |
|---------|-------------|
| **Is Timed** | Students have a fixed time limit once they start |
| **Randomize Questions** | Questions appear in random order for each student |
| **Show Answers After Submission** | Students see the correct answers after completing the quiz |

### Questions

Each quiz has a questions table. Each question includes:
- The question text
- Question type (multiple choice, true/false, etc.)
- Options with the correct answer marked
- Marks for that question

---

## LMS Quiz Result

When a student completes a quiz, a **Quiz Result** is automatically created.

### What Gets Recorded

- **Quiz** — which quiz was taken
- **Student** — who took it
- **Attempt Date** — when they took it (date and time)
- **Score** — marks obtained
- **Percentage** — score as a percentage
- **Time Taken** — how long they spent
- **Status** — **Pass** or **Fail** (based on the passing score)

---

## LMS Announcement

Instructors use **Announcements** to communicate with students enrolled in a course — schedule changes, exam reminders, important notices.

### What You Fill In

- **LMS Course** — which course
- **Title** — announcement headline
- **Content** — the full message (supports formatting)
- **Posted By** — who's making the announcement (auto-filled)
- **Posted Date** — when it was posted (auto-filled)

---

## LMS Discussion

**Discussions** provide a forum-style space within each course for questions, peer help, and topic discussions.

### What You Fill In

- **LMS Course** — which course
- **Title** — the discussion topic
- **Content** — the initial post
- **Parent Discussion** — leave blank for a new thread; link to an existing discussion to reply to it

This creates a threaded conversation where students and instructors can engage on specific topics.

---

## Step-by-Step: Setting Up Online Learning for a Course

### 1. Create the LMS Course
Link it to the academic course, assign the instructor, and set the academic year/term. Don't publish yet.

### 2. Build Modules
Create modules in sequence — one for each unit or week of the course.

### 3. Add Content
Within each module, add content items:
- Upload lecture videos
- Attach reading materials (PDFs, documents)
- Write articles for topics without separate documents
- Link to external resources

### 4. Create Assignments
Set up assignments with clear instructions, deadlines, and marking criteria.

### 5. Create Quizzes
Build quizzes with questions, set time limits and passing scores.

### 6. Publish
Tick "Is Published" on the LMS Course — enrolled students can now access everything.

### 7. During the Semester
- Post **Announcements** for important updates
- Monitor **Discussions** and participate in conversations
- **Grade submissions** as they come in, providing feedback
- Review **Quiz Results** to identify students who need extra help

---

## Tips

- **Sequence matters:** Set the sequence numbers on modules and content items carefully — students see materials in this order
- **Mixed content:** Combine different content types in each module (video + reading + article) to cater to different learning styles
- **Quiz timer:** For important assessments, use the timed quiz feature to simulate exam conditions
- **Randomized questions:** Turn on question randomization to reduce the chance of students sharing answers
- **Discussion engagement:** Encourage students to use discussions — it reduces repetitive email questions and builds a knowledge base
