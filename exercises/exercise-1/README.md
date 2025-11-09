# SQL Exercise 1 - Super Easy: Creating and Querying Tables

**Difficulty:** Super Easy  
**Goal:** Learn basic CREATE TABLE, INSERT, and SELECT statements.

## Setup

First, let's create a simple table to work with.

## Tasks

### Task 1: Create a Table

Create a table called `students` with the following columns:
- `id` - an integer (primary key)
- `name` - a text field (VARCHAR) with maximum 50 characters
- `age` - an integer
- `grade` - a text field (VARCHAR) with maximum 10 characters

**Hint:** Use `CREATE TABLE` with `PRIMARY KEY` for the id column.

### Task 2: Insert Data

Insert the following students into your table:
- Student 1: id=1, name='Alice', age=18, grade='A'
- Student 2: id=2, name='Bob', age=19, grade='B'
- Student 3: id=3, name='Charlie', age=18, grade='A'
- Student 4: id=4, name='Diana', age=20, grade='C'

**Hint:** Use `INSERT INTO` statements. You can insert multiple rows at once!

### Task 3: Query All Data

Write a query to display all students from the table.

**Hint:** Use `SELECT * FROM students;`

### Task 4: Query Specific Columns

Write a query to show only the `name` and `grade` columns for all students.

**Hint:** Instead of `*`, specify column names: `SELECT name, grade FROM students;`

### Task 5: Filter Data

Write a query to find all students who have grade 'A'.

**Hint:** Use `WHERE` clause: `SELECT * FROM students WHERE grade = 'A';`

## Deliverables

- Your CREATE TABLE statement
- Your INSERT statements
- Your SELECT queries (all 3 from tasks 3, 4, and 5)

## Expected Results

After completing all tasks:
- Task 3 should show 4 students
- Task 4 should show names and grades only
- Task 5 should show 2 students (Alice and Charlie)

---

**Next:** Once you're comfortable with these basics, move to Exercise 2!

