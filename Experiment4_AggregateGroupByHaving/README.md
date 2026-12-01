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
-- Paste Question 1 here
<img width="1128" height="585" alt="image" src="https://github.com/user-attachments/assets/ee80cc49-949c-4db5-a53d-725b8add6780" />


```sql
SELECT Specialty,
       COUNT(*) AS TotalDoctors
FROM Doctors
GROUP BY Specialty;

```

**Output:**
<img width="792" height="625" alt="image" src="https://github.com/user-attachments/assets/27ace8a9-b0f0-4eb1-b2b1-eba0404d617b" />


**Question 2**
---
-- Paste Question 2 here
<img width="802" height="581" alt="image" src="https://github.com/user-attachments/assets/5c5c93b0-5127-4129-8eb4-4e51efe924ac" />


```sql
SELECT DoctorID,
       COUNT(*) AS TotalAppointments
FROM Appointments
GROUP BY DoctorID;

```

**Output:**

<img width="868" height="592" alt="image" src="https://github.com/user-attachments/assets/2ccd522c-af34-4e80-b384-e3002a1a6a98" />


**Question 3**
---
-- Paste Question 3 here
<img width="1126" height="585" alt="image" src="https://github.com/user-attachments/assets/11dbcd9b-9f72-45c7-92ac-642f0f18f87d" />


```sql
SELECT Medication,
       COUNT(*) AS TotalPrescriptions
FROM Prescriptions
GROUP BY Medication;

```

**Output:**

<img width="802" height="750" alt="image" src="https://github.com/user-attachments/assets/dc7791b2-4792-4355-929e-50eaae6ed732" />


**Question 4**
---

<img width="1011" height="577" alt="image" src="https://github.com/user-attachments/assets/fa53a58a-70cf-41b3-b544-26faf9a3ada7" />


```sql
SELECT AVG(LENGTH(email)) AS avg_email_length
FROM customer;

```

**Output:**

<img width="552" height="355" alt="image" src="https://github.com/user-attachments/assets/736fafe4-9b57-44fa-b898-4e36399b99e9" />


**Question 5**
---
-- Paste Question 5 here
<img width="1000" height="517" alt="image" src="https://github.com/user-attachments/assets/faf1e038-4629-468d-8c76-b448a616dc2e" />


```sql
SELECT COUNT(*) AS COUNT
FROM employee
WHERE age > 32;

```

**Output:**

<img width="396" height="256" alt="image" src="https://github.com/user-attachments/assets/729523df-3748-4273-ad34-57f7978e1fdc" />


**Question 6**
---
-- Paste Question 6 here
<img width="860" height="481" alt="image" src="https://github.com/user-attachments/assets/cbf1a0f3-22e7-42af-a8ab-3a76089fcca5" />

```sql
SELECT AVG(income) AS Average_Salary
FROM employee;

```

**Output:**
<img width="565" height="325" alt="image" src="https://github.com/user-attachments/assets/e6b54e3a-16d1-490a-82b4-167eadfd9e69" />


**Question 7**
---
-- Paste Question 7 here
<img width="1071" height="547" alt="image" src="https://github.com/user-attachments/assets/b5f5bc40-03ca-4f6c-b80a-d42e447a58ef" />


```sql
SELECT COUNT(DISTINCT age) AS COUNT
FROM employee;

```

**Output:**


<img width="423" height="258" alt="image" src="https://github.com/user-attachments/assets/369a1d36-9b96-4458-b4a3-086981d7ff59" />

**Question 8**
---

<img width="1225" height="297" alt="image" src="https://github.com/user-attachments/assets/567d6164-9ad8-4be9-8482-79792a5cf7fe" />


```sql
SELECT category_id,
       AVG(Price)
FROM products
GROUP BY category_id
HAVING AVG(Price) BETWEEN 10 AND 15;

```

**Output:**


<img width="682" height="333" alt="image" src="https://github.com/user-attachments/assets/bb657b48-2e19-4652-945f-382f0ee7ef01" />


**Question 9**
---

<img width="1241" height="265" alt="image" src="https://github.com/user-attachments/assets/41679b7b-865f-4fe2-bb20-81bad8c39721" />


```sql
SELECT (age / 5) * 5 AS age_group,
       AVG(age)
FROM customer1
GROUP BY age_group
HAVING AVG(age) < 24;

```

**Output:**


<img width="660" height="317" alt="image" src="https://github.com/user-attachments/assets/2aa7d9f9-d590-4f50-88e7-21abee044695" />


**Question 10**
---

<img width="1175" height="516" alt="image" src="https://github.com/user-attachments/assets/de6eada6-ae10-46de-bead-1a309e64262d" />


```sql
SELECT address,
       AVG(salary)
FROM customer1
GROUP BY address
HAVING AVG(salary) > 5000;

```

**Output:**


<img width="612" height="392" alt="image" src="https://github.com/user-attachments/assets/7b9ccdf9-4f91-442e-8849-0828508636b0" />



## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
