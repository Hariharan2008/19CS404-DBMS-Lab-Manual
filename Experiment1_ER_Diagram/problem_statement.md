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





<img width="662" height="412" alt="643316014-bcfe5322-1fb9-41bf-af39-a7122ed704db" src="https://github.com/user-attachments/assets/b0107edf-910b-467a-a924-c83584f300b7" />





### Entities and Attributes




<img width="669" height="408" alt="643316241-c5d68d66-dd66-4b8e-b6af-2be809056adc" src="https://github.com/user-attachments/assets/8c7e4d73-500e-481e-9f24-bbb640eb2e4b" />





### Relationships and Constraints





<img width="670" height="346" alt="643316342-bb41df72-f112-489a-96e2-90a15df10bd0" src="https://github.com/user-attachments/assets/561a08ad-3cf7-4128-ad8b-63d00ec78f71" />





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



<img width="660" height="459" alt="643316558-624c269c-048c-48de-bd94-42121812085c" src="https://github.com/user-attachments/assets/d08112e8-5f51-4afc-9f6d-a89904651d9d" />





### Entities and Attributes




<img width="666" height="398" alt="643316703-e5c37d05-a4ba-43b6-bbbd-24bd14a23d48" src="https://github.com/user-attachments/assets/cf9d9ce7-9cac-460e-a2e9-723ca78db98a" />






### Relationships and Constraints





<img width="670" height="288" alt="643316812-e6eb89f1-731a-4de3-9569-39af86cf4b30" src="https://github.com/user-attachments/assets/1d5c3543-825b-43d7-9379-6cebd8fb729a" />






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





<img width="664" height="266" alt="643317202-d46a1006-48a1-4af9-a4c8-f7e4f9ab2c9e" src="https://github.com/user-attachments/assets/59ff8385-8bdb-4457-a7bf-eac8ad9fa191" />






### Entities and Attributes





<img width="669" height="401" alt="643317297-a02aa736-166c-4189-9829-a86239a4caa9" src="https://github.com/user-attachments/assets/ee6407b4-db40-4ec9-8254-63f0c10bfa0c" />





### Relationships and Constraints





<img width="667" height="358" alt="643317582-20f80691-a186-4e21-9976-dd598ebf0a65" src="https://github.com/user-attachments/assets/7d33ae33-51f0-49c7-a33e-c1c1c8d0a421" />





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
