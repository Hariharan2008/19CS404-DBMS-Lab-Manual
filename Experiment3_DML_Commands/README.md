# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
--


<img width="653" height="293" alt="644069046-d84d5b25-9752-4e85-9cb4-3ae5905ce89a" src="https://github.com/user-attachments/assets/ef29564a-d45b-4dd6-a8b6-e977d6c2faf9" />


```sql
-- UPDATE Products
SET quantity = quantity * 1.10;
```

**Output:**



<img width="640" height="447" alt="644069658-b6644165-1827-4235-9e49-faf9bc0bd5fe" src="https://github.com/user-attachments/assets/b97cc908-39bc-4808-8b79-3148abbadb4b" />




**Question 2**
---

<img width="636" height="222" alt="644069758-c5cf84e5-acc3-4f39-86f5-081b213a2737" src="https://github.com/user-attachments/assets/1d50cde2-b2c2-4480-85c3-2604c2f2aea8" />


```sql
--UPDATE Products
SET product_name='Grapefruit'
WHERE product_id=4;
```

**Output:**


<img width="653" height="244" alt="644070030-d942c468-244e-4abd-8b54-fbd1717e50c1" src="https://github.com/user-attachments/assets/6dc2913d-95e6-449c-b659-120b68e49d24" />



**Question 3**
---

<img width="651" height="505" alt="644070235-39b4f853-7049-497e-b1d7-c1b6b1587b98" src="https://github.com/user-attachments/assets/948bc0e5-7814-493f-8a4c-ef5b1bc98a93" />



```sql
---- UPDATE employees
SET salary=salary*2
WHERE department_id=20
    AND job_id LIKE '%MAN';
```

**Output:**



<img width="636" height="277" alt="644070574-25b9cf69-27a4-4f0c-9257-3a6a549ba3b4" src="https://github.com/user-attachments/assets/0ef11d41-d1c2-43e4-8f6e-16b22f8a7706" />



**Question 4**
---

<img width="650" height="298" alt="644070742-c7c9b5f0-5669-41b1-bcbd-458b8d7b9b1a" src="https://github.com/user-attachments/assets/46b9e008-2aa4-4c65-b86f-d1d86788e60f" />



```sql
-- UPDATE suppliers
SET supplier_name='A1 Suppliers'
WHERE supplier_id=8;
```

**Output:**


<img width="645" height="358" alt="644070929-99d5055a-f9eb-48bb-8f4f-90aaaefe662a" src="https://github.com/user-attachments/assets/d5c601d2-49eb-4a10-b968-6cf880dc5721" />



**Question 5**
---

<img width="659" height="366" alt="644071181-c0464711-9b9a-4731-a0ca-ac6ed0f5efd6" src="https://github.com/user-attachments/assets/a3515a91-b323-42da-afab-293f5a9382f1" />



```sql
-- UPDATE suppliers
SET supplier_name=UPPER(supplier_name)
WHERE contact_person LIKE '%Singh%';
```

**Output:**



<img width="647" height="344" alt="644071583-4ca15cb5-895a-4ba1-bb12-165a243a1c1f" src="https://github.com/user-attachments/assets/596190f0-8f60-4adb-84f9-31111311d957" />




**Question 6**
---


<img width="655" height="176" alt="644071880-56d39395-f5ee-4de2-a225-33382f202977" src="https://github.com/user-attachments/assets/69fa1e52-f105-4d2d-82a6-4e72a2e7cf34" />



```sql
-- -- DELETE FROM Doctors
WHERE specialization='Pediatrics'
    AND first_name = 'Michael';
```

**Output:**



<img width="645" height="323" alt="644072075-c2a44ae7-294e-4603-bf67-5b0979e9bcde" src="https://github.com/user-attachments/assets/63cc614e-6219-437f-91ed-d9264c3bcbf6" />



**Question 7**
---


<img width="647" height="364" alt="644072268-df3cc934-374e-433f-8fa6-5241aed32bb7" src="https://github.com/user-attachments/assets/f091882c-bf1a-45c5-b21a-745586ac223f" />




```sql
-- DELETE FROM Customer
WHERE GRADE %2!=0;
```

**Output:**



<img width="646" height="327" alt="644072621-2b2e94e4-da97-4577-82b0-ad9f29f19d56" src="https://github.com/user-attachments/assets/5bb92449-5f28-45bb-a9e1-886665204d6e" />



**Question 8**
---


<img width="651" height="403" alt="644072792-b28a2418-0521-44dc-b6e5-d72779368202" src="https://github.com/user-attachments/assets/8f207298-20a0-45eb-a901-aeea65c44435" />



```sql
-- DELETE FROM Customer 
WHERE (GRADE>2 AND  PAYMENT_AMT<(SELECT AVG(PAYMENT_AMT) FROM Customer))
    OR OUTSTANDING_AMT>8000;
```

**Output:**



<img width="619" height="497" alt="644073003-e922cbf8-6a74-4372-855e-96303c0699fa" src="https://github.com/user-attachments/assets/ea6084cc-494b-4dfb-95a2-45efeb0e9f5e" />



**Question 9**
---


<img width="653" height="458" alt="644073266-a01fb03a-519c-404d-b149-fd159e457dda" src="https://github.com/user-attachments/assets/454c5ead-c353-489c-ba65-dea092250488" />



```sql
-- DELETE FROM Customer
WHERE CUST_NAME LIKE '%Holmes%';
```

**Output:**


<img width="652" height="434" alt="644073813-ad65be81-3ca1-488a-983f-33e667c3d835" src="https://github.com/user-attachments/assets/30e824d7-df8b-42bd-bfba-130fa9a01027" />



**Question 10**
---


<img width="667" height="416" alt="644073887-7df2ef3b-3f49-4fe4-925a-ab50d1813da6" src="https://github.com/user-attachments/assets/9c68fd85-72a5-45d1-bbe6-04a0a267731b" />



```sql
-- DELETE FROM Doctors
WHERE specialization IS NULL;
```

**Output:**



<img width="647" height="468" alt="644074047-be8c25f3-7d31-4aee-9e02-113d2e68ce94" src="https://github.com/user-attachments/assets/4e07c100-a828-44ed-a0dc-ef8ed489d768" />



## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
