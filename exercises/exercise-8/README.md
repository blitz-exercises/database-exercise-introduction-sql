# SQL Exercise 8 - Medium: Advanced SQL Features (DISTINCT, NULL Handling, LIMIT)

**Difficulty:** Medium  
**Goal:** Learn DISTINCT, NULL handling, LIMIT, and other useful SQL features.

## Setup

First, create and populate a table called `inventory`:

```sql
CREATE TABLE inventory (
    id INT PRIMARY KEY,
    product_name VARCHAR(100),
    category VARCHAR(50),
    quantity INT,
    price DECIMAL(10,2),
    supplier VARCHAR(100),
    last_restocked DATE
);

INSERT INTO inventory VALUES
    (1, 'Laptop', 'Electronics', 15, 999.99, 'TechCorp', '2024-01-15'),
    (2, 'Mouse', 'Electronics', 50, 29.99, 'TechCorp', '2024-01-20'),
    (3, 'Desk Chair', 'Furniture', NULL, 199.99, 'FurnitureCo', '2024-01-10'),
    (4, 'Notebook', 'Stationery', 100, 5.99, NULL, '2024-01-25'),
    (5, 'Monitor', 'Electronics', 20, 299.99, 'TechCorp', '2024-01-18'),
    (6, 'Pen', 'Stationery', NULL, 2.99, 'OfficeSupplies', NULL),
    (7, 'Desk', 'Furniture', 5, 349.99, 'FurnitureCo', '2024-01-12'),
    (8, 'Keyboard', 'Electronics', 30, 79.99, NULL, '2024-01-22'),
    (9, 'Laptop', 'Electronics', 10, 999.99, 'TechCorp', '2024-01-15'),
    (10, 'Mouse', 'Electronics', 25, 29.99, 'TechCorp', '2024-01-20');
```

## Tasks

### Task 1: DISTINCT - Remove Duplicates

Write a query to show all unique product names from the inventory.

**Hint:** Use `SELECT DISTINCT product_name FROM inventory;`

### Task 2: DISTINCT Multiple Columns

Write a query to show all unique combinations of category and supplier.

**Hint:** Use `SELECT DISTINCT category, supplier FROM inventory;`

### Task 3: COUNT DISTINCT

Write a query to count how many different categories exist in the inventory.

**Hint:** Use `SELECT COUNT(DISTINCT category) FROM inventory;`

### Task 4: NULL Handling - IS NULL

Write a query to find all products where the quantity is NULL.

**Hint:** Use `SELECT * FROM inventory WHERE quantity IS NULL;`

### Task 5: NULL Handling - IS NOT NULL

Write a query to find all products that have a supplier (supplier is not NULL).

**Hint:** Use `SELECT * FROM inventory WHERE supplier IS NOT NULL;`

### Task 6: COALESCE - Replace NULL

Write a query to show all products with their quantity, but replace NULL quantities with 0.

**Hint:** Use `SELECT product_name, COALESCE(quantity, 0) AS quantity FROM inventory;`

### Task 7: LIMIT - Top N Results

Write a query to show the top 3 most expensive products.

**Hint:** Use `SELECT * FROM inventory ORDER BY price DESC LIMIT 3;`

### Task 8: LIMIT with OFFSET - Pagination

Write a query to show products 4 through 6 when sorted by price (ascending).

**Hint:** Use `SELECT * FROM inventory ORDER BY price ASC LIMIT 3 OFFSET 3;`

**Note:** OFFSET skips the first N rows, then LIMIT takes the next M rows.

### Task 9: Complex NULL Handling

Write a query to show all products where either quantity is NULL OR last_restocked is NULL.

**Hint:** Use `SELECT * FROM inventory WHERE quantity IS NULL OR last_restocked IS NULL;`

### Task 10: COALESCE in Calculations

Write a query to calculate total value (quantity × price) for each product, treating NULL quantities as 0.

**Hint:** Use `SELECT product_name, COALESCE(quantity, 0) * price AS total_value FROM inventory;`

### Task 11: DISTINCT with ORDER BY

Write a query to show unique categories, sorted alphabetically.

**Hint:** Use `SELECT DISTINCT category FROM inventory ORDER BY category;`

### Task 12: Multiple NULL Conditions

Write a query to find products that have both a supplier AND a last_restocked date (neither is NULL).

**Hint:** Use `SELECT * FROM inventory WHERE supplier IS NOT NULL AND last_restocked IS NOT NULL;`

## Important Notes

📝 **Key Concepts:**

- **DISTINCT:** Removes duplicate rows from results
- **NULL:** Represents missing/unknown data (use IS NULL/IS NOT NULL, not = NULL)
- **COALESCE:** Returns first non-NULL value from a list (useful for defaults)
- **LIMIT:** Restricts number of rows returned (useful for pagination)
- **OFFSET:** Skips a number of rows before returning results

## Deliverables

- All 12 SQL queries from the tasks above

## Expected Results

- Task 1: Should show unique product names (Laptop, Mouse, Desk Chair, etc.)
- Task 2: Should show unique category-supplier combinations
- Task 3: Should return 3 (Electronics, Furniture, Stationery)
- Task 4: Should show Desk Chair and Pen (quantity is NULL)
- Task 5: Should show products with suppliers (excluding Notebook, Keyboard, Pen)
- Task 6: Should show all products with NULL quantities replaced by 0
- Task 7: Should show Laptop, Desk, Monitor (top 3 by price)
- Task 8: Should show products ranked 4th, 5th, 6th by price
- Task 9: Should show products with missing quantity or restock date
- Task 10: Should show total_value with NULL quantities treated as 0
- Task 11: Should show 3 categories sorted alphabetically
- Task 12: Should show products with both supplier and restock date

---

**Congratulations!** You've completed all SQL exercises! 🎉

You now have a comprehensive understanding of:
- Creating and querying tables
- Filtering and sorting data
- Aggregation functions and grouping
- Advanced filtering and string functions
- Subqueries and complex aggregations
- Updating and deleting data
- Table management (DROP, TRUNCATE, ALTER)
- DISTINCT, NULL handling, LIMIT, and more

Keep practicing and exploring SQL!

