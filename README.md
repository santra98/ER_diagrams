# Parking Management System - ER Diagram

![Parking Management ER Diagram](./comicon-parking-eraser.png)

## Overview

This ER diagram represents a **Parking Management System** designed to handle vehicle entry, parking allocation, session tracking, ticketing, and payment management in a structured way.

The design separates the system into clear modules such as vehicle details, parking structure, session handling, and payment processing. This makes the database easier to understand, maintain, and scale.

---

## Main Flow

The system starts by storing vehicle information in the **VEHICLE** table.  
Each vehicle is linked to a **vehicle category** and an **access category**, which helps define what type of vehicle it is and what access level it has.

The physical parking structure is organized in multiple levels:

- A **PARKING_ZONE** contains multiple **PARKING_LEVELS**
- Each **PARKING_LEVEL** contains multiple **PARKING_SPOTS**
- Each spot belongs to a **SPOT_CATEGORY**, which helps classify the type of parking spot and its rate

When a vehicle enters the parking area, a **PARKING_TICKET** can be issued.  
That vehicle is then assigned a parking spot, and the full entry/exit record is stored in **PARKING_SESSION**.

The **PARKING_SESSION** acts as the central transaction table of the system. It connects:

- the vehicle
- the parking spot
- the parking ticket

It also stores entry time, exit time, session status, gate details, and total duration.

Once the session is completed, the related payment information is stored in the **PAYMENT** table. This includes amount charged, payment method, status, and paid time.

---

## Entity Relationships

### 1. Vehicle Classification

- **VEHICLE_CATEGORY** → **VEHICLE**
- **ACCESS_CATEGORY** → **VEHICLE**

A vehicle belongs to one category and one access type, while each category can be linked to many vehicles.

### 2. Parking Structure

- **PARKING_ZONE** → **PARKING_LEVEL**
- **PARKING_LEVEL** → **PARKING_SPOT**
- **SPOT_CATEGORY** → **PARKING_SPOT**

This creates a hierarchy where zones contain levels, and levels contain spots.

### 3. Parking Activity

- **VEHICLE** → **PARKING_SESSION**
- **PARKING_SPOT** → **PARKING_SESSION**
- **PARKING_TICKET** → **PARKING_SESSION**

Each parking session records which vehicle used which spot and under which ticket.

### 4. Payment Handling

- **PARKING_SESSION** → **PAYMENT**

Each session is connected to its payment record, allowing the system to track charges and payment status.

---

## Design Highlights

- Clear separation between **vehicle data** and **parking structure**
- Easy tracking of **parking sessions**
- Supports organized **ticket and payment management**
- Good normalization with separate tables for categories and structure
- Easy to extend later with features like reservations, staff, gates, or monthly subscriptions

---

## Conclusion

This ER diagram provides a clean and practical database design for a parking management system. It covers the core operations required for managing vehicles, parking spots, parking sessions, tickets, and payments while keeping the relationships organized and scalable.
