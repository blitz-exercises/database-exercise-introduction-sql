# SQL Exercise 3 - Easy-Medium: Aggregation Functions

**Difficulty:** Easy-Medium  
**Goal:** Learn COUNT, SUM, AVG, MIN, MAX, and GROUP BY.

## Setup

First, create and populate a table called `sales`:

```sql
CREATE TABLE sales (
    id INT PRIMARY KEY,
    product_name VARCHAR(100),
    category VARCHAR(50),
    quantity INT,
    unit_price DECIMAL(10,2),
    sale_date DATE
);

INSERT INTO sales VALUES
    (1, 'Laptop', 'Electronics', 2, 999.99, '2024-01-15'),
    (2, 'Mouse', 'Electronics', 5, 29.99, '2024-01-15'),
    (3, 'Desk Chair', 'Furniture', 1, 199.99, '2024-01-16'),
    (4, 'Notebook', 'Stationery', 10, 5.99, '2024-01-16'),
    (5, 'Monitor', 'Electronics', 3, 299.99, '2024-01-17'),
    (6, 'Pen', 'Stationery', 20, 2.99, '2024-01-17'),
    (7, 'Keyboard', 'Electronics', 4, 79.99, '2024-01-18'),
    (8, 'Laptop', 'Electronics', 1, 999.99, '2024-01-18'),
    (9, 'Notebook', 'Stationery', 15, 5.99, '2024-01-19'),
    (10, 'Desk', 'Furniture', 2, 349.99, '2024-01-19');
```

## Tasks

### Task 1: Count All Sales

Write a query to count the total number of sales records.

**Hint:** Use `SELECT COUNT(*) FROM sales;`

### Task 2: Count Distinct Products

Write a query to count how many different products were sold.

**Hint:** Use `SELECT COUNT(DISTINCT product_name) FROM sales;`

### Task 3: Calculate Total Revenue

Write a query to calculate the total revenue (sum of quantity × unit_price for all sales).

**Hint:** Use `SELECT SUM(quantity * unit_price) FROM sales;`

### Task 4: Find Average Unit Price

Write a query to find the average unit price of all sales.

**Hint:** Use `SELECT AVG(unit_price) FROM sales;`

### Task 5: Find Most Expensive Sale

Write a query to find the highest unit price.

**Hint:** Use `SELECT MAX(unit_price) FROM sales;`

### Task 6: Find Cheapest Sale

Write a query to find the lowest unit price.

**Hint:** Use `SELECT MIN(unit_price) FROM sales;`

### Task 7: Group by Category

Write a query to show the total quantity sold for each category.

**Hint:** Use `SELECT category, SUM(quantity) FROM sales GROUP BY category;`

### Task 8: Count Sales per Category

Write a query to count how many sales were made in each category.

**Hint:** Use `SELECT category, COUNT(*) FROM sales GROUP BY category;`

### Task 9: Average Price per Category

Write a query to show the average unit price for each category.

**Hint:** Use `SELECT category, AVG(unit_price) FROM sales GROUP BY category;`

### Task 10: Total Revenue per Category

Write a query to calculate total revenue (quantity × unit_price) for each category.

**Hint:** Use `SELECT category, SUM(quantity * unit_price) FROM sales GROUP BY category;`

## Deliverables

- All 10 SQL queries from the tasks above

## Expected Results

- Task 1: Should return 10
- Task 2: Should return 7 (different products)
- Task 3: Should return total revenue amount
- Task 4: Should return average unit price
- Task 5: Should return 999.99
- Task 6: Should return 2.99
- Task 7: Should show 3 rows (Electronics, Furniture, Stationery) with their totals
- Task 8: Should show 3 rows with counts per category
- Task 9: Should show 3 rows with average prices per category
- Task 10: Should show 3 rows with total revenue per category

---

**Next:** Ready for more challenges? Move to Exercise 4!

