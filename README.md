# 🏋️ Fitness Influencer Coaching Platform – ER Diagram

## 📌 About this project

This project is about designing a database for an online fitness coaching platform.

Usually, fitness influencers start by managing clients through Instagram DMs and video calls. But as the number of clients grows, it becomes difficult to track everything manually. So this system is designed to organize the entire coaching process in a structured way.

---

## 🖼️ ER Diagram

![ER Diagram](./fitness-eraser.png)

---

## 💡 What this system does

This platform supports the full journey of an online coaching business:

- Trainers can create different fitness programs
- Clients can sign up and purchase these plans
- Each purchase becomes a subscription with a defined duration
- Trainers can schedule sessions with clients
- Clients can submit regular check-ins
- Progress like weight and measurements is tracked over time
- Payments are recorded
- Trainers can provide feedback throughout the journey

---

## 🧩 Main tables explained

### Users

Stores common details for everyone using the platform.  
Both trainers and clients are created from here.

### Trainers

Contains trainer-specific details like:

- bio
- specialization
- experience
- pricing

### Clients

Stores client-related fitness details such as:

- goals
- activity level
- medical conditions
- basic body info

### Plans

These are the coaching programs created by trainers (for example: fat loss plan, consultation, etc.).

### Subscriptions

This is the core part of the system.  
Whenever a client buys a plan, a subscription is created.

It connects:

- client
- trainer
- plan
- start and end date

---

## 📅 Coaching flow

### Sessions

Used for scheduled interactions like:

- consultation calls
- progress review calls

### Check-ins

Clients submit regular updates (usually weekly) about how they are doing.

### Progress Logs

Stores measurable data such as:

- weight
- body measurements

This helps track actual physical progress over time.

---

## 📝 Trainer Notes

Trainer feedback is stored separately so it can be linked to:

- a session
- a check-in  
  or just general coaching notes

---

## 💳 Payments

All payments are linked to subscriptions and store:

- amount
- payment status
- payment method

---

## 🎯 Final thoughts

The goal of this design was to keep everything simple, clear, and practical.

Instead of putting everything into one table, each part of the system is separated properly.  
The subscription acts as the center that connects the entire coaching journey.

This approach makes the system easier to manage and scalable for real-world use.

---

Thanks for checking this out
