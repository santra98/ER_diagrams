# 🛍️ Thrift & Handmade Store – ER Diagram

## 📊 ER Diagram

![ER Diagram](./InstagramThriftStore.drawio.png)

---

## 📌 Overview

This project presents the database design for a small Instagram-based store that sells both **thrifted clothing** and **handmade products**.

As the business grows beyond handling orders through DMs and WhatsApp, it becomes important to organize data related to products, inventory, customers, orders, payments, and deliveries. This ER diagram models that system in a structured and scalable way.

---

## 🧠 Design Considerations

A key part of the design was handling the difference between **thrift items** and **handmade items**:

- Thrift items are typically **unique (single piece)**
- Handmade items can be **produced in multiple quantities**

To support this, the design separates:

- `PRODUCTS` → general product information
- `INVENTORY_ITEMS` → actual stock available for sale

This separation keeps the model flexible and closer to real-world usage.

---

## 🧱 Entities

### **CUSTOMERS**

Stores customer details such as name, contact information, and address.

- One customer can place multiple orders.

---

### **PRODUCTS**

Stores general information about items.

Includes:

- product name, type, category
- description and brand
- base price

Does not track stock directly.

---

### **INVENTORY_ITEMS**

Represents actual sellable stock.

Includes:

- size, color, condition
- quantity available
- unit price
- batch information

This table handles both:

- unique thrift items (`is_unique_piece = true`)
- multi-unit handmade items

---

### **ORDERS**

Stores order-level details.

Includes:

- customer reference
- order date and status
- pricing summary

---

### **ORDER_ITEMS**

A junction table between `ORDERS` and `INVENTORY_ITEMS`.

This allows:

- one order to contain multiple items
- one item to appear in multiple orders

Stores:

- quantity
- price at the time of purchase
- subtotal

---

### **PAYMENTS**

Stores payment details for each order.

Includes:

- payment method
- payment status
- amount paid
- transaction reference

Supports multiple payment records per order if needed.

---

### **SHIPMENTS**

Stores delivery and tracking information.

Includes:

- shipping address
- courier details
- tracking number
- delivery status

Linked to orders and may not exist immediately after order creation.

---

## 🔗 Relationships

- One **customer → many orders**
- One **product → many inventory items**
- One **order → many order items**
- One **inventory item → many order items**
- One **order → many payments**
- One **order → one shipment**

---

## 🔄 System Flow

1. Products are created
2. Inventory is added
3. A customer places an order
4. Order items record purchased products
5. Payment is processed
6. Shipment is created and tracked

---

## 📌 Summary

This ER diagram reflects a practical approach to managing a small but growing online store. The structure is simple, organized, and designed to scale with the business.
