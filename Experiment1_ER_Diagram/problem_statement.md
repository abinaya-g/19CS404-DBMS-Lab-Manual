# ER Diagram Workshop – Submission Template

## Objective
To understand and apply ER modeling concepts by creating ER diagrams for real-world applications.

## Purpose
Gain hands-on experience in designing ER diagrams that represent database structure including entities, relationships, attributes, and constraints.

---

# Scenario A: City Fitness Club Management

**Business Context:**  
FlexiFit Gym wants a database to manage its members, trainers, and fitness programs.

**Requirements:**  
- Members register with name, membership type, and start date.  
- Each member can join multiple programs (Yoga, Zumba, Weight Training).  
- Trainers assigned to programs; a program may have multiple trainers.  
- Members may book personal training sessions with trainers.  
- Attendance recorded for each session.  
- Payments tracked for memberships and sessions.

### ER Diagram:



<img width="662" height="412" alt="643316014-bcfe5322-1fb9-41bf-af39-a7122ed704db" src="https://github.com/user-attachments/assets/65436b15-b06e-4f4f-b7bb-f4012e54bdf2" />





### Entities and Attributes



<img width="669" height="408" alt="643316241-c5d68d66-dd66-4b8e-b6af-2be809056adc" src="https://github.com/user-attachments/assets/53740d3d-cb85-4601-8b5f-81b4d2bad6a9" />




### Relationships and Constraints



<img width="670" height="346" alt="643316342-bb41df72-f112-489a-96e2-90a15df10bd0" src="https://github.com/user-attachments/assets/9b00e53d-0e6f-4cef-8d3f-85527de1deac" />




### Assumptions
- Each member has a unique MemberID and can join multiple fitness programs.
- Each trainer can teach multiple programs and conduct multiple personal training sessions.


- Every payment is made by one member and attendance is recorded for every training session.



---

# Scenario B: City Library Event & Book Lending System

**Business Context:**  
The Central Library wants to manage book lending and cultural events.

**Requirements:**  
- Members borrow books, with loan and return dates tracked.  
- Each book has title, author, and category.  
- Library organizes events; members can register.  
- Each event has one or more speakers/authors.  
- Rooms are booked for events and study.  
- Overdue fines apply for late returns.

### ER Diagram:


<img width="660" height="459" alt="643316558-624c269c-048c-48de-bd94-42121812085c" src="https://github.com/user-attachments/assets/237c3823-d4da-4d28-bff7-d9ffc0aae05f" />




### Entities and Attributes


<img width="666" height="398" alt="643316703-e5c37d05-a4ba-43b6-bbbd-24bd14a23d48" src="https://github.com/user-attachments/assets/ab8c4dbe-f0a3-48fd-86f9-3b8be26d2674" />





### Relationships and Constraints



<img width="670" height="288" alt="643316812-e6eb89f1-731a-4de3-9569-39af86cf4b30" src="https://github.com/user-attachments/assets/8d64e941-41e3-4ed8-ab45-4c7ab404ddce" />





### Assumptions
- Each member can borrow multiple books, but each loan record belongs to one member and one book. 
- Every event is conducted in one room and may have one or more speakers. 
- Overdue fines are applied only when a borrowed book is returned after its due date.

---

# Scenario C: Restaurant Table Reservation & Ordering

**Business Context:**  
A popular restaurant wants to manage reservations, orders, and billing.

**Requirements:**  
- Customers can reserve tables or walk in.  
- Each reservation includes date, time, and number of guests.  
- Customers place food orders linked to reservations.  
- Each order contains multiple dishes; dishes belong to categories (starter, main, dessert).  
- Bills generated per reservation, including food and service charges.  
- Waiters assigned to serve reservations.

### ER Diagram:




<img width="664" height="266" alt="643317202-d46a1006-48a1-4af9-a4c8-f7e4f9ab2c9e" src="https://github.com/user-attachments/assets/cf3d9101-0306-4685-add9-cec6d14623ad" />




### Entities and Attributes



<img width="669" height="401" alt="643317297-a02aa736-166c-4189-9829-a86239a4caa9" src="https://github.com/user-attachments/assets/f48802a7-290d-4afc-b865-b25ada41f099" />





### Relationships and Constraints




<img width="667" height="358" alt="643317582-20f80691-a186-4e21-9976-dd598ebf0a65" src="https://github.com/user-attachments/assets/e7df0631-bdf0-41b4-a6ce-45d622fd8edf" />







### Assumptions
- A customer can make multiple reservations, but each reservation belongs to only one customer.
- Every reservation is assigned to one table and one waiter.
- Each reservation generates one bill, and an order can contain multiple dishes.



---

## Instructions for Students

1. Complete **all three scenarios** (A, B, C).  
2. Identify entities, relationships, and attributes for each.  
3. Draw ER diagrams using **draw.io / diagrams.net** or hand-drawn & scanned.  
4. Fill in all tables and assumptions for each scenario.  
5. Export the completed Markdown (with diagrams) as **a single PDF**
