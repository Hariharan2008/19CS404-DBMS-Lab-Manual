# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
How many appointments are scheduled for each doctor?

```sql
SELECT DoctorID, COUNT(*) AS TotalAppointments
FROM Appointments
GROUP BY DoctorID
ORDER BY DoctorID;
```

**Output:**




<img width="574" height="506" alt="644145382-e84b81a5-df08-42d9-8b86-58cfd0ad4ff5" src="https://github.com/user-attachments/assets/ea5bdf4c-9d6a-4e0f-b514-48f787d62bab" />




**Question 2**
---
What is the average dosage prescribed for each medication?

```sql
SELECT Medication,AVG(Dosage) AS AvgDosage
FROM Prescriptions
GROUP BY Medication
ORDER BY Medication;
```

**Output:**



<img width="519" height="612" alt="644145972-d04918be-83fd-4bff-bbf6-4855b3dcc71b" src="https://github.com/user-attachments/assets/2681774d-1679-4de2-949e-710ecac1a29f" />




**Question 3**
---
How many patients are there in each city?

```sql
SELECT Address,COUNT(*) AS TotalPatients
FROM Patients
GROUP BY Address
ORDER BY Address;
```

**Output:**



<img width="506" height="334" alt="644146588-54a5df50-ced6-49e1-b574-1cdf792a1a1b" src="https://github.com/user-attachments/assets/a9b5df3b-2646-41e3-b403-7bc483a188e3" />




**Question 4**
---
Write a SQL query to return the total number of rows in the 'customer' table where the city is not Noida.

```sql
SELECT COUNT(*) AS COUNT FROM customer
WHERE city!='Noida';
```

**Output:**




<img width="262" height="222" alt="644147412-d04d4d76-34cd-43da-b9a2-f9ff21797e9e" src="https://github.com/user-attachments/assets/1aa82854-a147-471e-ad77-2fa168b1145a" />




**Question 5**
---
Write a SQL query to calculate the average purchase amount of all orders. Return average purchase amount.

Sample table: orders

ord_no purch_amt ord_date customer_id salesman_id 70001 150.5 2012-10-05 3005 5002

70009 270.65 2012-09-10 3001 5005

70002 65.26 2012-10-05 3002 5001

```sql
SELECT AVG(purch_amt) AS AVERAGE
FROM orders;
```

**Output:**



<img width="278" height="237" alt="644148572-da4381a0-9523-4517-9a81-14e431084034" src="https://github.com/user-attachments/assets/4142cd88-4ee8-4f5d-9dac-bb83317dd11c" />




**Question 6**
---
Write a SQL query to determine the number of customers who received at least one grade for their activity.

Sample table: customer

customer_id | cust_name | city | grade | salesman_id


-------------+----------------+------------+-------+-------------

```sql
    3002 | Nick Rimando   | New York   |   100 |        5001

    3007 | Brad Davis     | New York   |   200 |        5001

    3005 | Graham Zusi    | California |   200 |        5002

SELECT COUNT(*) AS COUNT FROM customer
WHERE grade IS NOT NULL;
```

**Output:**



<img width="270" height="203" alt="644149276-86847507-32bd-4727-88ac-f740c8551792" src="https://github.com/user-attachments/assets/3c26fa87-4369-4980-b9bb-a85b33c31992" />



**Question 7**
---
Write a SQL query to find how many employees have an income greater than 50K?

Table: employee

name type id INTEGER name TEXT age INTEGER city TEXT income INTEGER

```sql
SELECT COUNT(*) AS employees_count FROM employee
WHERE income>50000;
```

**Output:**


<img width="345" height="204" alt="644150135-c4f53f66-b679-4f69-863a-cff971f29384" src="https://github.com/user-attachments/assets/ac569f3a-4512-4b00-a03e-0849ddf41247" />




**Question 8**
---
Write the SQL query that achieves the grouping of data by age intervals using the expression (age/5)5, calculates the total salary sum for each group, and excludes groups where the total salary sum is not greater than 5000.

```sql
FROM customer1
GROUP BY age_group
HAVING SUM(salary)>5000;
```

**Output:**



<img width="474" height="278" alt="644150639-ccdcc229-a386-4cba-8695-f32f34cb4203" src="https://github.com/user-attachments/assets/f858b795-9e97-482a-af42-7eca4a6cac95" />




**Question 9**
---
Write the SQL query that achieves the grouping of data by city, calculates the average income for each city, and includes only those cities where the average income is greater than 500,000

```sql
SELECT city,AVG(income)
FROM employee
GROUP BY city
HAVING AVG(income)>500000;
```

**Output:**


<img width="478" height="330" alt="644151014-1bb6e0be-6151-46c6-87c3-2b81e853855b" src="https://github.com/user-attachments/assets/92dc8e69-725d-4ec8-a8ee-ec7f8f3e866e" />




**Question 10**
---
Write the SQL query that achieves the grouping of data by occupation, calculates the average work hours for each occupation, and includes only those occupations where the average work hour falls between 10 and 12.

```sql
SELECT occupation,AVG(workhour)
FROM employee1
GROUP BY occupation
HAVING AVG(workhour) BETWEEN 10 AND 12;
```

**Output:**



<img width="513" height="302" alt="644151600-1ca9a430-324a-454f-a090-5e68a8bfb437" src="https://github.com/user-attachments/assets/7a062f2a-a711-4020-9516-4e19d2430ae3" />




## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
