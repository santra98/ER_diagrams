# 🚀 Elevator Management System - ER Diagram

![ER Diagram](./elevator_eraser.png)

## 📌 Overview

This project represents the database design for an **Elevator Management System** used in buildings to manage elevators, floor requests, ride assignments, and maintenance.

---

## 🧱 Core Structure

### 🏢 Buildings & Infrastructure

- A **Building** contains multiple floors and elevator shafts.
- Each **Floor** belongs to a building and has accessibility details.
- **Elevator Shafts** define the vertical range (min → max floors).
- **Elevators** are installed inside shafts and operate within buildings.

---

### 🛗 Elevator Operations

- Elevators can serve multiple floors (via `ELEVATOR_FLOOR_SERVICE`).
- Each elevator has a real-time **status**:
  - current floor
  - direction
  - operational state

---

### 📩 Floor Requests

- Users can request elevators by selecting:
  - origin floor
  - destination floor
- Each request belongs to a building and is tracked with status.

---

### 🎯 Ride Assignment & Execution

- Requests are assigned to elevators via `RIDE_ASSIGNMENTS`.
- Each assignment represents which elevator handles a request.
- Completed rides are stored in `RIDE_LOGS`, including:
  - pickup & drop floors
  - duration
  - passenger count

---

### 🛠 Maintenance

- Elevator maintenance is tracked in `MAINTENANCE_RECORDS`.
- Includes:
  - type of maintenance
  - technician details
  - timestamps (scheduled → completed)
  - notes

---

## 🔄 Flow of the System

1. A user creates a **floor request**
2. The system assigns an **elevator**
3. The elevator completes the ride
4. The ride is stored in **ride logs**
5. Elevator status is continuously updated
6. Maintenance is recorded when required

---

## 💡 Design Highlights

- Clean separation of concerns (buildings, operations, logs, maintenance)
- Supports multiple elevators per building
- Handles many-to-many relationship between elevators and floors
- Tracks full lifecycle of a ride (request → assignment → completion)
- Scalable for real-world smart building systems

---

## 🧾 Summary

This ER diagram models a **real-world elevator system** with proper normalization and clear relationships.  
It ensures efficient tracking of elevator operations, improves maintainability, and supports future scalability.

---
