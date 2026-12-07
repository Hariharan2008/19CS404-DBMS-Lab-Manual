# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--



<img width="582" height="286" alt="644057528-2c046bba-1c46-4c41-be49-b2cbcf839c3b" src="https://github.com/user-attachments/assets/9d1f43d5-0c83-4052-98fe-5d6cdf9d6db3" />





```sql
-- INSERT INTO Employee(EmployeeID,Name,Department,Salary)
SELECT EmployeeID,Name,Department,Salary
FROM Former_employees;
```

**Output:**


<img width="663" height="206" alt="644057668-a9406a1f-c106-428a-ac75-b79fee2121ab" src="https://github.com/user-attachments/assets/59e6e7d6-f7d0-4be4-8a23-76b6beeda592" />




**Question 2**
---


<img width="658" height="389" alt="644057867-c93e11b8-a7e0-41f2-a9c9-25fb3327079c" src="https://github.com/user-attachments/assets/2a177bed-c002-4e66-b657-d76cea86779d" />




```sql
-- INSERT INTO student_details(RollNo,Name,Gender,Subject,MARKS)
VALUES(205,'Olivia Green','F',NULL,NULL),
(207,'Liam Smith','M','Mathematic',85),
(208,'Sophia Johns','F','Science',NULL);
```

**Output:**



<img width="647" height="224" alt="644058236-25e5dd3f-481f-4948-808a-e3f808631f53" src="https://github.com/user-attachments/assets/14b0e9d7-7ce0-4807-a2ec-d9afdfcd2b98" />





**Question 3**
---


<img width="655" height="330" alt="644058386-3ea1bab6-b3c7-439f-a4a0-ff2bbca9dc93" src="https://github.com/user-attachments/assets/af436a9c-3fcb-403e-ace3-0293da04cc5f" />




```sql
-- ALTER TABLE Student_details ADD MobileNumber NUMBER;
ALTER TABLE Student_details ADD Address VARCHAR(100);

```

**Output:**


<img width="661" height="318" alt="644058574-f4fe361c-cd52-4767-8c61-8cf718318dc9" src="https://github.com/user-attachments/assets/c5a2fe1c-e677-451c-aae3-a32956801c41" />




**Question 4**
---


<img width="660" height="365" alt="644058739-600d1486-d935-4262-aef4-f3773cef8767" src="https://github.com/user-attachments/assets/ea4d5b1b-f129-4cee-aeca-4e5bf2e10afe" />



```sql
-- CREATE TABLE item(
    item_id TEXT primary KEY,
    item_desc TEXT NOT NULL,
    rate INTEGER NOT NULL,
    icom_id TEXT(4),
    FOREIGN KEY(icom_id) REFERENCES company(com_id) ON UPDATE SET NULL ON DELETE SET NULL
);

```

**Output:**



<img width="646" height="278" alt="644058990-8c2d26c2-156e-422c-8ed1-34d7ce4e7719" src="https://github.com/user-attachments/assets/8cc28636-6194-4d71-aefc-c2c3b857d168" />




**Question 5**
---


<img width="659" height="422" alt="644059231-5353b6f7-6f15-43aa-9a36-3c4d36dc9dfd" src="https://github.com/user-attachments/assets/0890c575-3558-43e6-998b-235889b6cd15" />



```sql
-- ALTER TABLE customer
RENAME COLUMN city TO location;

```

**Output:**



<img width="630" height="250" alt="644059723-2a7cdd6e-6a29-4fb2-b843-fc17a51f77f4" src="https://github.com/user-attachments/assets/3ca56c1b-462b-41c2-a22d-bc9809b4bd99" />



**Question 6**
---


<img width="641" height="218" alt="644059881-dd738808-710d-479c-9c2d-bc95f9a1d870" src="https://github.com/user-attachments/assets/fb0c8064-5a23-499d-90d1-ac6d97b330c6" />



```sql
-- INSERT INTO Products(ProductID,Name,Category)
VALUES (104,'Tablet','Electronics');

```

**Output:**



<img width="652" height="237" alt="644060064-1c3ad6eb-71c9-466f-b838-51857aa8f0fe" src="https://github.com/user-attachments/assets/b5870654-dd79-4f69-b21a-b4daa4a65e07" />



**Question 7**
---


<img width="654" height="348" alt="644060229-bbf0ef1d-50ab-47b4-88db-f1147a454b1a" src="https://github.com/user-attachments/assets/b847b097-02c4-4964-8e33-108e4e9b3ff3" />




```sql
-- CREATE TABLE item(
  item_id TEXT PRIMARY KEY,
  item_desc TEXT NOT NULL,
  rate INTEGER NOT NULL,
  icom_id VARCHAR(4),
  FOREIGN KEY(icom_id) REFERENCES company (com_id) ON UPDATE CASCADE ON DELETE CASCADE
);

```

**Output:**


<img width="646" height="271" alt="644060708-19db63b1-5bbe-434f-9ae8-bcbc94719853" src="https://github.com/user-attachments/assets/39300a10-d663-4dfb-b824-13b0bdae113c" />




**Question 8**
---


<img width="637" height="311" alt="644060807-ac87ff8d-3b86-499a-ae0c-c1d5f62773c4" src="https://github.com/user-attachments/assets/678c64b6-3378-484d-bbd7-f04fe61ee61c" />




```sql
---CREATE TABLE Tasks(
    TaskID INTEGER,
    TaskName TEXT,
    DueDate DATE
);

```

**Output:**



<img width="659" height="269" alt="644060964-c4bed9eb-c9bc-49d0-b454-621bdb277830" src="https://github.com/user-attachments/assets/e0253034-ccf3-46e3-af42-630b8705c4b0" />



**Question 9**
---


<img width="661" height="283" alt="644061240-33f11353-b32c-443f-83ad-28abd45eabcb" src="https://github.com/user-attachments/assets/3dde654b-032e-4b25-bac4-a1556727ffa0" />



```sql
-- CREATE TABLE Department(
 DepartmentID INTEGER PRIMARY KEY,
 DepartmentName TEXT UNIQUE NOT NULL,
 Location TEXT

);

```

**Output:**



<img width="643" height="218" alt="644061554-6368980a-0b6d-4844-b0cd-bcd1b0bc96c4" src="https://github.com/user-attachments/assets/e4a9baf1-a948-427a-8964-0803fb541bea" />



**Question 10**
---


<img width="648" height="291" alt="644061660-93ec7f33-4aa1-459b-b5bb-a03124bbe5d9" src="https://github.com/user-attachments/assets/15374ced-c5e2-4d0c-a967-0741c5485a2f" />



```sql
-- CREATE TABLE Bonuses(
     BonusID INTEGER PRIMARY KEY,
     EmployeeID INTEGER,
     BonusAmount REAL CHECK (BonusAmount>0),
     BonusDate DATE,
     Reason TEXT NOT NULL,
     FOREIGN KEY (EmployeeID)REFERENCES Employees(EmployeeID)
);

```

**Output:**



<img width="654" height="258" alt="644061816-f0892741-097a-4f76-97bf-d02f3f31e997" src="https://github.com/user-attachments/assets/b8676188-0ccb-4180-9397-3fcea8502f9b" />




## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
