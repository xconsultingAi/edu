# Transport Management — User Guide

This module manages campus transportation — routes, vehicles, student allocations, and vehicle maintenance.

---

## Overview

```
1. Register Vehicles            →  Buses, vans, and their details
2. Define Routes & Stops        →  Pickup/drop routes with stop locations
3. Allocate Students            →  Assign students to routes and stops
4. Track Maintenance            →  Log repairs, services, and costs
```

---

## Vehicle

A **Vehicle** record represents each bus, van, or car in your transport fleet.

### What You Fill In

- **Vehicle Name** — a friendly name (e.g., "Bus 1 — Blue Line")
- **Registration Number** — the official number plate
- **Vehicle Type** — Bus, Van, or Car
- **Capacity** — how many passengers it can carry
- **Campus** — which campus it serves
- **Driver** — the assigned driver (links to an Employee record)
- **Fuel Type** — Diesel, Petrol, CNG, or Electric
- **Insurance Expiry** — when the insurance policy expires
- **Fitness Certificate Expiry** — when the fitness/roadworthiness certificate expires

### Vehicle Status

| Status | Meaning |
|--------|---------|
| **Active** | In service and available for routes |
| **Under Maintenance** | Currently being repaired or serviced |
| **Retired** | No longer in use |

---

## Transport Route

A **Transport Route** defines a path that a vehicle follows — with pickup/drop stops along the way.

### What You Fill In

- **Route Name** — e.g., "Route 1 — North City"
- **Campus** — the destination (or starting point for drops)
- **Vehicle** — which vehicle runs this route
- **Driver** — the assigned driver
- **Route Type**:

| Type | Description |
|------|------------|
| **Morning Pickup** | Picks students up from stops and brings them to campus |
| **Evening Drop** | Takes students from campus to their stops |
| **Both** | Same route used for both morning and evening |

- **Departure Time** — when the vehicle leaves the first stop (or campus for drops)
- **Arrival Time** — when the vehicle reaches the last stop (or campus for pickups)

### Route Stops

Each route has a table of stops:

| Stop Name | Pickup Time | Drop Time | Area/Location |
|-----------|------------|-----------|---------------|
| F-8 Markaz | 07:00 | 17:30 | Islamabad |
| G-9 Center | 07:15 | 17:15 | Islamabad |
| Blue Area | 07:30 | 17:00 | Islamabad |
| Campus Gate | 08:00 | 16:45 | Main Campus |

---

## Transport Allocation

A **Transport Allocation** assigns a student to a specific route and stop.

### What You Fill In

- **Student** — who is using the transport
- **Transport Route** — which route they'll take
- **Stop** — which stop they'll board/disembark at
- **Academic Year** and **Term** — when this allocation is valid
- **Monthly Fee** — the transport charge for this student
- **Status** — **Active** or **Cancelled**

---

## Vehicle Maintenance Log

Keep a record of all maintenance activities for each vehicle.

### What You Fill In

- **Vehicle** — which vehicle was serviced
- **Maintenance Type** — what was done (e.g., "Oil Change," "Brake Service," "Tire Replacement")
- **Date** — when the maintenance was performed
- **Next Due Date** — when the next service is expected
- **Cost** — how much the maintenance cost
- **Vendor** — who performed the work
- **Description** — detailed notes about what was done

---

## Step-by-Step: Setting Up Transport for a New Year

### 1. Update Vehicle Records
Check that all vehicles have current insurance and fitness certificates. Mark retired vehicles appropriately.

### 2. Define or Update Routes
Create new routes or update existing ones — adjust stop times, assign vehicles and drivers.

### 3. Allocate Students
Create Transport Allocation records for each student who will use the transport service. You can filter students by program, campus, or batch to work through them systematically.

### 4. Collect Monthly Fees
The monthly transport fee from the allocation can be coordinated with the Fee module for billing.

### 5. Track Maintenance
Log every service and repair. Use the "Next Due Date" to plan upcoming maintenance and avoid breakdowns.

---

## Tips

- **Route planning:** Group stops geographically to minimize travel time
- **Capacity check:** Before allocating more students to a route, check the vehicle's capacity against existing allocations
- **Insurance alerts:** Regularly check vehicles with upcoming insurance or fitness certificate expiry dates to stay compliant
- **Cost tracking:** Use maintenance logs to track total spending per vehicle and identify vehicles that need replacement
