# SQL Exercise 5 - Medium-Advanced: Subqueries and Advanced Aggregation

**Difficulty:** Medium-Advanced  
**Goal:** Learn subqueries, HAVING clause, and more complex aggregations.

## Setup

First, create and populate a table called `orders`:

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    product_name VARCHAR(100),
    quantity INT,
    unit_price DECIMAL(10,2),
    order_date DATE,
    status VARCHAR(20)
);

INSERT INTO orders VALUES
    (1, 'Alice', 'Laptop', 1, 999.99, '2024-01-10', 'Completed'),
    (2, 'Bob', 'Mouse', 2, 29.99, '2024-01-11', 'Completed'),
    (3, 'Alice', 'Keyboard', 1, 79.99, '2024-01-12', 'Completed'),
    (4, 'Charlie', 'Monitor', 1, 299.99, '2024-01-13', 'Pending'),
    (5, 'Diana', 'Laptop', 1, 999.99, '2024-01-14', 'Completed'),
    (6, 'Bob', 'Desk Chair', 1, 199.99, '2024-01-15', 'Completed'),
    (7, 'Alice', 'Mouse', 3, 29.99, '2024-01-16', 'Completed'),
    (8, 'Eve', 'Keyboard', 2, 79.99, '2024-01-17', 'Pending'),
    (9, 'Charlie', 'Laptop', 1, 999.99, '2024-01-18', 'Completed'),
    (10, 'Alice', 'Monitor', 1, 299.99, '2024-01-19', 'Completed');
```

## Tasks

### Task 1: Subquery - Find Above Average

Write a query to find all orders where the unit_price is above the average unit_price.

**Hint:** Use a subquery: `SELECT * FROM orders WHERE unit_price > (SELECT AVG(unit_price) FROM orders);`

### Task 2: Subquery - Count Orders Above Average

Write a query to count how many orders have a unit_price above the average.

**Hint:** Similar to Task 1, but use COUNT

### Task 3: HAVING - Filter Groups

Write a query to show customers who have made more than 2 orders.

**Hint:** Use `GROUP BY customer_name HAVING COUNT(*) > 2`

### Task 4: HAVING - Total Spending

Write a query to show customers whose total spending (sum of quantity × unit_price) is greater than 500.

**Hint:** Use `GROUP BY customer_name HAVING SUM(quantity * unit_price) > 500`

### Task 5: Subquery in SELECT

Write a query to show each order with a column indicating whether its unit_price is above or below average.

**Hint:** Use a subquery in SELECT: `SELECT *, CASE WHEN unit_price > (SELECT AVG(unit_price) FROM orders) THEN 'Above Average' ELSE 'Below Average' END AS price_status FROM orders;`

### Task 6: Filter Completed Orders Only

Write a query to find customers who have made at least 2 completed orders.

**Hint:** Use `WHERE status = 'Completed'` and `GROUP BY` with `HAVING COUNT(*) >= 2`

### Task 7: Average Order Value per Customer

Write a query to show the average order value (quantity × unit_price) for each customer, but only for customers with more than 1 order.

**Hint:** Use `GROUP BY customer_name HAVING COUNT(*) > 1` and `AVG(quantity * unit_price)`

### Task 8: Find Maximum Order Value

Write a query to find the customer who made the single highest-value order (quantity × unit_price).

**Hint:** Use `ORDER BY (quantity * unit_price) DESC LIMIT 1` or a subquery with MAX

### Task 9: Count Products Ordered

Write a query to show how many times each product was ordered, sorted by count descending.

**Hint:** Use `GROUP BY product_name` with `COUNT(*)` and `ORDER BY COUNT(*) DESC`

### Task 10: Complex Aggregation

Write a query to show for each customer:
- Total number of orders
- Total quantity ordered
- Total amount spent
- Average order value

Only show customers who have made at least 2 orders.

**Hint:** Combine multiple aggregations in SELECT with GROUP BY and HAVING

## Deliverables

- All 10 SQL queries from the tasks above

## Expected Results

- Task 1: Should show orders with unit_price above average
- Task 2: Should return a count number
- Task 3: Should show Alice (3 orders) and possibly others
- Task 4: Should show customers with high total spending
- Task 5: Should show all orders with price_status column
- Task 6: Should show customers with multiple completed orders
- Task 7: Should show average order values per customer
- Task 8: Should show the highest single order
- Task 9: Should show product order counts
- Task 10: Should show comprehensive customer statistics

## Tips

- **Subqueries:** Can be used in WHERE, SELECT, and HAVING clauses
- **HAVING vs WHERE:** WHERE filters rows before grouping, HAVING filters groups after grouping
- **CASE statements:** Useful for conditional logic in SELECT
- **Multiple aggregations:** You can use multiple aggregate functions in the same SELECT

---

**Congratulations!** You've completed all SQL exercises! 🎉

You now have a solid foundation in:
- Creating and querying tables
- Filtering and sorting data
- Aggregation functions
- Advanced filtering and string functions
- Subqueries and complex aggregations

Keep practicing and exploring SQL!

