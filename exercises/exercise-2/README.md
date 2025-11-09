# SQL Exercise 2 - Easy: Filtering and Sorting

**Difficulty:** Easy  
**Goal:** Learn WHERE clauses, comparison operators, and ORDER BY.

## Setup

First, create and populate a table called `products`:

```sql
CREATE TABLE products (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    price DECIMAL(10,2),
    category VARCHAR(50),
    stock INT
);

INSERT INTO products VALUES
    (1, 'Laptop', 999.99, 'Electronics', 15),
    (2, 'Mouse', 29.99, 'Electronics', 50),
    (3, 'Desk Chair', 199.99, 'Furniture', 8),
    (4, 'Notebook', 5.99, 'Stationery', 100),
    (5, 'Monitor', 299.99, 'Electronics', 20),
    (6, 'Pen', 2.99, 'Stationery', 200),
    (7, 'Desk', 349.99, 'Furniture', 5),
    (8, 'Keyboard', 79.99, 'Electronics', 30);
```

## Tasks

### Task 1: Find Expensive Products

Write a query to find all products that cost more than 100.00.

**Hint:** Use `WHERE price > 100.00`

### Task 2: Find Products by Category

Write a query to show all products in the 'Electronics' category.

**Hint:** Use `WHERE category = 'Electronics'`

### Task 3: Find Low Stock Items

Write a query to find products with stock less than 20.

**Hint:** Use `WHERE stock < 20`

### Task 4: Sort by Price

Write a query to show all products sorted by price from lowest to highest.

**Hint:** Use `ORDER BY price ASC` (ASC is optional, it's the default)

### Task 5: Sort by Price (Descending)

Write a query to show all products sorted by price from highest to lowest.

**Hint:** Use `ORDER BY price DESC`

### Task 6: Filter and Sort

Write a query to find all Electronics products, sorted by price (lowest first).

**Hint:** Combine `WHERE` and `ORDER BY`

### Task 7: Multiple Conditions

Write a query to find products that cost between 50 and 200 (inclusive).

**Hint:** Use `WHERE price >= 50 AND price <= 200` or `WHERE price BETWEEN 50 AND 200`

## Deliverables

- All 7 SQL queries from the tasks above

## Expected Results

- Task 1: Should show 4 products (Laptop, Desk Chair, Monitor, Desk)
- Task 2: Should show 4 products (Laptop, Mouse, Monitor, Keyboard)
- Task 3: Should show 3 products (Desk Chair, Notebook, Desk)
- Task 4: Should show all 8 products sorted ascending by price
- Task 5: Should show all 8 products sorted descending by price
- Task 6: Should show 4 Electronics products sorted by price
- Task 7: Should show 3 products (Mouse, Desk Chair, Keyboard)

---

**Next:** Ready for more? Move to Exercise 3!

