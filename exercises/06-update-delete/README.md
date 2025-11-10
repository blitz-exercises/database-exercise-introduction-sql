# SQL Exercise 6 - Easy-Medium: UPDATE and DELETE Statements

**Difficulty:** Easy-Medium  
**Goal:** Learn how to modify and delete data using UPDATE and DELETE statements.

## Setup

First, create and populate a table called `books`:

```sql
CREATE TABLE books (
    id INT PRIMARY KEY,
    title VARCHAR(200),
    author VARCHAR(100),
    genre VARCHAR(50),
    price DECIMAL(10,2),
    in_stock BOOLEAN,
    published_year INT
);

INSERT INTO books VALUES
    (1, 'The Great Gatsby', 'F. Scott Fitzgerald', 'Fiction', 12.99, true, 1925),
    (2, '1984', 'George Orwell', 'Dystopian', 14.99, true, 1949),
    (3, 'To Kill a Mockingbird', 'Harper Lee', 'Fiction', 13.99, false, 1960),
    (4, 'Pride and Prejudice', 'Jane Austen', 'Romance', 11.99, true, 1813),
    (5, 'The Catcher in the Rye', 'J.D. Salinger', 'Fiction', 12.99, true, 1951),
    (6, 'Lord of the Flies', 'William Golding', 'Fiction', 13.49, false, 1954),
    (7, 'Animal Farm', 'George Orwell', 'Dystopian', 10.99, true, 1945),
    (8, 'Brave New World', 'Aldous Huxley', 'Dystopian', 15.99, true, 1932);
```

## Tasks

### Task 1: Update a Single Value

Update the price of 'The Great Gatsby' to 15.99.

**Hint:** Use `UPDATE books SET price = 15.99 WHERE title = 'The Great Gatsby';`

### Task 2: Update Multiple Columns

Update 'To Kill a Mockingbird' to set its price to 14.99 and in_stock to true.

**Hint:** Use `UPDATE books SET price = 14.99, in_stock = true WHERE title = 'To Kill a Mockingbird';`

### Task 3: Update Based on Condition

Increase the price of all Dystopian books by 2.00.

**Hint:** Use `UPDATE books SET price = price + 2.00 WHERE genre = 'Dystopian';`

### Task 4: Update All Rows

Set in_stock to false for all books published before 1950.

**Hint:** Use `UPDATE books SET in_stock = false WHERE published_year < 1950;`

### Task 5: Delete a Single Row

Delete the book 'Lord of the Flies' from the table.

**Hint:** Use `DELETE FROM books WHERE title = 'Lord of the Flies';`

### Task 6: Delete Based on Condition

Delete all books that are not in stock.

**Hint:** Use `DELETE FROM books WHERE in_stock = false;`

### Task 7: Delete Based on Multiple Conditions

Delete all Fiction books published before 1952.

**Hint:** Use `DELETE FROM books WHERE genre = 'Fiction' AND published_year < 1950;`

### Task 8: Verify Changes

Write a query to show all remaining books, sorted by title.

**Hint:** Use `SELECT * FROM books ORDER BY title;`

## Important Notes

⚠️ **Be Careful with UPDATE and DELETE!**
- Always use a `WHERE` clause unless you want to update/delete ALL rows
- Test your WHERE condition with a SELECT first before running UPDATE/DELETE
- In production databases, these operations are often irreversible

## Deliverables

- All UPDATE statements (tasks 1-4)
- All DELETE statements (tasks 5-7)
- Your verification query (task 8)

## Expected Results

- After Task 1: 'The Great Gatsby' price should be 15.99
- After Task 2: 'To Kill a Mockingbird' should have price 14.99 and in_stock true
- After Task 3: Dystopian books (1984, Animal Farm, Brave New World) should have increased prices
- After Task 4: Books before 1950 should have in_stock = false
- After Task 5: 'Lord of the Flies' should be removed
- After Task 6: All books with in_stock = false should be removed
- After Task 7: 'The Catcher in the Rye' should be removed (Fiction, published 1951)

---

**Next:** Ready to learn about table management? Move to Exercise 7!

