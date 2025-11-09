# SQL Exercise 7 - Medium: Table Management (DROP, TRUNCATE, ALTER)

**Difficulty:** Medium  
**Goal:** Learn how to manage table structure and data using DROP, TRUNCATE, and ALTER TABLE.

## Setup

First, create and populate tables for this exercise:

```sql
CREATE TABLE customers (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    age INT,
    city VARCHAR(50)
);

INSERT INTO customers VALUES
    (1, 'Alice Johnson', 'alice@email.com', 28, 'New York'),
    (2, 'Bob Smith', 'bob@email.com', 35, 'Los Angeles'),
    (3, 'Charlie Brown', 'charlie@email.com', 22, 'Chicago'),
    (4, 'Diana Prince', 'diana@email.com', 30, 'New York'),
    (5, 'Edward Norton', 'edward@email.com', 40, 'Boston');

CREATE TABLE temp_data (
    id INT PRIMARY KEY,
    value VARCHAR(50)
);

INSERT INTO temp_data VALUES
    (1, 'Temporary'),
    (2, 'Test'),
    (3, 'Data');
```

## Tasks

### Task 1: TRUNCATE - Remove All Data

Remove all data from the `temp_data` table but keep the table structure.

**Hint:** Use `TRUNCATE TABLE temp_data;`

**Note:** After truncating, verify the table still exists but is empty: `SELECT * FROM temp_data;`

### Task 2: DROP TABLE - Remove Entire Table

Delete the `temp_data` table completely (structure and data).

**Hint:** Use `DROP TABLE temp_data;`

**Note:** After dropping, trying to SELECT from it will give an error.

### Task 3: ALTER TABLE - Add a Column

Add a new column `phone` (VARCHAR(20)) to the `customers` table.

**Hint:** Use `ALTER TABLE customers ADD COLUMN phone VARCHAR(20);`

### Task 4: ALTER TABLE - Modify Column

Change the `age` column to allow NULL values (if it doesn't already).

**Hint:** Use `ALTER TABLE customers ALTER COLUMN age INT NULL;` (H2 syntax may vary)

**Note:** In H2, you might need to recreate the column. Try: `ALTER TABLE customers ALTER COLUMN age SET NULL;`

### Task 5: ALTER TABLE - Rename Column

Rename the `city` column to `location` in the `customers` table.

**Hint:** Use `ALTER TABLE customers ALTER COLUMN city RENAME TO location;`

**Note:** H2 syntax: `ALTER TABLE customers ALTER COLUMN city RENAME TO location;`

### Task 6: ALTER TABLE - Drop Column

Remove the `age` column from the `customers` table.

**Hint:** Use `ALTER TABLE customers DROP COLUMN age;`

### Task 7: Update New Column

Update the `phone` column for Alice Johnson to '555-0100'.

**Hint:** Use `UPDATE customers SET phone = '555-0100' WHERE name = 'Alice Johnson';`

### Task 8: Verify Final Structure

Write a query to show the structure of the `customers` table.

**Hint:** In H2 Console, you can use: `SELECT * FROM INFORMATION_SCHEMA.COLUMNS WHERE TABLE_NAME = 'CUSTOMERS';`

Or simply: `SELECT * FROM customers;` to see the current columns and data.

## Important Notes

⚠️ **Differences Between DROP, TRUNCATE, and DELETE:**

- **DELETE:** Removes specific rows (can use WHERE), can be rolled back, slower
- **TRUNCATE:** Removes ALL rows, faster than DELETE, cannot be rolled back, keeps table structure
- **DROP:** Removes entire table (structure + data), cannot be rolled back

⚠️ **ALTER TABLE Considerations:**
- Adding columns is usually safe
- Dropping columns permanently removes data
- Modifying columns may require data type compatibility
- Always backup data before major structural changes

## Deliverables

- Your TRUNCATE statement (task 1)
- Your DROP TABLE statement (task 2)
- All ALTER TABLE statements (tasks 3-6)
- Your UPDATE statement (task 7)
- Your verification query (task 8)

## Expected Results

- After Task 1: `temp_data` table exists but is empty
- After Task 2: `temp_data` table no longer exists
- After Task 3: `customers` table has a new `phone` column (NULL for existing rows)
- After Task 4: `age` column allows NULL values
- After Task 5: Column is now called `location` instead of `city`
- After Task 6: `age` column is removed
- After Task 7: Alice Johnson has phone '555-0100'
- After Task 8: You can see the final table structure

---

**Next:** Ready for more advanced concepts? Move to Exercise 8!

