# SQL Exercise 4 - Medium: Advanced Filtering and String Functions

**Difficulty:** Medium  
**Goal:** Learn LIKE, IN, string functions, and more complex WHERE conditions.

## Setup

First, create and populate a table called `employees`:

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100),
    department VARCHAR(50),
    salary DECIMAL(10,2),
    hire_date DATE
);

INSERT INTO employees VALUES
    (1, 'John', 'Smith', 'john.smith@company.com', 'Engineering', 75000.00, '2020-01-15'),
    (2, 'Jane', 'Doe', 'jane.doe@company.com', 'Marketing', 65000.00, '2020-03-20'),
    (3, 'Bob', 'Johnson', 'bob.johnson@company.com', 'Engineering', 80000.00, '2019-06-10'),
    (4, 'Alice', 'Williams', 'alice.williams@company.com', 'Sales', 60000.00, '2021-02-01'),
    (5, 'Charlie', 'Brown', 'charlie.brown@company.com', 'Engineering', 72000.00, '2020-08-15'),
    (6, 'Diana', 'Davis', 'diana.davis@company.com', 'Marketing', 68000.00, '2021-05-10'),
    (7, 'Edward', 'Miller', 'edward.miller@company.com', 'Sales', 62000.00, '2022-01-05'),
    (8, 'Fiona', 'Wilson', 'fiona.wilson@company.com', 'HR', 55000.00, '2021-09-12');
```

## Tasks

### Task 1: Pattern Matching with LIKE

Write a query to find all employees whose last name starts with 'S'.

**Hint:** Use `WHERE last_name LIKE 'S%'` (the % is a wildcard)

### Task 2: Pattern Matching - Contains

Write a query to find all employees whose email contains 'company'.

**Hint:** Use `WHERE email LIKE '%company%'`

### Task 3: Multiple Values with IN

Write a query to find employees in either 'Engineering' or 'Marketing' departments.

**Hint:** Use `WHERE department IN ('Engineering', 'Marketing')`

### Task 4: Combining Conditions with AND

Write a query to find Engineering employees with salary greater than 70000.

**Hint:** Use `WHERE department = 'Engineering' AND salary > 70000`

### Task 5: Combining Conditions with OR

Write a query to find employees with salary less than 60000 OR in the HR department.

**Hint:** Use `WHERE salary < 60000 OR department = 'HR'`

### Task 6: Using NOT

Write a query to find all employees NOT in the Sales department.

**Hint:** Use `WHERE department != 'Sales'` or `WHERE department <> 'Sales'` or `WHERE NOT department = 'Sales'`

### Task 7: String Concatenation

Write a query to show full names (first_name + ' ' + last_name) for all employees.

**Hint:** In H2, use `SELECT first_name || ' ' || last_name AS full_name FROM employees;`

### Task 8: Uppercase Conversion

Write a query to show all department names in uppercase.

**Hint:** Use `SELECT UPPER(department) FROM employees;` (or `DISTINCT` to avoid duplicates)

### Task 9: Filter by Date Range

Write a query to find employees hired in 2020.

**Hint:** Use `WHERE hire_date >= '2020-01-01' AND hire_date < '2021-01-01'` or `WHERE YEAR(hire_date) = 2020`

### Task 10: Complex Query

Write a query to find Engineering employees hired after 2020-01-01 with salary above 70000, sorted by salary descending.

**Hint:** Combine WHERE conditions and ORDER BY

## Deliverables

- All 10 SQL queries from the tasks above

## Expected Results

- Task 1: Should show John Smith
- Task 2: Should show all employees (all emails contain 'company')
- Task 3: Should show 5 employees (John, Jane, Bob, Charlie, Diana)
- Task 4: Should show 3 employees (Bob, Charlie, and possibly John)
- Task 5: Should show employees with low salary or in HR
- Task 6: Should show 6 employees (excluding Alice and Edward)
- Task 7: Should show full names for all employees
- Task 8: Should show uppercase department names
- Task 9: Should show employees hired in 2020
- Task 10: Should show filtered and sorted Engineering employees

---

**Next:** Ready for the final challenge? Move to Exercise 5!

