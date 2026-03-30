#  Distributed E-Commerce Order Engine

##  Project Overview

This project simulates a **real-world backend system** for an e-commerce platform like Amazon or Flipkart. It is designed to handle complex scenarios such as multiple users accessing products, inventory conflicts, payment failures, and system recovery.

The application is built as a **menu-driven CLI system** and focuses on maintaining **data consistency, concurrency handling, and fault tolerance**.

---

##  Objectives

* Manage products and inventory efficiently
* Handle multi-user cart operations
* Process orders with failure handling and rollback
* Simulate real-world backend behaviors like locks, events, and transactions
* Ensure no data corruption under concurrent operations

---

##  Features Implemented

### Product Management

* Add new products with unique IDs
* Update stock (no negative values allowed)
* View all available products

---

###  Multi-User Cart System

* Separate cart for each user
* Add, remove, and update items
* Cart automatically syncs with inventory

---

###  Real-Time Stock Reservation

* Stock is reserved when items are added to cart
* Stock is released when removed from cart
* Prevents overselling

---

###  Concurrency Handling

* Simulates multiple users accessing the same product
* Implements logical locking mechanism
* Ensures only valid transactions succeed

---

###  Order Placement Engine

* Converts cart into an order
* Steps:

  1. Validate cart
  2. Calculate total
  3. Lock stock
  4. Create order
  5. Clear cart
* Fully **atomic operation** (all or nothing)

---

###  Payment Simulation

* Random success or failure
* On failure:

  * Stock is restored
  * Order is cancelled

---

###  Transaction Rollback System

* If any step fails:

  * Undo all previous operations
  * Maintain system consistency

---

###  Order State Machine

Valid order states:

* CREATED → PENDING_PAYMENT → PAID → SHIPPED → DELIVERED
* FAILED
* CANCELLED

✔ Prevents invalid state transitions

---

###  Discount & Coupon Engine

* 10% discount for orders > ₹1000
* Extra 5% discount for quantity > 3
* Coupon support:

  * SAVE10 → 10% off
  * FLAT200 → ₹200 off
* Prevents invalid combinations

---

###  Inventory Alert System

* Displays low-stock products
* Prevents purchase when stock is zero

---

###  Order Management

* View all orders
* Search by order ID
* Filter orders:

  * Completed
  * Cancelled
  * Failed

---

###  Order Cancellation Engine

* Cancel existing orders
* Restores stock
* Prevents duplicate cancellation

---

###  Return & Refund System

* Supports partial returns
* Updates stock and order total

---

###  Event-Driven System

* Simulates event queue:

  * ORDER_CREATED
  * PAYMENT_SUCCESS
  * INVENTORY_UPDATED
* Events are processed sequentially
* Failure stops further execution

---

###  Inventory Reservation Expiry

* Reserved stock expires after a time limit
* Automatically released

---

###  Audit Logging System

* Immutable logs for all actions
* Example:

  ```
  [Time] USER_1 added PRODUCT_2 qty=3
  [Time] ORDER_101 created
  ```

---

###  Fraud Detection System

* Flags user if:

  * 3 orders within 1 minute
  * High-value transactions

---

###  Failure Injection System

* Random failures in:

  * Payment
  * Order creation
  * Inventory update
* System recovers safely

---

###  Idempotency Handling

* Prevents duplicate orders on repeated actions

---

###  Microservice Simulation

System is divided into modules:

* Product Service
* Cart Service
* Order Service
* Payment Service

Ensures:

* Loose coupling
* Clean architecture

---

##  Project Structure

```
ecommerce_engine/
│
├── main.py
├── models/
├── services/
├── utils/
└── data/
```

---

##  Tech Stack

* Python
* Object-Oriented Programming (OOP)
* CLI-based Interface
* Threading (for concurrency simulation)

---

##  How to Run

1. Clone the repository:

```
git clone https://github.com/<your-username>/Ecommerce_Order_Engine_Hackathon
```

2. Navigate to project folder:

```
cd ecommerce_engine
```

3. Run the application:

```
python main.py
```

---

##  Sample Test Scenarios

* Multiple users adding same product simultaneously
* Payment failure and rollback
* Applying coupons and discounts
* Cancelling and returning orders
* Simulating system failures

---

##  Design Approach

* Modular architecture with separation of concerns
* Service-based design (simulated microservices)
* Locking mechanism for concurrency control
* Event-driven workflow for system operations
* Robust error handling and rollback system

---

##  Assumptions

* Data is stored in-memory (no database used)
* CLI-based interaction (no UI)
* Concurrency is simulated using threads
* Payment system is mocked

---

##  Future Enhancements

* Integrate real database (MySQL / MongoDB)
* Add REST APIs (Flask / FastAPI)
* Build frontend UI
* Deploy as distributed microservices

---

##  Conclusion

This project demonstrates how a real-world e-commerce backend system handles **concurrency, transactions, failures, and scalability challenges**. It is designed to be **interview-ready and production-oriented**.

---
