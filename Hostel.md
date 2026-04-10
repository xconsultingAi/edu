# Hostel Management — User Guide

This module manages student housing — hostels, rooms, beds, allocations, complaints, and visitor tracking.

---

## Overview

```
1. Set up Hostels & Rooms     →  Define buildings, floors, rooms, and beds
2. Allocate Students          →  Assign students to specific beds
3. Handle Complaints          →  Track maintenance and other issues
4. Log Visitors               →  Record who visits and when they leave
```

---

## Hostel

A **Hostel** represents a residential building or housing block.

### What You Fill In

- **Hostel Name** — e.g., "Boys Hostel A" or "Girls Hostel Block 2"
- **Campus** — which campus it's located at
- **Hostel Type**:

| Type | For |
|------|-----|
| **Boys** | Male students only |
| **Girls** | Female students only |
| **Co-Ed** | Mixed gender |
| **Faculty** | Staff housing |

- **Warden** — the employee responsible for managing the hostel
- **Total Rooms** and **Total Beds** — capacity figures
- **Contact Number** — hostel office phone
- **Address** — physical location

---

## Hostel Room

Each room within a hostel has its own record.

### What You Fill In

- **Hostel** — which hostel building
- **Floor** — which floor (links to a Hostel Floor record)
- **Room Number** — e.g., "101," "B-203"
- **Room Type**:

| Type | Typical Capacity |
|------|-----------------|
| **Single** | 1 student |
| **Double** | 2 students |
| **Triple** | 3 students |
| **Dormitory** | 4 or more students |

- **Bed Count** — number of beds in the room
- **Monthly Rent** — the charge for this room
- **Facilities** — notes about room amenities (e.g., "AC, Attached Bathroom, Study Table")

### Room Status

| Status | Meaning |
|--------|---------|
| **Available** | Has at least one free bed |
| **Occupied** | All beds are taken |
| **Under Maintenance** | Room is temporarily unavailable (repairs, cleaning) |

---

## Hostel Bed

Individual beds within a room — used for precise allocation tracking.

- **Hostel Room** — which room
- **Bed Number** — e.g., "Bed 1," "Bed 2"
- **Status** — **Available** or **Occupied** (updated automatically when students are allocated or vacate)

---

## Hostel Allocation

A **Hostel Allocation** assigns a specific student to a specific bed in a specific room for a period of time.

### What You Fill In

- **Student** — who is being allocated
- **Hostel** — which hostel
- **Room** — which room
- **Bed** — which bed in that room
- **Academic Year** and **Term** — when the allocation is valid
- **Allotment Date** — when the student moves in
- **Vacating Date** — when the student is expected to leave (or actually leaves)
- **Monthly Rent** — auto-filled from the room, can be adjusted

### Allocation Status

| Status | Meaning |
|--------|---------|
| **Active** | Student currently occupies this bed |
| **Vacated** | Student has left |
| **Transferred** | Student moved to a different room or hostel |

When an allocation is created, the bed status automatically changes to **Occupied**. When the student vacates, the bed becomes **Available** again.

---

## Hostel Complaint

Students or staff can log complaints about hostel issues.

### What You Fill In

- **Student** — who is raising the complaint (optional — staff can raise them too)
- **Hostel** and **Room** — where the issue is
- **Complaint Type**:

| Type | Examples |
|------|---------|
| **Maintenance** | Broken window, plumbing leak, electrical fault |
| **Cleanliness** | Unclean bathroom, pest problem |
| **Security** | Door lock broken, unauthorized entry |
| **Other** | Noise, roommate conflict, etc. |

- **Priority** — Low, Medium, or High
- **Description** — detailed explanation of the issue

### Complaint Status

| Status | Meaning |
|--------|---------|
| **Open** | Just reported, not yet acted upon |
| **In Progress** | Someone is working on it |
| **Resolved** | The issue has been fixed |
| **Closed** | Verified resolved and closed |

When resolved, fill in the **Resolution Details** field to document what was done.

---

## Hostel Visitor Log

Track who visits the hostel and when they leave — important for security.

### What You Fill In

- **Hostel** — which hostel they're visiting
- **Visiting Student** — which student they're coming to see
- **Visitor Name** — the visitor's full name
- **Visitor CNIC** — the visitor's national ID (for security)
- **Purpose** — reason for the visit
- **Check In Time** — when the visitor arrived (date and time)
- **Check Out Time** — when the visitor left

---

## Step-by-Step: Managing Hostel Operations

### Setting Up at the Start of a Year

1. **Create Hostel records** for each building (if not already done)
2. **Add Rooms** with their type, capacity, and rent
3. **Add Beds** within each room
4. **Allocate students** — create Hostel Allocation records linking each student to their assigned bed

### During the Semester

- **Complaints** — Students report issues; staff updates the status as work progresses
- **Transfers** — If a student needs to move rooms, mark the current allocation as "Transferred" and create a new one
- **Visitors** — Log every visitor at check-in and record their check-out time

### End of Semester/Year

- Mark allocations as **Vacated** for students who are leaving
- The room and bed statuses update automatically

---

## Reports

| Report | What It Shows |
|--------|--------------|
| **Hostel Occupancy** | Current occupancy rates by hostel, floor, and room type — shows available beds, occupied beds, and occupancy percentage |

---

## Tips

- **Finding available rooms:** Filter the Hostel Room list by status = "Available" to quickly see where you have space
- **Rent tracking:** Monthly rent from hostel allocations can be linked to fee generation — check with your administration on the fee integration
- **Security audits:** The Visitor Log provides a complete record for security reviews — filter by date range to see all visitors for a specific period
