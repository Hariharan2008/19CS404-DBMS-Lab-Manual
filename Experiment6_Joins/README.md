# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--
From the following tables write a SQL query to find those orders where the order amount exists between 500 and 2000. Return ord_no, purch_amt, cust_name, city.

Sample table: customer customer_id | cust_name | city | grade | salesman_id -------------+----------------+------------+-------+------------- 3002 | Nick Rimando | New York | 100 | 5001 3007 | Brad Davis | New York | 200 | 5001 3005 | Graham Zusi | California | 200 | 5002 3008 | Julian Green | London | 300 | 5002 3004 | Fabian Johnson | Paris | 300 | 5006 3009 | Geoff Cameron | Berlin | 100 | 5003 3003 | Jozy Altidor | Moscow | 200 | 5007 3001 | Brad Guzan | London | | 5005

Sample table: orders ord_no purch_amt ord_date customer_id salesman_id

70001 150.5 2012-10-05 3005 5002 70009 270.65 2012-09-10 3001 5005 70002 65.26 2012-10-05 3002 5001 70004 110.5 2012-08-17 3009 5003 70007 948.5 2012-09-10 3005 5002 70005 2400.6 2012-07-27 3007 5001 70008 5760 2012-09-10 3002 5001 70010 1983.43 2012-10-10 3004 5006 70003 2480.4 2012-10-10 3009 5003 70012 250.45 2012-06-27 3008 5002 70011 75.29 2012-08-17 3003 5007 70013 3045.6 2012-04-25 3002 5001

```sql
SELECT o.ord_no,
o.purch_amt,
c.cust_name,
c.city
FROM orders o
INNER JOIN customer c
  ON o.customer_id=c.customer_id
WHERE o.purch_amt BETWEEN 500 AND 2000;
```

**Output:**



<img width="659" height="198" alt="644167503-9d614b9b-e3ba-4933-b5d5-2e0bc9733a6f" src="https://github.com/user-attachments/assets/65e8b11e-0ffb-4798-8e0f-85a727b64690" />




**Question 2**
---
From the following tables write a SQL query to find the salesperson(s) and the customer(s) he represents. Return Customer Name, city, Salesman, commission.

Sample table: customer

customer_id | cust_name | city | grade | salesman_id -------------+----------------+------------+-------+------------- 3002 | Nick Rimando | New York | 100 | 5001 3007 | Brad Davis | New York | 200 | 5001 3005 | Graham Zusi | California | 200 | 5002 3008 | Julian Green | London | 300 | 5002 3004 | Fabian Johnson | Paris | 300 | 5006 3009 | Geoff Cameron | Berlin | 100 | 5003 3003 | Jozy Altidor | Moscow | 200 | 5007 3001 | Brad Guzan | London | | 5005 Sample table: salesman

salesman_id | name | city | commission -------------+------------+----------+------------ 5001 | James Hoog | New York | 0.15 5002 | Nail Knite | Paris | 0.13 5005 | Pit Alex | London | 0.11 5006 | Mc Lyon | Paris | 0.14 5007 | Paul Adam | Rome | 0.13 5003 | Lauson Hen | San Jose | 0.12

```sql
SELECT c.cust_name AS "Customer Name",
c.city,
s.name AS Salesman,
s.commission
FROM customer c
INNER JOIN salesman s
  ON c.salesman_id=s.salesman_id;
  
```

**Output:**




<img width="660" height="416" alt="644168786-5ea19543-8051-4ce3-bb6f-2520fa3b4cfc" src="https://github.com/user-attachments/assets/40143b7a-3d27-49b6-b827-49c322656ac1" />



**Question 3**
---
From the following tables write a SQL query to locate those salespeople who do not live in the same city where their customers live and have received a commission of more than 12% from the company. Return Customer Name, customer city, Salesman, salesman city, commission. Sample table: customer customer_id | cust_name | city | grade | salesman_id -------------+----------------+------------+-------+------------- 3002 | Nick Rimando | New York | 100 | 5001 3007 | Brad Davis | New York | 200 | 5001 3005 | Graham Zusi | California | 200 | 5002 3008 | Julian Green | London | 300 | 5002 3004 | Fabian Johnson | Paris | 300 | 5006 3009 | Geoff Cameron | Berlin | 100 | 5003 3003 | Jozy Altidor | Moscow | 200 | 5007 3001 | Brad Guzan | London | | 5005 Sample table: salesman salesman_id | name | city | commission -------------+------------+----------+------------ 5001 | James Hoog | New York | 0.15 5002 | Nail Knite | Paris | 0.13 5005 | Pit Alex | London | 0.11 5006 | Mc Lyon | Paris | 0.14 5007 | Paul Adam | Rome | 0.13 5003 | Lauson Hen | San Jose | 0.12

```sql
SELECT c.cust_name AS "Customer Name",
c.city,
s.name AS Salesman,
s.city,
s.commission
FROM customer c
JOIN salesman s
  ON c.salesman_id=s.salesman_id
WHERE c.city<>s.city AND s.commission>0.12;
```

**Output:**



<img width="660" height="235" alt="644169640-eb113d7d-e635-44de-b914-4075bb8b68ec" src="https://github.com/user-attachments/assets/6bb22f0e-86ef-4c5d-9820-ffbee794ce04" />



**Question 4**
---
Write the SQL query that achieves the selection of all columns from the "customer" table (aliased as "c"), with a left join on the "salesman_id" column and a condition filtering for salesman with the name 'Mc Lyon'.

Customer Table: (customer_id, cust_name, city, grade, salesman_id) Salesman Table: (salesman_id, name, city, commission)

```sql
SELECT
c.customer_id,
c.cust_name,
c.city,
c.grade,
s.salesman_id
FROM customer c
LEFT JOIN salesman s
  ON c.salesman_id=s.salesman_id
WHERE s.name="Mc Lyon";
```

**Output:**




<img width="665" height="138" alt="644170084-1e480537-6fcb-49f6-a542-f969e6e36090" src="https://github.com/user-attachments/assets/8bc3642c-1404-4a6a-85b9-4ccb8a79192c" />




**Question 5**
---
Write an SQL query to select all columns from the 'customer' table (aliased as 'c') by performing a LEFT JOIN with the 'orders' table on the 'customer_id' column, including only those orders where the order date falls between '2012-08-01' and '2012-08-30'.

'customer' Table: (customer_id, cust_name, city, grade, salesman_id) 'orders' Table: (ord_no, purch_amt, ord_date, customer_id, salesman_id)

```sql
SELECT
c.*
FROM customer c
LEFT JOIN orders o
  ON c.customer_id=o.customer_id
WHERE o.ord_date BETWEEN "2012-08-01" AND "2012-08-30";
```

**Output:**




<img width="661" height="174" alt="644170588-5ad927bb-105a-4e74-ba67-b32017040ea7" src="https://github.com/user-attachments/assets/72828176-a789-48e7-847c-b3e252975154" />




**Question 6**
---
Write the SQL query that achieves the selection of the first name from the "patients" table and all columns from the "surgeries" table, with an inner join on the "patient_id" column. Include conditions to filter for patients discharged between '2024-03-01' and '2024-03-31' but not admitted during the same period. PATIENTS TABLE: name type

patient_id INT first_name VARCHAR(50) last_name VARCHAR(50) date_of_birth DATE admission_date DATE discharge_date DATE doctor_id INT SURGERIES TABLE: name type

surgery_id INT patient_id INT surgeon_id INT surgery_date DATE

```sql
SELECT p.first_name,s.*
FROM patients p
INNER JOIN surgeries s
  ON p.patient_id=s.patient_id
WHERE discharge_date BETWEEN "2024-03-01" AND "2024-03-31";

```

**Output:**


<img width="657" height="139" alt="644171271-01d239bd-f095-4e23-b00b-fdf19dd7f2be" src="https://github.com/user-attachments/assets/b1934150-66c6-4a94-a3fe-5199d272cdfa" />




**Question 7**
---
Write the SQL query that accomplishes the selection of the first name from the "patients" table and all columns from the "surgeries" table, with an inner join on the "patient_id" column and a condition filtering for patients with the first name 'Alice'. PATIENTS TABLE:

name type

patient_id INT first_name VARCHAR(50) last_name VARCHAR(50) date_of_birth DATE admission_date DATE discharge_date DATE doctor_id INT SURGERIES TABLE:

name type

surgery_id INT patient_id INT surgeon_id INT surgery_date DATE
```sql
SELECT p.first_name,s.*
FROM patients p
INNER JOIN surgeries s
  ON p.patient_id=s.patient_id
WHERE p.first_name="Alice";
```

**Output:**




<img width="660" height="131" alt="644172105-74a88099-f1c4-45a1-ae11-047f62534742" src="https://github.com/user-attachments/assets/aa61dfb8-6594-4bc7-810b-f8cd77fb2f06" />




**Question 8**
---
From the following tables write a SQL query to find those customers with a grade less than 300. Return cust_name, customer city, grade, Salesman, salesmancity. The result should be ordered by ascending customer_id.

Sample table: customer

customer_id | cust_name | city | grade | salesman_id -------------+----------------+------------+-------+------------- 3002 | Nick Rimando | New York | 100 | 5001 3007 | Brad Davis | New York | 200 | 5001 3005 | Graham Zusi | California | 200 | 5002 3008 | Julian Green | London | 300 | 5002 3004 | Fabian Johnson | Paris | 300 | 5006 3009 | Geoff Cameron | Berlin | 100 | 5003 3003 | Jozy Altidor | Moscow | 200 | 5007 3001 | Brad Guzan | London | | 5005 Sample table: salesman

salesman_id | name | city | commission -------------+------------+----------+------------ 5001 | James Hoog | New York | 0.15 5002 | Nail Knite | Paris | 0.13 5005 | Pit Alex | London | 0.11 5006 | Mc Lyon | Paris | 0.14 5007 | Paul Adam | Rome | 0.13 5003 | Lauson Hen | San Jose | 0.12

```sql
SELECT
c.cust_name,
c.city,
c.grade,
s.name AS Salesman,
s.city
FROM customer c
INNER JOIN salesman s
  ON c.salesman_id=s.salesman_id
WHERE c.grade<300
ORDER BY c.customer_id ASC;
```

**Output:**





<img width="662" height="287" alt="644172431-7ecca566-6b2a-47a7-b42b-c91af1f6ec10" src="https://github.com/user-attachments/assets/f7972d3d-96fa-43a3-9414-349eb66819e3" />




**Question 9**
---
write a SQL query to find the salesperson and customer who reside in the same city. Return Salesman, cust_name and city.

Sample table: salesman

salesman_id | name | city | commission -------------+------------+----------+------------ 5001 | James Hoog | New York | 0.15 5002 | Nail Knite | Paris | 0.13 5005 | Pit Alex | London | 0.11 5006 | Mc Lyon | Paris | 0.14 5007 | Paul Adam | Rome | 0.13 5003 | Lauson Hen | San Jose | 0.12 Sample table: customer

customer_id | cust_name | city | grade | salesman_id -------------+----------------+------------+-------+------------- 3002 | Nick Rimando | New York | 100 | 5001 3007 | Brad Davis | New York | 200 | 5001 3005 | Graham Zusi | California | 200 | 5002 3008 | Julian Green | London | 300 | 5002 3004 | Fabian Johnson | Paris | 300 | 5006 3009 | Geoff Cameron | Berlin | 100 | 5003 3003 | Jozy Altidor | Moscow | 200 | 5007 3001 | Brad Guzan | London | | 5005

```sql
SELECT s.name AS Salesman,
c.cust_name,c.city
FROM salesman s
JOIN customer c
  ON s.city=c.city;
```

**Output:**




<img width="580" height="342" alt="644173036-2816adb8-4ea1-485d-89c9-d0d997947c18" src="https://github.com/user-attachments/assets/24ed57a7-53d3-4cd3-b6eb-77646bc77641" />




**Question 10**
---
Write the SQL query that achieves the selection of the first name from the "patients" table, with an inner join on the "patient_id" column and a condition filtering for surgeries with a surgery date of '2024-01-15'.:

PATIENTS TABLE:

name type
---

patient_id INT first_name VARCHAR(50) last_name VARCHAR(50) date_of_birth DATE admission_date DATE discharge_date DATE doctor_id INT SURGERIES TABLE:

name type

---

surgery_id INT patient_id INT surgeon_id INT surgery_date DATE


```sql
SELECT p.first_name
FROM patients p
INNER JOIN surgeries s
  ON p.patient_id=s.patient_id
WHERE s.surgery_date="2024-01-15";
```

**Output:**




<img width="233" height="184" alt="644173408-7e7b95f1-5f22-4d9c-a383-8301f94d9d76" src="https://github.com/user-attachments/assets/c855ce90-0319-4d38-9ca4-a846d0c984af" />



## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
