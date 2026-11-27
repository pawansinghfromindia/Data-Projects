## Data Engineering Interview Prep

- **SQL**
- **Data Modelling**
- **Python**
- **Spark**
- **PySpark**


### 1. SQL

<details>
  <summary> <b> SQL Interview Questions </b> </summary>

<br/>

Que 1. How to find duplicates in given table? <br/>
Ans: By counting it through primary key column.
~~~~mysql
SELECT emp_id, COUNT(1)
FROM employees
GROUP BY emp_id
HAVING COUNT(1) > 1;

-------------------------
--Duplicates in 2 columns

SELECT emp_id, emp_name, count(1)
FROM employees
GROUP BY emp_id, emp_name
HAVING COUNT(1) > 1;
~~~~

Que 2. How to delete duplicates in given table? <br/>
Ans: By ranking the records using `ROW_NUMBER() OVER(PARTITION BY ORDER BY)`
```mysql
WITH cte AS
(SELECT *, ROW_NUMBER() OVER(PARTITION BY emp_id ORDER BY emp_id) as rank
FROM employees)
DELETE FROM cte WHERE rank > 1;
------------------------------------------------------------------------------
SELECT * FROM emp;
```
```sql
SELECT *, ROW_NUMBER() OVER(PARTITION BY emp_id ORDER BY emp_id) as rank
FROM employees
```

Que 3. Difference between `UNION` and `UNION ALL`. <br/>
Ans: `UNION` will remove all the duplicates, while `UNION ALL` keeps all the records without removing duplicates if any.
```sql
SELECT emp_id FROM employees1;
UNION
SELECT emp_id FROM employees2;
-- All the records from emp1 and emp2 but not duplicates.

SELECT emp_id FROM employees1;
UNION ALL
SELECT emp_id FROM employees2;
-- All the records from emp1 + all the records from emp2
```

Que 4. Difference between `rank`, `dense_rank` and `row_number`. <br/>
Ans: `RANK() vs DENSE_RANK() vs ROW_NUMBER()`

| emp_id | emp_name | dept_id | salary | manager_id | emp_age |
|--------|----------|---------|--------|------------|---------|
|  1     | Ankit    | 100     | 10000  | 4          | 39      |
|  2     | Mohit    | 100     | 15000  | 5          | 48      |
|  3     | Vikas    | 100     | 10000  | 4          | 37      |
|  4     | Rohit    | 100     |  5000  | 2          | 16      |
|  5     | Mudit    | 200     | 12000  | 6          | 55      |
|  6     | Agam     | 200     | 12000  | 2          | 14      |
|  7     | Sanjay   | 200     |  9000  | 2          | 13      |
|  8     | Ashish   | 200     |  5500  | 2          | 12      |
|  9     | Mukesh   | 300     |  6000  | 6          | 51      |
|  10    | Rakesh   | 300     |  7000  | 6          | 50      |

```sql
SELECT * FROM employees ORDER BY salary DESC;
```

```sql
-- RANK() vs DENSE_RANK() vs ROW_NUMBER()
----------------------------------------------
SELECT *,
      RANK() OVER(ORDER BY salary DESC) as rank,
      DENSE_RANK() OVER(ORDER BY salary DESC) as dense_rank,
      DENSE_RANK() OVER(ORDER BY salary DESC) as dense_rank,
      ROW_NUMBER() OVER(ORDER BY salary DESC) as row_number_rank
FROM employees;
-----------------------------------------------
```
| emp_id | emp_name | dept_id | salary | manager_id | emp_age | rank | dense_rank | row_number |
|--------|----------|---------|--------|------------|---------|------|------------|------------|
|  2     | Mohit    | 100     | 15000  | 5          | 48      | 1    | 1          |  1         |
|  5     | Mudit    | 200     | 12000  | 6          | 55      | 2    | 2          |  2         |
|  6     | Agam     | 200     | 12000  | 2          | 14      | 2    | 2          |  3         |
|  3     | Vikas    | 100     | 10000  | 4          | 37      | 4    | 3          |  4         |
|  1     | Ankit    | 100     | 10000  | 4          | 39      | 4    | 3          |  5         |
|  7     | Sanjay   | 200     |  9000  | 2          | 13      | 6    | 4          |  6         |
|  10    | Rakesh   | 300     |  7000  | 6          | 50      | 7    | 5          |  7         |
|  9     | Mukesh   | 300     |  6000  | 6          | 51      | 8    | 6          |  8         |
|  8     | Ashish   | 200     |  5500  | 2          | 12      | 9    | 7          |  9         |
|  4     | Rohit    | 100     |  5000  | 2          | 16      | 10   | 8          |  10        |

Now if we found there is a tie, then consider the age factor.
```sql
SELECT *,
     RANK() OVER(ORDER BY salary DESC, age desc) and rank,
     DENSE_RANK() OVER(ORDER BY salary DESC, age desc) and dense_rank,
     ROW_NUMBER() OVER(ORDER BY salary DESC, age desc) and row_number_rank,
FROM employees
```
| emp_id | emp_name | dept_id | salary | manager_id | emp_age | rank | dense_rank | row_number |
|--------|----------|---------|--------|------------|---------|------|------------|------------|
|  2     | Mohit    | 100     | 15000  | 5          | 48      | 1    | 1          |  1         |
|  5     | Mudit    | 200     | 12000  | 6          | 55      | 2    | 2          |  2         |
|  6     | Agam     | 200     | 12000  | 2          | 14      | 3    | 3          |  3         |
|  1     | Ankit    | 100     | 10000  | 4          | 39      | 4    | 4          |  5         |
|  3     | Vikas    | 100     | 10000  | 4          | 37      | 5    | 5          |  4         |
|  7     | Sanjay   | 200     |  9000  | 2          | 13      | 6    | 6          |  6         |
|  10    | Rakesh   | 300     |  7000  | 6          | 50      | 7    | 7          |  7         |
|  9     | Mukesh   | 300     |  6000  | 6          | 51      | 8    | 8          |  8         |
|  8     | Ashish   | 200     |  5500  | 2          | 12      | 9    | 9          |  9         |
|  4     | Rohit    | 100     |  5000  | 2          | 16      | 10   | 10         |  10        |

Rank the salary, department wise.
```sql
SELECT *,
      RANK() OVER(PARTITION BY dept_id ORDER BY salary DESC, age DESC) as rank,
      DENSE_RANK() OVER(PARTITION BY dept_id ORDER BY salary DESC, age DESC) as dense_rank,
      ROW_NUMBER() OVER(PARTITION BY dept_id ORDER BY salary DESC, age DESC) as row_number,
FROM employees
```
| emp_id | emp_name | dept_id | salary | manager_id | emp_age | rank | dense_rank | row_number |
|--------|----------|---------|--------|------------|---------|------|------------|------------|
|  2     | Mohit    | 100     | 15000  | 5          | 48      | 1    | 1          |  1         |
|  1     | Ankit    | 100     | 10000  | 4          | 39      | 2    | 2          |  2         |
|  3     | Vikas    | 100     | 10000  | 4          | 37      | 3    | 3          |  3         |
|  4     | Rohit    | 100     |  5000  | 2          | 16      | 4    | 4          |  4         |
|  5     | Mudit    | 200     | 12000  | 6          | 55      | 1    | 1          |  1         |
|  6     | Agam     | 200     | 12000  | 2          | 14      | 2    | 2          |  2         |
|  7     | Sanjay   | 200     |  9000  | 2          | 13      | 3    | 3          |  3         |
|  8     | Ashish   | 200     |  5500  | 2          | 12      | 4    | 4          |  4         |
|  10    | Rakesh   | 300     |  7000  | 6          | 50      | 1    | 1          |  1         |
|  9     | Mukesh   | 300     |  6000  | 6          | 51      | 2    | 2          |  2         |

Rank the salary, within each department each mamager wise.
```sql
SELECT *,
      RANK() OVER(PARTITION BY dept_id, manager_id ORDER BY salary DESC, age DESC) as rank,
      DENSE_RANK() OVER(PARTITION BY dept_id, manager_id ORDER BY salary DESC, age DESC) as rank,
      ROW_NUMBER() OVER(PARTITION BY dept_id, manager_id ORDER BY salary DESC, age DESC) as rank,
FROM employees
```
| emp_id | emp_name | dept_id | salary | manager_id | emp_age | rank | dense_rank | row_number |
|--------|----------|---------|--------|------------|---------|------|------------|------------|
|  2     | Mohit    | 100     | 15000  | 5          | 48      | 1    | 1          |  1         |
|  1     | Ankit    | 100     | 10000  | 4          | 39      | 1    | 1          |  1         |
|  3     | Vikas    | 100     | 10000  | 4          | 37      | 2    | 2          |  2         |
|  4     | Rohit    | 100     |  5000  | 2          | 16      | 1    | 1          |  1         |
|  5     | Mudit    | 200     | 12000  | 6          | 55      | 1    | 1          |  1         |
|  6     | Agam     | 200     | 12000  | 2          | 14      | 1    | 1          |  1         |
|  7     | Sanjay   | 200     |  9000  | 2          | 13      | 2    | 2          |  2         |
|  8     | Ashish   | 200     |  5500  | 2          | 12      | 3    | 3          |  3         |
|  10    | Rakesh   | 300     |  7000  | 6          | 50      | 1    | 1          |  1         |
|  9     | Mukesh   | 300     |  6000  | 6          | 51      | 2    | 2          |  2         |

Find out Top1 employee in each department which have highest salary
```sql

SELECT *
FROM (
     SELECT *,
          ROW_NUMBER() OVER(PARTITION BY dept_id ORDER BY salary DESC) as rank
          FROM employees
     )
WHERE rank = 1
------------------------------------------------------------------------------
WITH cte as (
  SELECT *,
      ROW_NUMBER() OVER(PARTITION BY dept_id ORDER BY salary DESC) as rank
  FROM employees
)
SELECT *
FROM cte
WHERE rank = 1
```
| emp_id | emp_name | dept_id | salary | manager_id | emp_age | rank | dense_rank | row_number |
|--------|----------|---------|--------|------------|---------|------|------------|------------|
|  2     | Mohit    | 100     | 15000  | 5          | 48      | 1    | 1          |  1         |
|  5     | Mudit    | 200     | 12000  | 6          | 55      | 1    | 1          |  1         |
|  10    | Rakesh   | 300     |  7000  | 6          | 50      | 1    | 1          |  1         |

We can't decide which one to use, ask the business what's the requirement like in case of type what they want and
based on thier requirement, use `RANK()`, `DENSE_RANK()` or `ROW_NUMBER()`.

Que 5. Employees who're not present in Department Table. <br/>
Ans: This can be done using two ways: **Subquery** and **Left Join**

1. Subqueries, which is not having that good performance wise. 
```sql
SELECT * FROM employees WHERE dept_id NOT IN (SELECT dept_id FROM departments)
```

2. Left-Join
```sql
SELECT emp.*, dept.dept_id, dept.dept_name
FROM employees emp
LEFT JOIN departments dept
ON emp.emp_id=dept.emp_id AND dept.dept_id=emp.dept_id
WHERE dept.dept_id IS NULL
-- This will give us all the employees whose department is NULL
```


Que 6. Second Highest salary in each Department. <br/>
Ans: Rank the record on basis of each department, by ranking the salary using `dense_rank()` and pick where salary rank is 2.

Employees Table
| emp_id | emp_name | dept_id | salary | manager_id |
|--------|----------|---------|--------|------------|
|  1     | Ankit    | 100     | 10000  | 4          |
|  2     | Mohit    | 100     | 15000  | 4          |
|  3     | Vikas    | 100     | 10000  | 4          |
|  4     | Rohit    | 100     | 5000   | 4          |
|  5     | Mudit    | 200     | 12000  | 4          |
|  6     | Agam     | 200     | 12000  | 4          |
|  7     | Sanjay   | 200     | 9000   | 4          |
|  8     | Ashish   | 200     | 5000   | 4          |
|  9     | Saurabh  | 900     | 12000  | 2          |
```sql
SELECT * 
FROM (SELECT emp.*, DENSE_RANK() OVER(PARTITION BY dept_id ORDER BY salary desc) as rank from employees emp)
WHERE rank = 2
```
| emp_id | emp_name | dept_id | salary | manager_id | rank |
|--------|----------|---------|--------|------------|------|
|  2     | Mohit    | 100     | 10000  | 4          | 1    |
|  3     | Vikas    | 100     | 10000  | 4          | 2    |
|  1     | Ankit    | 100     | 10000  | 4          | 2    |
|  4     | Rohit    | 100     | 10000  | 4          | 3    |
|  5     | Mudit    | 200     | 10000  | 4          | 1    |
|  6     | Agam     | 200     | 10000  | 4          | 1    |
|  7     | Sanjay   | 200     | 10000  | 4          | 2    |
|  8     | Ashish   | 200     | 5000   | 4          | 3    |
|  9     | Saurabh  | 900     | 12000  | 2          | 1    |

| emp_id | emp_name | dept_id | salary | manager_id | rank |
|--------|----------|---------|--------|------------|------|
|  3     | Vikas    | 100     | 10000  | 4          | 2    |
|  1     | Ankit    | 100     | 10000  | 4          | 2    |
|  7     | Sanjay   | 200     | 10000  | 4          | 2    |

Que 7. Find all the transaction by a person named "Shilpa" from transaction table orders? <br/>
Ans:
```sql
SELECT *
FROM orders
WHERE UPPER(cust_name) = 'SHILPA'
```

Que 8. Self-JOIN, Find all the emp whose salary is greater than their manager's salary. <br/>
Ans: In the condition like, one column is refering the another column of the same table in that case we use SELF-JOIN.

In SELF JOIN, we create two instances of the same table.

Employees Table
| emp_id | emp_name | salary | manager_id |
|--------|----------|--------|------------|
| 1      | Ankit    | 10000  | 4          |
| 2      | Mohit    | 15000  | 5          |
| 3      | Vikas    | 10000  | 4          |
| 4      | Rohit    |  5000  | 2          |
| 5      | Mudit    | 12000  | 6          |
| 6      | Agam     | 12000  | 2          |
| 7      | Sanjay   |  9000  | 2          |
| 8      | Ashish   |  5000  | 2          |

Managers Table
| emp_id | emp_name | salary | manager_id |
|--------|----------|--------|------------|
| 1      | Ankit    | 10000  | 4          |
| 2      | Mohit    | 15000  | 5          |
| 3      | Vikas    | 10000  | 4          |
| 4      | Rohit    |  5000  | 2          |
| 5      | Mudit    | 12000  | 6          |
| 6      | Agam     | 12000  | 2          |
| 7      | Sanjay   |  9000  | 2          |
| 8      | Ashish   |  5000  | 2          |

Here Manager is also an employee, so manager_id is also an emp_id.
```sql
SELECT
      emp.emp_id,
      emp.emp_name as manager_name,
      emp.salary,
      mgr.salary as manager_salary
FROM employees emp
INNER JOIN employees mgr
ON emp.manager_id = mgr.emp_id
```
| emp_id | emp_name | manager_name | salary | manager_salary |
|--------|----------|--------------|--------|----------------|
| 1      | Ankit    | Rohit        | 10000  |   5000         |
| 2      | Mohit    | Mudit        | 15000  |  12000         |
| 3      | Vikas    | Rohit        | 10000  |   5000         |
| 4      | Rohit    | Mohit        |  5000  |  10000         |
| 5      | Mudit    | Agam         | 12000  |  12000         |
| 6      | Agam     | Mohit        | 12000  |  15000         |
| 7      | Sanjay   | Mohit        |  9000  |  15000         |
| 8      | Ashish   | Mohit        |  5000  |  15000         |

```sql
SELECT
      emp.emp_id,
      emp.emp_name as manager_name,
      emp.salary,
      mgr.salary as manager_salary
FROM employees emp
INNER JOIN employees mgr
ON emp.manager_id = mgr.emp_id
WHERE emp.salary > mgr.salary
```
| emp_id | emp_name | manager_name | salary | manager_salary |
|--------|----------|--------------|--------|----------------|
| 1      | Ankit    | Rohit        | 10000  |   5000         |
| 2      | Mohit    | Mudit        | 15000  |  12000         |
| 3      | Vikas    | Rohit        | 10000  |   5000         |


Que 9. Joins: LEFT JOIN vs INNER JOIN  <br/>
Ans:
```sql

```

Que 10. Update query to swap gender. <br/>
Ans:

Orders Table
| cust_name | order_date | order_amt | cust_gender |
|-----------|------------|-----------|-------------|
| Shilpa    | 2026-01-01 | 10000     | Male        |
| Rahul     | 2026-01-02 | 12000     | Female      |
| SHILPA    | 2026-01-02 | 12000     | Male        |
| Rohit     | 2026-01-03 | 15000     | Female      |
| shilpa    | 2026-01-03 | 14000     | Male        |

```sql
UPDATE orders SET cust_gender='Male' WHERE cust_gender='Female'
UPDATE orders SET cust_gender='Female' WHERE cust_gender='Male'
-- All of the cust_gender will either become Male or Female

-----------------------------------------------------------------
UPDATE orders SET cust_gender = CASE WHEN cust_gender='Male' THEN 'Female'
                                     WHEN cust_gender='Female' THEN 'Male'
                                 END
```

#### Interview Questions

Number of records with different kinds of JOINS when there're duplicates key-values.

Que 11. What happens when we have a scenario where we have duplicates keys.  <br/>
Ans:

Table1
| ID |
|----|
| 1  |
| 1  |

Table2
| ID |
|----|
| 1  |
| 1  |
| 1  |

Result of Table1 `INNER JOIN` Table2 will 2x3=6 records

```sql
SELECT *
FROM table1 t1
INNER JOIN table2 t2
ON t1.id = t2.id
---------------------------
SELECT *
FROM table1 t1
LEFT JOIN table2 t2
ON t1.id = t2.id
--------------------------
SELECT *
FROM table1 t1
RIGHT JOIN table2 t2
ON t1.id = t2.id
-------------------------
SELECT *
FROM table1 t1
FULL OUTER JOIN table2 t2
ON t1.id = t2.id
```
Since, All recordss are matching, so all types of joins give the same result. This is a thumb rule.
| id | id |
|----|----|
| 1  | 1  |
| 1  | 1  |
| 1  | 1  |
| 1  | 1  |
| 1  | 1  |
| 1  | 1  |

| JOINs              | Definition                                                        |
|--------------------|-------------------------------------------------------------------|
| `INNER JOIN`       | All the matching (common) records from both tables is resultant   |
| `LEFT JOIN`        | All the matching (common) records + Non-matching from LEFT table  |
| `RIGHT JOIN`       | All the matching (common) records + Non-matching from IGHT table |
| `FULL OUTER JOIN`  | All the matching (common) records + Non-matching from LEFT table + Non-matching from RIGHT table |


Table1
| ID |
|----|
| 1  |
| 1  |
| 2  |

Table2
| ID |
|----|
| 1  |
| 1  |
| 1  |
| 3  |

```sql
SELECT *
FROM table1 t1
INNER JOIN table2 t2
ON t1.id = t2.id
```
Since, we have different records, so only common will comes as in results which is 2x3=6
| id | id |
|----|----|
| 1  | 1  |
| 1  | 1  |
| 1  | 1  |
| 1  | 1  |
| 1  | 1  |
| 1  | 1  |

```sql
SELECT *
FROM table1 t1
LEFT JOIN table2 t2
ON t1.id = t2.id
```
In case of `LEFT JOIN`, all the matching records (2x3=6) + non-matching from `LEFT JOIN` (1) = 7
| id | id   |
|----|------|
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 2  | NULL |

```sql
SELECT *
FROM table1 t1
RIGHT JOIN table2 t2
ON t1.id = t2.id
```
In case of `RIGHT JOIN`, all the matching records (2x3=6) + non-matching from `RIGHT JOIN` (1) = 7
| id | id   |
|----|------|
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| NULL | 3  |

```sql
SELECT *
FROM table1 t1
RIGHT JOIN table2 t2
ON t1.id = t2.id
```
In case of `FULL OUTER JOIN`, all the matching records (2x3=6) + non-matching from RIGHT JOIN (1) + non-matching from RIGHT JOIN 
(1) = 8
| id | id   |
|----|------|
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 2  | NULL |
| NULL | 3  |


Que 12.  <br/>
Ans:

Table1
| ID |
|----|
| 1  |
| 1  |
| 2  |
| 2  |

Table2
| ID |
|----|
| 1  |
| 1  |
| 1  |
| 3  |
| 2  |

```sql
SELECT *
FROM table1 t1
INNER JOIN table2 t2
ON t1.id = t2.id
```
In case of `INNER JOIN`, all the matching records (2x3=6 + 2x1=2) = 8
| id | id   |
|----|------|
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 2  | 2    |
| 2  | 2    |

```sql
SELECT *
FROM table1 t1
LEFT JOIN table2 t2
ON t1.id = t2.id
```
In case of `LEFT JOIN`, all the matching records (2x3=6 + 2x1=2) + non-matching from `LEFT JOIN`(0) = 8
| id | id   |
|----|------|
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 2  | 2    |
| 2  | 2    |

```sql
SELECT *
FROM table1 t1
RIGHT JOIN table2 t2
ON t1.id = t2.id
```
In case of `RIGHT JOIN`, all the matching records (2x3=6 + 2x1=2) + non-matching from `RIGHT JOIN` (1) = 9
| id     | id   |
|--------|------|
| 1      | 1    |
| 1      | 1    |
| 1      | 1    |
| 1      | 1    |
| 1      | 1    |
| 1      | 1    |
| 2      | 2    |
| 2      | 2    |
| `NULL` | 3    |

```sql
SELECT *
FROM table1 t1
FULL OUTER JOIN table2 t2
ON t1.id = t2.id

SELECT 2*3 + 2*2 + 1 + 1 --12
```

Table1
| ID |
|----|
| 1  |
| 1  |
| 2  |
| 2  |
| 4  |

Table2
| ID |
|----|
| 1  |
| 1  |
| 1  |
| 3  |
| 2  |
| 2  |

In case of `FULL OUTER JOIN`, all the matching records (2x3=6 + 2x2=4) + non-matching from `LEFT JOIN` (1) + `RIGHT JOIN` (1) = 12

| id     | id     |
|--------|--------|
| 1      | 1      |
| 1      | 1      |
| 1      | 1      |
| 1      | 1      |
| 1      | 1      |
| 1      | 1      |
| 2      | 2      |
| 2      | 2      |
| 2      | 2      |
| 2      | 2      |
| 4      | `NULL` |
| `NULL` | 3      |

Que 13. `NULL` can't be compared to another `NULL`, why? <br/>
Ans: `NULL`= `NULL` is not true, `NULL` means unknown value, when we do JOIN

Table1
| ID     |
|--------|
| 1      |
| 1      |
| 2      |
| 2      |
| 4      |
| `NULL` |

Table2
| ID     |
|--------|
| 1      |
| 1      |
| 1      |
| 3      |
| 2      |
| 2      |
| `NULL` |
```sql
SELECT *
FROM table1 t1
INNER JOIN table2 t2
ON t1.id = t2.id

SELECT 2*3 + 2*2 -- 10, NULL will not join with NULL
```
| id | id   |
|----|------|
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 1  | 1    |
| 2  | 2    |
| 2  | 2    |
| 2  | 2    |
| 2  | 2    |

```sql
SELECT *
FROM table1 t1
LEFT JOIN table2 t2
ON t1.id = t2.id

SELECT 2*3 + 2*2 + 2 -- 12
```
| id     | id     |
|--------|--------|
| 1      | 1      |
| 1      | 1      |
| 1      | 1      |
| 1      | 1      |
| 1      | 1      |
| 1      | 1      |
| 2      | 2      |
| 2      | 2      |
| 2      | 2      |
| 2      | 2      |
| 4      | `NULL` |
| `NULL` | `NULL` |

```sql
SELECT *
FROM table1 t1
FULL OUTER JOIN table2 t2
ON t1.id = t2.id

SELECT 2*3 + 2*2 + 2 + 2 -- 14
```
| id     | id     |
|--------|--------|
| 1      | 1      |
| 1      | 1      |
| 1      | 1      |
| 1      | 1      |
| 1      | 1      |
| 1      | 1      |
| 2      | 2      |
| 2      | 2      |
| 2      | 2      |
| 2      | 2      |
| 4      | `NULL` |
| `NULL` | `NULL` |
| `NULL` | 3      |
| `NULL` | `NULL` |

Que 14.  How to convert Rows into Columns and vice-versa? <br/>
Ans: This is basically what we call it **pivoting or unpivoting**. 

In SQL-Server, there are pivoting and unpivoting functions but we'll be not using using it, bcuz they're not standard
functions which don't present in every database, also have to remember the syntax.

So, Let's learn how we can do that without using the built-in functions

Input Dataset
| emp_id | sal_comp_type | value |
|--------|---------------|------:|
| 1      | salary        | 10000 |
| 1      | bonus         |  5000 |
| 1      | hike_percent  |    10 |
| 2      | salary        | 15000 |
| 2      | bonus         |  7000 |
| 2      | hike_percent  |     8 |
| 3      | salary        | 12000 |
| 3      | bonus         |  6000 |
| 3      | hike_percent  |     7 |

```sql
SELECT
    emp_id,
    CASE WHEN sal_comp_type = 'salary' then value end as salary,
    CASE WHEN sal_comp_type = 'bonus' then value end as bonus,
    CASE WHEN sal_comp_type = 'hike_percent' then value end as hike_percent
FROM employees_compensation
----------------------------------------------------------
Imp Note: CASE statement with SUM() is used for pivoting the data

SELECT
    emp_id,
    SUM(CASE WHEN sal_comp_type = 'salary' then value end) as salary,
    SUM(CASE WHEN sal_comp_type = 'bonus' then value end) as bonus,
    SUM(CASE WHEN sal_comp_type = 'hike_percent' then value end) as hike_percent
FROM employees_compensation
GROUP BY emp_id
```

| emp_id | salary | bonus | hike_percent |
|--------|--------|-------|--------------|
| 1      | 10000  | NULL  | NULL         |
| 1      | NULL   | 5000  | NULL         |
| 1      | NULL   | NULL  | 10           |
| 2      | 15000  | NULL  |  NULL        |
| 2      | NULL   | 7000  |  NULL        |
| 2      | NULL   | NULL  |  8           |
| 3      | 12000  | NULL  |  NULL        |
| 3      | NULL   | 6000  |  NULL        |
| 3      | NULL   | NULL  |  7           |


Output Dataset
| emp_id | salary | bonus | hike_percent |
|--------|--------|-------|--------------|
| 1      | 10000  | 5000  | 10           |
| 2      | 15000  | 7000  |  8           |
| 3      | 12000  | 6000  |  7           |



Que 15. Reverse the above like unpivoting the table <br/>
Ans: Unpivoting is done simply using `UNION`

Input Dataset
| emp_id | salary | bonus | hike_percent |
|--------|--------|-------|--------------|
| 1      | 10000  | 5000  | 10           |
| 2      | 15000  | 7000  |  8           |
| 3      | 12000  | 6000  |  7           |

```sql
---Creation a new table employees_compensation_new from employees_compensation
SELECT
    emp_id,
    SUM(CASE WHEN sal_comp_type = 'salary' then value end) as salary,
    SUM(CASE WHEN sal_comp_type = 'bonus' then value end) as bonus,
    SUM(CASE WHEN sal_comp_type = 'hike_percent' then value end) as hike_percent
INTO employees_compensation_new
FROM employees_compensation
GROUP BY emp_id
--------------------------------
--- Unpivoting

SELECT * FROM
(
SELECT emp_id, 'salary' as sal_comp_type, salary as value FROM employees_compensation_new
UNION
SELECT emp_id, 'bonus' as sal_comp_type, bonus as value FROM employees_compensation_new
UNION
SELECT emp_id, 'hike_percent' as sal_comp_type, hike_percent as value FROM employees_compensation_new
)
ORDER BY emp_id
```

Output Dataset
| emp_id | sal_comp_type | value |
|--------|---------------|------:|
| 1      | salary        | 10000 |
| 1      | bonus         |  5000 |
| 1      | hike_percent  |    10 |
| 2      | salary        | 15000 |
| 2      | bonus         |  7000 |
| 2      | hike_percent  |     8 |
| 3      | salary        | 12000 |
| 3      | bonus         |  6000 |
| 3      | hike_percent  |     7 |


Que 16. Difference between `WHERE` and `HAVING` Clauses. <br/>
Ans: In SQL, fundamentally there're two ways of filtering data, either using `WHERE` clause or `HAVING` clause.

Important thing is don't get confusing when to use which one.

- `WHERE` clause applies the filter on row by row, each will go each row and apply the filter. It only check one row at
at a time.

- `HAVING` clause is use when we have multiple row to find any aggregation value. So, whenever we have to apply filter
  on aggregated value, we use `HAVING` clause.
  
```sql
--- Employees whose salary is more than 10K
SELECT *
FROM employees;
WHERE salary > 10000;
/*
When we use WHERE clause, It will go to each row individually
and check if the given condition is qualifying.
*/
------------------------------------------------------------------
-- Find those department whose average salary is greater than 10K
SELECT
    dept_id,
    AVG(salary) as avg_salary
FROM employees
GROUP BY dept_id
HAVING AVG(salary) > 10000;
-------------------------------------------------------------------
--There're instances where we apply both WHERE and HAVING clauses
-- WHERE clause applies first then HAVING clause
/*
First find out all the employees whose salary is greater than 10K
Then see in each department average salary more than 10K.
*/
SELECT
    dept_id,
    AVG(salary) as avg_salary
FROM employees
WHERE salary > 10000
GROUP BY dept_id
HAVING AVG(salary) > 10000;
```

**Top 5 advanced SQL Interview questions**

Que 16. Top 3 products by sales, top 3 employees by salaries, within each categoty or department. <br/>
Ans: 

Top 3 products by sales.
```sql
SELECT *
FROM products
ORDER BY sales DESC
LIMIT 3
------------------------
SELECT TOP 3 *
FROM products
ORDER BY sales DESC
--------------------------
Note: TOP/LIMIT runs after ORDER BY in execution order precedence.
--------------------------------------------------------------------
-- This doesn't work always when we have different granularity of data.
-- Like multiple orders of same product_ids

SELECT TOP 5 order_id, product_id, category, sales FROM orders ORDER BY sales DESC;
-- Here, we have to aggregate the data

WITH cte AS
(
  SELECT
        product_id,
        SUM(sales) as total_sales
  FROM orders
  GROUP BY product_id
)
SELECT TOP 5 * FROM cte ORDER BY total_sales DESC;
----------------------------------------------------------
WITH cte AS
(
  SELECT
        category,
        product_id,
        SUM(sales) as total_sales
  FROM orders
  GROUP BY category, product_id
)
SELECT *,
      ROW_NUMBER() OVER(PARTITION BY category ORDER BY total sales DESC) as rank
FROM cte
WHERE rank < 4;
```

Top 3 products by sales within each category.
```sql
SELECT * FROM
(
SELECT *,
      ROW_NUMBER() OVER(PARTITION BY cat_id ORDER BY sales DESC) AS rank
FROM products
)
WHERE rank < 4;
```

Top 3 employees by salaries.
```sql
SELECT * FROM employees ORDER BY salary DESC LIMIT 3
SELECT TOP 3 * FROM employees ORDER BY salary DESC 
```

Top 3 employees by salaries within each department.
```sql
SELECT * FROM
(
SELECT *,
      ROW_NUMBER() OVER(PARTITION BY dept_id ORDER BY salary DESC) AS rank
FROM employees
)
WHERE rank < 4;
```

Que 17. YoY (year over year) growth with current month sales more than previous months sales <br/>
Ans: `LEAD` and `LAG` Functions

`
2020 -> 100  -> 0
2021 -> 200  -> 100% growth
2022 -> 300  -> 50% growth
2023 -> 400  -> 33.33% growth
`

```sql
WITH cte AS
(
SELECT
    YEAR(order_date) as year_order,
    SUM(sales) as sales
FROM orders
GROUP BY YEAR(order_date)
--ORDER BY YEAR(order_date)
)

, cte2 as
(
SELECT *,
      LAG(sales, 1, sales) OVER(ORDER BY year_order) as prev_year_sales
FROM cte
)

SELECT
     year_order,
     sales - prev_year_sales / prev_year_sales*100 as yoy
FROM cte2
```
| year_order |  sales      | prev_year_sales    |
|------------|-------------|--------------------|
| 2018       | 484247.49   | ~~NULL~~ 484247.49 |
| 2019       | 470532.50   | 484247.49          |
| 2020       | 609205.59   | 470532.50          |
| 2021       | 733215.25   | 609205.59          |

| year_order |  sales      | prev_year_sales | yoy   |
|------------|-------------|-----------------|-------|
| 2018       | 484247.49   | 484247.49       | 0     |
| 2019       | 470532.50   | 484247.49       | -2.833|
| 2020       | 609205.59   | 470532.50       | 29.471|
| 2021       | 733215.25   | 609205.59       | 20.355|

```sql
WITH cte AS
(
SELECT
    category,
    YEAR(order_date) as year_order,
    SUM(sales) as sales
FROM orders
GROUP BY category, YEAR(order_date)
--ORDER BY category, YEAR(order_date)
)
, cte2 as
(
SELECT *,
      LAG(sales, 1, sales) OVER(PARTITION BY category ORDER BY year_order) as prev_year_sales
FROM cte
)

SELECT
      *,
     (sales - prev_year_sales)*100 / prev_year_sales as yoy
FROM cte2
```

Que 18. Running/Cummulative sales year wise or Rolling n months sales <br/>
Ans:

Cummulative sum year wise
`
2020 -> 100  ->   0 + 100 = 100
2021 -> 200  -> 100 + 200 = 300 
2022 -> 300  -> 300 + 300 = 600
2023 -> 400  -> 600 + 400 = 1000
`

```sql
WITH cte AS
(
SELECT
      YEAR(order_date) as year_order,
      SUM(sales) as sales 
FROM orders
GROUP BY YEAR(order_date)
--ORDER BY YEAR(order_date)
)
SELECT *,
       SUM(sales) OVER(ORDER BY year_order) as cumm_sales
FROM cte
```
| year_order | sales     | cumm_sales  |
|------------|-----------|-------------|
| 2018       | 484247.49 |  484247.498 |
| 2019       | 470532.50 |  954780.007 |
| 2020       | 609205.50 | 1563985.605 |
| 2021       | 733215.25 | 2297200.860 |

```sql
WITH cte AS
(
SELECT
      category,
      YEAR(order_date) as year_order,
      SUM(sales) as sales 
FROM orders
GROUP BY category, YEAR(order_date)
--ORDER BY category, YEAR(order_date)
)
SELECT *,
       SUM(sales) OVER(PARTITION BY category ORDER BY year_order) as cumm_sales
FROM cte
```
| category        | year_order | sales     | cumm_sales  |
|-----------------|------------|-----------|-------------|
| Furniture       | 2018       | 484247.49 |  484247.498 |
| Furniture       | 2019       | 470532.50 |  954780.007 |
| Furniture       | 2020       | 609205.50 | 1563985.605 |
| Furniture       | 2021       | 733215.25 | 2297200.860 |
| Office Supplies | 2018       | 484247.49 |  484247.498 |
| Office Supplies | 2019       | 470532.50 |  954780.007 |
| Office Supplies | 2020       | 609205.50 | 1563985.605 |
| Office Supplies | 2021       | 733215.25 | 2297200.860 |


```
--Rolling 3 months sales = prev 2 months + current months
Jan 100 ->   0 +   0 + 100 = 100
Feb 200 ->   0 + 100 + 200 = 300
Mar 300 -> 100 + 200 + 300 = 600
Apr 400 -> 200 + 300 + 400 = 900
May 500 -> 300 + 400 + 500 = 1200
```
```sql
WITH cte AS
(
SELECT
      YEAR(order_date) as year_order,
      MONTH(order_date) as month_order,
      SUM(sales) as sales 
FROM orders
GROUP BY MONTH(order_date), YEAR(order_date)
--ORDER BY MONTH(order_date), YEAR(order_date)
)
SELECT *,
       SUM(sales) OVER(ORDER BY year_order, month_order ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) as rolling_sales
FROM cte
```

Que 19. Pivoting: convert rows into columns- year wise eacg category sales <br/>
Ans:

```sql
SELECT
      YEAR(order_date) as year_order,
      category,
      SUM(sales) as sales 
FROM orders
GROUP BY YEAR(order_date), category
ORDER BY YEAR(order_date), category
```
| year_order | category      | sales     |
|------------|---------------|-----------|
| 2018       | Furniture     | 157192.85 |
| 2018       | Office Supply | 175278.23 |
| 2018       | Technology    | 170518.23 |
| 2019       | Furniture     | 157192.85 |
| 2019       | Office Supply | 175278.23 |
| 2019       | Technology    | 170518.23 |
| 2020       | Furniture     | 157192.85 |
| 2020       | Office Supply | 175278.23 |
| 2020       | Technology    | 170518.23 |

```sql
SELECT
      YEAR(order_date) as year_order,
      SUM(CASE WHEN category='Furniture' THEN sales ELSE 0 END) as Furniture,
      SUM(CASE WHEN category='Office Supply' THEN sales ELSE 0 END) as Office_Supply,
      SUM(CASE WHEN category='Technology' THEN sales ELSE 0 END) as Technology
FROM orders
GROUP BY YEAR(order_date) as year_order
ORDER BY YEAR(order_date) as year_order
```
| Year | Furniture | Office_Supply | Technology |
|------|-----------|---------------|------------|
| 2018 | 215387.29 | 246097.17     | 271730.81  |
| 2019 | 170518.23 | 137233.46     | 162780.80  |
| 2020 | 196901.43 | 246097.17     | 226364.18  |
| 2021 | 157192.85 | 246097.17     | 175278.23  |


Que 20. Result of `INNER JOIN` or `LEFT JOIN` <br/>
Ans:

Table1
| id   |
|------|
| 1    |
| 1    |
| 2    |
| NULL |
| 3    |
| 3    |

Table2
| id   |
|------|
| 2    |
| NULL |
| 1    |
| 4    |
| 3    |


```sql
SELECT *
FROM table1 t1
INNER JOIN table2 t2
ON t1.id = t2.id

----------------------
SELECT *
FROM table1 t1
LEFT JOIN table2 t2
ON t1.id = t2.id
```
Inner Join: Common matching records from both tables
| id1   | id2   |
|-------|-------|
| 1     |  1    |
| 1     |  1    |
| 2     |  2    |
| 3     |  3    |
| 3     |  3    |

Left Join: common matching + non-matching from left
| id1   | id2   |
|-------|-------|
| 1     |  1    |
| 1     |  1    |
| 2     |  2    |
| 3     |  3    |
| 3     |  3    |
| NULL  | NULL  |

Que 21.  <br/>
Ans:

```sql

```

Que 22.  <br/>
Ans:

```sql

```

Que 23.  <br/>
Ans:

```sql

```
  
Que 24.  <br/>
Ans:

```sql

```

Que 25.  <br/>
Ans:

```sql

```

</details>
<!----------------------------->

---
<!-----------SQL------------------>

### 2. Data Modelling and Data Warehousing


| Data Modelling |
|----------------|

<details>
  <summary> 1. <b> Introduction to Data Modelling </b> </summary>

### What is Data Modelling?

> Data Modelling is ***the process of designing and organizing data into a structured format that defines how data is 
stored, related, and accessed within a database or data warehouse***.

It helps ensure **data consistency, integrity, scalability, and efficient querying**.

### Why do we need Data Modelling?
Consider an e-commerce application. <br/>
We have: `Customers, Orders, Products, Payments`

A customer can place multiple orders, and each order can contain multiple products.

Without proper data modelling, we might store all information in one large table, resulting in:
- Data duplication
- Update anomalies
- Data inconsistency
- Difficult maintenance
- Poor query performance

A good data model organizes these entities and defines their relationships.

### Three levels of Data Modelling

**1. Conceptual Data Model** | High level
> Describes business entities and their relationships.

Example: Customer places Order.

<img width="490" height="150" alt="image" src="https://github.com/user-attachments/assets/49fd7f95-de84-4856-af73-85a733fad681" />

**2. Logical Data Model** | Detailed structure
> Defines attributes, primary keys, foreign keys, and relationships without depending on a specific database
technology.

Example:
- Customer (`Customer_ID, Name, Email`)
- Orders (`Order_ID, Customer_ID, Order_Date`)

**3. Physical Data Model** | Implementation
> Defines how data is actually implemented in a particular database.

Example:
- `customer_id INT PRIMARY KEY`
- `name VARCHAR(100)`
- `email VARCHAR(255)`
- Indexes, partitions, storage types, etc.

| Conceptual	           | Logical	                    | Physical                 |
|------------------------|------------------------------|--------------------------|
| Business view	         | Data structure	              | Database implementation  |
| Entities	             | Attributes and relationships	| Tables, columns, indexes |
| Technology independent | Technology independent	      | Technology dependent     |

Conceptual answers `what data is required`, logical answers `how data is organized`, and physical answers 
`how it is implemented`.

### Design a data model for an e-commerce application.

A basic relational model could look like this:
<img width="947" height="627" alt="image" src="https://github.com/user-attachments/assets/1bad78bd-462a-4bb3-9810-7096aee447ab" />

| Table	      | Primary key	  | Important columns              |
|-------------|---------------|--------------------------------|
| Customer	  | customer_id	  | name, email                    |
| Orders	    | order_id	    | customer_id, order_date        |
| Products	  | product_id	  | product_name, price            |
| Order_Items	| order_item_id	| order_id, product_id, quantity |
| Payments	  | payment_id	  | order_id, amount, status       |

**Relationships**:
- One customer can have multiple orders (`1:M`).
- One order can have multiple order items (`1:M`).
- One product can appear in multiple order items (`1:M`).

<details>
  <summary> Data Modelling Quiz </summary>

Q1. Which data model defines entities and their relationships at a high business level?
- [ ] A. Physical
- [x] B. Conceptual
- [ ] C. Logical
- [ ] D. Relational
> Conceptual modelling captures business entities and their relationships without implementation details.

Q2. Which data model defines primary keys, foreign keys and attributes but is independent of a specific database?
- [ ] A. Conceptual
- [ ] B. Physical
- [x] C. Logical
- [ ] D. Hierarchical
> Logical modelling describes detailed structure, attributes, keys and relationships without database-specific 
implementation.

Q3. Which data model includes indexes, data types and partitioning?
- [ ] A. Conceptual
- [ ] B. Logical
- [x] C. Physical
- [ ] D. Business
> Physical modelling describes the actual database implementation, including storage and performance structures.

Q4. An order can contain multiple products, and a product can appear in multiple orders. What is this relationship?
- [ ] A. One-to-one
- [ ] B. One-to-many
- [x] C. Many-to-many
- [ ] D. Zero-to-one
> An order and product have a many-to-many relationship, typically resolved through an Order_Items junction table.

</details>

---

</details>


<details>
  <summary> 2. <b> OLTP vs OLAP </b> </summary>

<br/>

The difference between OLTP and OLAP 

<img width="695" height="242" alt="image" src="https://github.com/user-attachments/assets/91d2bce5-1601-4c56-8c33-239609c0dd79" />


- The technology used in OLTP is different from technology which is used in OLAP.
- The way data is stored in OLTP is different from the way data is stored in OLAP.
- Ultimate goal is to make things faster.

> **OLTP = Online Transaction Processing**
- Technologies: MySQL, All transactions OLTP Systems
- Data is stored in a way so that OLTP operational transactions are fast, like whatever operational transactions to
  run the website, webapplication like insert, update, delete.
- Opertional Systems, End-users are using it, if we run heavy analytics query then system band-with will go down and
  operational transactions eventually become slow.

> **OLAP = Online Analytical Processing**
- BigQuery, RedShift, SnowFlack, other systems like Databricks, Delta-Lake House etc
- Data is stored in a way so that OLAP such as analytical query or data analysis like data analytics is fast.

The technology design and the way data is stored in OLTP and OLAP are different. So, we have to transform the data,
the process of moving and transforming data from OLTP to OLAP is known as **ETL(Extract, Transform and Load) process**

There are other ways, but ETL is one of the popular ways.


### What is OLTP?

> **OLTP stands for Online Transaction Processing**.

OLTP systems are designed to manage day-to-day business transactions. <br/>
They handle frequent `INSERT`, `UPDATE`, `DELETE` and `SELECT` operations.

Examples:
- Banking transactions
- Online shopping orders
- ATM withdrawals
- Railway ticket booking
- Employee attendance systems

Example: **E-commerce application** <br/>
When a customer places an order:
1. Customer selects a product.
2. Order information is inserted into the database.
3. Inventory is updated.
4. Payment status is recorded.
5. Order confirmation is generated.
These operations are handled by an OLTP system.

### What is OLAP?

> **OLAP stands for Online Analytical Processing**.

OLAP systems are designed to analyze large volumes of historical data to support business intelligence, reporting 
and decision-making.

Examples:
- Monthly sales analysis
- Yearly revenue reports
- Customer purchasing behaviour
- Product performance analysis
- Regional sales comparisons

Example: **E-commerce application** <br/>
A business analyst wants to know:
- What was the total revenue in 2025?
- Which product generated the highest revenue?
- Which region had the highest sales?
- What was the month-over-month sales growth?
These analytical queries are handled by an OLAP system.

### OLTP vs OLAP - Key Differences

| Parameter	            | OLTP	                        | OLAP                                      |
|-----------------------|-------------------------------|-------------------------------------------|
| Full form	            | Online Transaction Processing	| Online Analytical Processing              |
| Purpose	              | Daily transactions	          | Data analysis                             |
| Operations            | `INSERT`, `UPDATE`, `DELETE`  | Complex SELECT queries                    |
| Data	                | Current, operational	        | Historical, integrated                    |
| Users	                | Customers, applications	      | Analysts, management                      |
| Query type            | Simple, short	                | Complex, long-running                     |
| Transactions          | Frequent	                    | Mostly read-oriented                      |
| Data volume per query | Usually small	                | Often large                               |
| Schema	              | Usually normalized	          | Often dimensional/denormalized            |
| Response time	        | Milliseconds	                | Seconds to minutes, depending on workload |
| Examples	            | `MySQL`, `PostgreSQL`         | `Snowflake`, `Redshift`, `BigQuery`       |

> OLTP focuses on transaction processing, whereas OLAP focuses on analytical processing.

### Architecture - How OLTP and OLAP Work Together

Consider an e-commerce company.

<img width="495" height="207" alt="image" src="https://github.com/user-attachments/assets/8d728727-a4cf-42e0-8e9c-ef2d07b7a150" />

### The typical data flow is:

<img width="337" height="442" alt="image" src="https://github.com/user-attachments/assets/b31a4331-dae3-42f9-9a66-61ed013378bf" />


### What does a Data Engineer do here?

As a Data Engineer, your responsibilities may include:
1. Extract data from OLTP databases.
2. Build ETL/ELT pipelines.
3. Clean and transform the extracted data.
4. Load the data into a data warehouse.
5. Implement incremental loading.
6. Optimize analytical queries.
7. Maintain data quality and consistency.

Real-world example:

Suppose an e-commerce company has 10 million orders in its operational database.

The business team wants monthly revenue reports for the last three years.

Instead of executing expensive analytical queries directly against the production database, the Data Engineer 
builds a pipeline that loads the required data into a data warehouse.

This protects the transactional workload while supporting analytical reporting.


### Important points :
1. OLTP = Transaction processing.
2. OLAP = Analytical processing.
3. OLTP = Usually normalized database design.
4. OLAP = Often dimensional and denormalized design.
5. Data Engineers build pipelines to transfer and transform OLTP data into OLAP systems.

<details>
  <summary> OLTP and OLAP Quiz </summary>

<br/>

| order_id | customer_id | amount	| order_date |
|----------|-------------|--------|------------|
| 101	     | 1	         | 500	  | 2026-01-05 |
| 102	     | 2	         | 1200	  | 2026-01-06 |
| 103	     | 1	         | 800	  | 2026-01-07 |
| 104	     | 3	         | 1500	  | 2026-02-02 |

OLTP query - Insert a new order
```sql
INSERT INTO Orders
      (order_id, customer_id, amount, order_date)
VALUES(105, 2, 900, '2026-02-05');

-- This is a transactional operation.
```
OLTP query - Update order information
```sql
UPDATE Orders
SET amount = 1000
WHERE order_id = 105;

-- This modifies an existing transaction record.
```

OLAP query - Calculate monthly revenue
```sql
SELECT
    YEAR(order_date) AS year,
    MONTH(order_date) AS month,
    SUM(amount) AS total_revenue
FROM Orders
GROUP BY YEAR(order_date), MONTH(order_date)
ORDER BY year, month;

-- This query aggregates historical transactional data to generate business insights.
```
OLAP query - Find top customers by revenue
```sql
SELECT
    customer_id,
    SUM(amount) AS total_spent
FROM Orders
GROUP BY customer_id
ORDER BY total_spent DESC
LIMIT 5;
```

> SQL syntax can be used in both OLTP and OLAP systems. <br/>
> The distinction is based on the system's purpose and workload, not simply the SQL operation.

**Scenario-Based Questions**

Q1. Why should we not run complex analytical queries directly on an OLTP database?
```
- OLTP databases are optimized for fast transactional operations. 
- Complex analytical queries can consume significant CPU, memory and I/O resources, potentially affecting
  transaction performance and application response times.
- Therefore, we generally replicate or extract operational data into a data warehouse for analytical processing.
```

Q2. Can an OLTP database support analytical queries?
```
Yes.
- An OLTP database can execute analytical queries, but it may not be optimized for large-scale analytical workloads.
- Performance can degrade when complex queries compete with transactional operations.
```

Q3. Can the same database technology be used for OLTP and OLAP?
```
Yes.
- Technologies such as PostgreSQL can support both workloads.
- However, the architecture, schema design, indexing, storage and optimization strategies may differ.
```

Q4. What happens if the OLTP database goes down? Will the data warehouse also stop working?
```
Not necessarily.
- If the warehouse already contains historical data, analysts can continue querying the available data.
- However, fresh data ingestion will generally be interrupted until the source becomes available again.
```

Q5. How do you ensure that data transferred from OLTP to OLAP is consistent?
```
Some approaches include:
- Incremental loading using timestamps or CDC.
- Transaction-aware extraction.
- Data validation and reconciliation.
- Duplicate handling and idempotent pipelines.
- Monitoring pipeline failures and data freshness.
```

**Statement	Correct TRUE/FALSE?**
- [x] OLTP is designed for frequent transactions.	 `True`
- [x] OLAP is mainly designed for historical analysis. `True`
- [ ] OLTP always uses denormalized schemas.	 `False`
- [x] OLAP queries often involve aggregation.	 `True`
- [ ] OLAP cannot perform INSERT operations.	`False`	
- [ ] OLTP and OLAP must use different database technologies. `False`

**MCQs**

Q1. Which system is best suited for processing thousands of banking transactions per second?
- [ ] A. OLAP
- [x] B. OLTP
- [ ] C. Data Lake
- [ ] D. Data Mart
> OLTP is designed for high-volume, low-latency transactional workloads.

Q2. A business wants to analyze five years of sales data across multiple regions. Which system is most suitable?
- [ ] A. OLTP
- [x] B. OLAP
- [ ] C. Operating System
- [ ] D. Cache
> OLAP is optimized for historical analysis and large aggregations.

Q3. Which workload generally benefits most from a denormalized star schema?
- [ ] A. OLTP
- [x] B. OLAP
- [ ] C. Transaction logging
- [ ] D. Application authentication
> Star schemas reduce joins and simplify analytical queries.

Q4. Why do Data Engineers commonly use CDC when moving data from OLTP to OLAP?
- [ ] A. To delete historical records
- [x] B. To capture changes in source data
- [ ] C. To normalize all tables
- [ ] D. To replace SQL
> Change Data Capture identifies inserts, updates and deletes in source systems so changes can be propagated to 
the warehouse.

Q5. An OLTP database receives orders continuously. The BI team runs resource-intensive reports on the same database,
slowing down transactions. What is the best architectural solution?
- [ ] A. Increase the number of indexes on every column
- [x] B. Move analytical workloads to a separate data warehouse
- [ ] C. Disable transaction logging
- [ ] D. Remove foreign keys
> Separating transactional and analytical workloads protects production performance while allowing independent 
analytical optimization.



</details>

---

</details>


<details>
  <summary> 3. <b> Normalization and Denormalization </b> </summary>

### What is Normalization?

> Normalization is ***the process of organizing data in a relational database to reduce data redundancy,
improve data integrity, and avoid insertion, update, and deletion anomalies***.

It involves dividing large tables into smaller related tables and establishing relationships using primary keys 
and foreign keys.

### Why do we need normalization?

| Student_ID | Student_Name | Course_ID | Course_Name |
|------------|--------------|-----------|-------------|
| 101	       | Rahul	      | C01	      | Python      |
| 101	       | Rahul	      | C02	      | SQL         |
| 102	       | Amit	        | C01	      | Python      |
| 103	       | Neha	        | C03	      | Java        |

Notice that:
- Rahul's name is repeated.
- Python is repeated.
- If a course name changes, we must update multiple rows.

This creates unnecessary redundancy.

#### Three major database anomalies

**1. Update Anomaly**
- Suppose the Python course name changes to Python Programming.
- We must update every row containing C01. If we miss one row, the data becomes inconsistent.

**2. Insertion Anomaly**
- Suppose we want to add a new course, C04 = Data Engineering, but no student has enrolled yet.
- We may be unable to insert the course independently into the existing table without introducing NULL values or
dummy student information.

**3. Deletion Anomaly**
- Suppose Neha is the only student enrolled in Java. If we delete Neha's record, we also lose the information about
the Java course.

Normalization helps prevent these problems.

### Normalization Forms: Step-by-Step

There are several normal forms.
- 1NF 
- 2NF
- 3NF
- BCNF

<details>
  <summary> <b> First Normal Form (1NF) </b> </summary>

> **Rule: Every column must contain atomic (indivisible) values, and each record must be uniquely identifiable.**

Consider this table:

Not in 1NF
| Student_ID | Student_Name | Subjects    |
|------------|--------------|-------------|
| 101	       | Rahul	      | Python, SQL |
| 102	       | Amit	        | Java, C++   |

The Subjects column contains multiple values.

To convert it into 1NF:

In 1NF
| Student_ID | Student_Name | Subject |
|------------|--------------|---------|
| 101	       | Rahul	      | Python  |
| 101	       | Rahul	      | SQL     |
| 102	       | Amit	        | Java    |
| 102	       | Amit	        | C++     |

Now every cell contains a single value.

> **1NF = Atomic values. No repeating groups or multi-valued attributes.**

---

</details>
<!---------------------------->

<details>
  <summary> <b> Second Normal Form (2NF) </b> </summary>

Rules:
1. The table must already be in 1NF.
2. Every non-key attribute must depend on the entire candidate key, not just part of a composite candidate key.

This is called removing partial dependency.

Consider:
| Student_ID | Course_ID | Student_Name | Course_Name | Marks |
|------------|-----------|--------------|-------------|-------|
| 101	       | C01	     | Rahul	      | Python	    | 85    |
| 101	       | C02	     | Rahul	      | SQL	        | 90    |
| 102	       | C01	     | Amit	        | Python	    | 78    |

Assume the composite primary key is `(Student_ID, Course_ID)`.

Dependencies:
- Student_ID → Student_Name
- Course_ID → Course_Name
- (Student_ID, Course_ID) → Marks

Here:
- Student_Name depends only on Student_ID.
- Course_Name depends only on Course_ID.
- Marks depends on the complete composite key.

Therefore, partial dependencies exist.

Solution: **Split into three tables**.

Student table
| Student_ID (PK) | Student_Name |
|-----------------|--------------|
| 101	            | Rahul        |
| 102	            | Amit         |

Course table
| Course_ID (PK) | Course_Name |
|----------------|-------------|
| C01	           | Python      |
| C02	           | SQL         |

Enrollment table
| Student_ID (FK) | Course_ID (FK) | Marks |
|-----------------|----------------|-------|
| 101	            | C01	           | 85    |
| 101	            | C02	           | 90    |
| 102	            | C01	           | 78    |

> **2NF = 1NF + No partial dependency**.

Important: A table with no composite candidate key cannot have a partial dependency, so if it is already in 1NF, 
it automatically satisfies 2NF.

---

</details>
<!---------------------------->

<details>
  <summary> <b> Third Normal Form (3NF) </b> </summary>

Rules:
1. The table must already be in 2NF.
2. There must be no transitive dependency of non-key attributes on candidate keys.

Consider:
| Employee_ID | Employee_Name | Department_ID | Department_Name |
|-------------|---------------|---------------|-----------------|
| 101	        | Rahul	        | D01	          | IT              |
| 102	        | Amit	        | D02	          | HR              |
| 103	        | Neha	        | D01	          | IT              |

Dependencies:
- Employee_ID → Employee_Name
- Employee_ID → Department_ID
- Department_ID → Department_Name

Therefore: `Employee_ID → Department_ID → Department_Name`

Department_Name depends on Employee_ID indirectly through Department_ID.

This is a transitive dependency.

Solution: **Split into two tables**.

Employee table
| Employee_ID (PK) | Employee_Name | Department_ID (FK) |
|------------------|---------------|--------------------|
| 101	             | Rahul	       | D01                |
| 102	             | Amit	         | D02                |
| 103	             | Neha	         | D01                |

Department table
| Department_ID (PK) | Department_Name |
|--------------------|-----------------|
| D01	               | IT              |
| D02	               | HR              |

> **3NF = 2NF + No transitive dependency of non-key attributes on candidate keys**.

---

</details>
<!---------------------------->

<details>
  <summary> <b> Boyce-Codd Normal Form (BCNF) </b> </summary>

BCNF is a stricter version of 3NF.

Rule: For every non-trivial functional dependency X → Y, X must be a superkey.

In simpler terms, every determinant must be a superkey.

Let's examine an example.
| Student | Subject	 | Instructor |
|---------|----------|------------|
| Rahul	  | Database | Amit       |
| Rahul	  | Java	   | Neha       |
| Amit	  | Database | Amit       |

Assume these business rules:
- A student can study multiple subjects.
- Each instructor teaches only one subject.
- A subject can have multiple instructors.

Functional dependencies:
- (Student, Subject) → Instructor
- Instructor → Subject

Candidate keys are:
- (Student, Subject)
- (Student, Instructor)

Instructor is not a superkey, but Instructor → Subject exists.

Therefore, the table violates BCNF.

We can decompose it into:
- Instructor_Subject (Instructor, Subject)
- Student_Instructor (Student, Instructor)

> **BCNF = Every determinant must be a superkey**.

---

</details>
<!---------------------------->

### What is Denormalization?

Denormalization is the process of intentionally combining tables or introducing redundant data to reduce joins
and improve query performance, particularly in analytical workloads.

It is commonly used in Data Warehousing and OLAP systems.

Example: Suppose we have two normalized tables.

Customers
| customer_id | customer_name |
|-------------|---------------|
| 101	        | Rahul         |
| 102	        | Amit          |

Orders
| order_id | customer_id | amount |
|----------|-------------|--------|
| 1	       | 101	       | 500    |
| 2	       | 102	       | 700    |
| 3	       | 101	       | 300    |

To get customer names with order amounts, we need a JOIN:
```sql
SELECT
    c.customer_name,
    o.order_id,
    o.amount
FROM Customers c
JOIN Orders o
    ON c.customer_id = o.customer_id;
```
In a denormalized design, we could store customer information directly alongside order information.

Denormalized Orders
| order_id | customer_id | customer_name | amount |
|----------|-------------|---------------|--------|
| 1	       | 101	       | Rahul	       | 500    |
| 2	       | 102	       | Amit	         | 700    |
| 3	       | 101	       | Rahul	       | 300    |

Now we can query the data without joining the Customers table.
```sql
SELECT
    customer_name,
    SUM(amount) AS total_spent
FROM Orders
GROUP BY customer_name;
```

Why is denormalization useful in Data Warehousing?
- Reduces the number of JOIN operations.
- Improves analytical query performance in suitable workloads.
- Simplifies reporting and BI queries.
- Makes data easier for business analysts to understand.

However, it also introduces trade-offs:
- More storage requirements.
- Data duplication.
- Potential data inconsistency.
- More complicated update and maintenance operations.

### Normalization vs Denormalization 

| Parameter	        | Normalization	                 | Denormalization                     |
|-------------------|--------------------------------|-------------------------------------|
| Main objective	  | Reduce redundancy	             | Improve read performance            |
| Data duplication	| Minimized	duplicaties          | Intentionally introduced duplicates |
| Tables	          | More tables	                   | Fewer or wider tables               |
| JOIN operations	  | Often more JOIN                | Often fewer JOIN                    |
| Storage	          | Generally lower	storage        | Generally higher storage            |
| Updates	          | Easier to maintain consistency | Can be more complex                 |
| Common usage	    | OLTP	                         | OLAP / Data Warehouse               |

Normalization is generally preferred in transactional systems, while denormalization is often preferred in
analytical systems.

This is a general design principle, not an absolute rule. The correct choice depends on the workload.

### Real world Example

Let's consider an e-commerce company.

It has the following operational tables:
- Customers
- Orders
- Products
- Order_Items
- Payments

The OLTP database might use a normalized design to maintain data consistency.

However, the Data Engineering team needs to build a warehouse for reporting.

They might create a denormalized dimensional model:

<img width="636" height="277" alt="image" src="https://github.com/user-attachments/assets/ced0d5d0-86fc-4bed-b96d-b25b76cff239" />

Fact_Sales
| order_id | customer_key | product_key	| date_key	| revenue |
|----------|--------------|-------------|-----------|---------|
| 1001	   | 101	        | 201	        | 20260101	| 500     |
| 1002	   | 102	        | 202	        | 20260102	| 700     |

Dim_Customer
| customer_key | customer_name | city  |
|--------------|---------------|-------|
| 101	         | Rahul	       | Patna |
| 102	         | Amit	         | Delhi |

Dim_Product
| product_key	| product_name | category    |
|-------------|--------------|-------------|
| 201	        | Laptop	     | Electronics |
| 202	        | Mobile	     | Electronics |

Here, we are using a star schema. Dimension tables are generally denormalized to simplify analytical queries.

A business analyst can now execute:
```sql

SELECT
    c.city,
    p.category,
    SUM(f.revenue) AS total_revenue
FROM Fact_Sales f
JOIN Dim_Customer c ON f.customer_key = c.customer_key
JOIN Dim_Product p ON f.product_key = p.product_key
GROUP BY c.city, p.category;
```

<details>
  <summary> Normalization Quiz </summary>



</details>

---

</details>



<details>
  <summary> 4. <b> Fact and Dimension Tables </b> </summary>

<br/>


---

</details>


<details>
  <summary> 5. <b> Star Schema vs Snowflake Schema </b> </summary>

<br/>


---

</details>



<details>
  <summary> 6. <b> Slowly Changing Dimensions (SCD Types 0, 1, 2, 3) </b> </summary>

<br/>


---

</details>


<details>
  <summary> 7. <b> Surrogate Keys vs Natural Keys </b> </summary>

<br/>


---

</details>


<details>
  <summary> 8. <b> Granularity and Fact Table Types </b> </summary>

<br/>


---

</details>


<details>
  <summary> 9. <b> Data Vault Modelling </b> </summary>

<br/>


---

</details>


<details>
  <summary> 10. <b> Real-world Data Modelling Scenarios </b> </summary>

<br/>


---

</details>


<!-----------Data Modelling------------------>

### Data Warehousing 


<details>
  <summary> 1. <b> Introduction to Data Warehousing </b> </summary>

<br/>


---

</details>


<details>
  <summary> 2. <b> OLTP vs Data Warehouse </b> </summary>

<br/>


---

</details>


<details>
  <summary> 3. <b> Data Warehouse Architecture </b> </summary>

<br/>


---

</details>


<details>
  <summary> 4. <b> ETL vs ELT </b> </summary>

<br/>


---

</details>

 
<details>
  <summary> 5. <b> Staging, ODS, Data Marts </b> </summary>

<br/>


---

</details>

 
<details>
  <summary> 6. <b> Enterprise Data Warehouse </b> </summary>

<br/>


---

</details>


<details>
  <summary> 7. <b> Data Lake vs Data Warehouse vs Lakehouse </b> </summary>

<br/>


---

</details>


<details>
  <summary> 8. <b> Partitioning and Clustering </b> </summary>

<br/>


---

</details>


<details>
  <summary> 9. <b> Incremental and Full Load </b> </summary>

<br/>


---

</details>

 
<details>
  <summary> 10. <b> Data Warehouse Performance Optimization </b> </summary>

<br/>


---

</details>

<!-----------Data Warehousing------------------>

### 3. Python

<details>
  <summary> <b> </b> </summary>

<br/>
  
</details>
<!----------------------------->

---
<!------------Python----------------->


### 4. Spark

<details>
  <summary> <b> </b> </summary>

<br/>
  
</details>
<!----------------------------->

---
<!-----------Spark------------------>

### 5. PySpark

<details>
  <summary> <b> </b> </summary>

<br/>
  
</details>
<!----------------------------->

---
<!-----------PySpark------------------>

