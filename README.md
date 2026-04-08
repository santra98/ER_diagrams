# Clinic Management System ER Diagram

[Clinic ER Diagram](./clinic_eraser.png)

## Overview

This ER diagram represents a clinic system that manages patients, doctors, appointments, consultations, diagnostic tests, reports, and payments.

---

## Workflow / System Flow

1. **Patient Registration**
   - Patients are stored in the system and can visit the clinic multiple times.

2. **Doctor & Department**
   - Doctors belong to departments.
   - Each doctor can attend multiple patients.

3. **Appointment Booking**
   - A patient books an appointment with a doctor.
   - Appointment includes status such as scheduled, confirmed, completed, or cancelled.

4. **Consultation (Visit)**
   - An appointment may result in a consultation.
   - During consultation, diagnosis and follow-up details are recorded.

5. **Diagnostic Tests**
   - During a consultation, the doctor can prescribe one or more diagnostic tests.
   - This is handled through the `Consultation_test` table.

6. **Report Generation**
   - After a test is processed, a report is generated.
   - Reports contain findings and are linked back to the test/consultation.

7. **Payment**
   - Payments are recorded for appointments.
   - Includes amount, method, status, and transaction reference.

---

## Summary

This design clearly separates:

- booking (appointment)
- actual visit (consultation)
- diagnostics (tests & reports)
- billing (payment)

It supports multiple visits, multiple tests per consultation, and proper tracking of reports and payments in a structured way.
