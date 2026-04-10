# Certificates & Degrees — User Guide

This module manages certificate requests from students, certificate templates for consistent formatting, and official degree records for graduates.

---

## Overview

```
1. Set up Certificate Templates    →  Standardized formats for each certificate type
2. Receive Certificate Requests    →  Students request bonafide, character, migration certificates, etc.
3. Process and Deliver             →  Staff processes, prints, and delivers certificates
4. Issue Degrees                   →  Official degree records for graduates
```

---

## Certificate Request

A **Certificate Request** is submitted when a student needs an official document from the institution.

### Certificate Types Available

| Type | What It Is |
|------|-----------|
| **Bonafide** | Confirms the student is enrolled at the institution |
| **Character** | Certifies the student's conduct and character |
| **Migration** | Required when transferring to another institution |
| **Provisional Degree** | Temporary degree certificate while the official one is being prepared |
| **Transcript** | Official academic record with all grades |
| **Experience** | Confirms practical/internship experience |
| **NOC** | No Objection Certificate (for various purposes) |
| **Fee Paid** | Confirms that all fees have been cleared |
| **Enrollment** | Confirms enrollment in a specific program |
| **Completion** | Confirms completion of a program or course |

### What Gets Recorded

- **Student** — who is requesting the certificate
- **Program** — their degree program
- **Certificate Type** — which type of certificate needed
- **Request Date** — when the request was made

**Fee Information:**
- **Fee Amount** — cost of issuing the certificate (if any)
- **Fee Paid** — tick when the student has paid
- **Student Fee** — links to the Student Fee record if a fee was generated

**Processing Details:**
- **Processed By** — which staff member handled the request
- **Processed Date** — when it was processed
- **Remarks** — any notes (e.g., reason for rejection, special instructions)

### Request Status

| Status | Meaning |
|--------|---------|
| **Pending** | Request submitted, waiting to be picked up by staff |
| **In Process** | Staff is working on it (verifying records, preparing the document) |
| **Ready** | Certificate has been prepared and is ready for collection |
| **Delivered** | Student has received the certificate |
| **Rejected** | Request was denied (reason noted in Remarks) |

---

## Certificate Template

A **Certificate Template** defines the standard format and wording for each certificate type.

### What You Set Up

- **Template Name** — e.g., "Bonafide Certificate Template"
- **Certificate Type** — which type this template is for (matches the types in Certificate Request)
- **Signatory Name** — who signs the certificate (e.g., "Dr. Muhammad Ali")
- **Signatory Designation** — their title (e.g., "Registrar" or "Controller of Examinations")
- **Body** — the certificate text using a template format

### Template Variables

The body text uses variables that are automatically replaced with the student's actual information when the certificate is printed:

| Variable | Replaced With |
|----------|--------------|
| Student name | The student's full name |
| Program | Their degree program name |
| Institution | Your institution's name |
| Date | The current date or issue date |

Templates ensure every certificate of the same type looks consistent and includes all required information.

---

## Degree

A **Degree** is the official record that a student has been awarded their degree. This is your institution's official register of degrees conferred.

### What Gets Recorded

- **Student** — who received the degree
- **Program** — which program they completed
- **Degree Type**:

| Type | Level |
|------|-------|
| **Certificate** | Short professional course |
| **Associate** | Two-year associate degree |
| **Diploma** | Diploma program |
| **Bachelor** | Four-year undergraduate |
| **Master** | Postgraduate master's |
| **Doctorate** | PhD/Doctoral degree |

- **CGPA** — their final cumulative GPA
- **Academic Standing** — their standing at graduation

### Honours

Outstanding graduates can receive special distinction:

| Honour | Typical Criteria |
|--------|-----------------|
| **Summa Cum Laude** | Highest distinction (e.g., CGPA 3.90+) |
| **Magna Cum Laude** | High distinction (e.g., CGPA 3.70–3.89) |
| **Cum Laude** | Distinction (e.g., CGPA 3.50–3.69) |
| **Distinction** | Notable performance |
| **Merit** | Meritorious performance |
| **None** | Standard graduation |

- **Convocation Date** — when the degree was officially conferred
- **Registration Number** — official degree registration/serial number
- **Remarks** — any additional notes

---

## Step-by-Step: Processing Certificate Requests

### 1. Student Submits a Request
A student creates a Certificate Request, selecting the type they need. The status starts at **Pending**.

### 2. Fee Collection (if applicable)
If the certificate has a fee:
- The fee amount is shown on the request
- A Student Fee record can be generated and linked
- Once paid, the "Fee Paid" checkbox is ticked

### 3. Staff Processes the Request
A staff member picks up the request and changes status to **In Process**:
- Verifies the student's enrollment and records
- Selects the appropriate Certificate Template
- Generates the certificate document

### 4. Certificate is Ready
Change status to **Ready** — the student is notified to collect their certificate.

### 5. Delivery
When the student picks up the certificate, change status to **Delivered** and record the processed date.

---

## Step-by-Step: Issuing Degrees at Convocation

### 1. Verify Eligibility
Check that students have:
- Completed all required courses and credit hours
- Met minimum CGPA requirements
- Cleared all fees and library dues

### 2. Create Degree Records
For each graduating student:
- Create a Degree record
- Set the degree type, CGPA, academic standing
- Assign honours if applicable
- Set the convocation date and registration number

### 3. Print Degree Certificates
Use the Certificate Template for "Provisional Degree" or the official degree format to generate the physical certificates.

---

## Tips

- **Batch processing:** At the end of a semester, you may receive many certificate requests at once. Use the list view to quickly see all Pending requests and work through them
- **Template consistency:** Create one template per certificate type and keep it updated. This ensures all certificates from your institution look professional and consistent
- **Degree register:** The Degree records serve as your official degree register. Keep them accurate — they may be needed for degree verification requests from employers years later
- **Fee integration:** Link certificate fees to the Student Fee system so everything is tracked in one place and appears on the student's financial record
