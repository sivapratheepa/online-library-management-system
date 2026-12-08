
# Online Library Management System – Week 4

## Week 4 – Implementing SQL Data Manipulation Commands

### 1. DML Overview

DML (Data Manipulation Language) is used to change and manage the records stored in database tables.

The main DML commands are:

- **INSERT** – Adds new records into a table.
- **UPDATE** – Modifies existing records in a table.
- **DELETE** – Removes selected records from a table.
- **SELECT** – Retrieves records from a table and is commonly taught alongside DML in this weekly plan.

### 2. INSERT Command

The INSERT command is used to add new records into a database table.

**Syntax:**

```sql
INSERT INTO table_name (column1, column2)
VALUES (value1, value2);
```

**Example:**

```sql
INSERT INTO CATEGORY
(category_id, category_name, description)
VALUES
(1, 'Computer Science', 'Computing books');

INSERT INTO AUTHOR
(author_id, author_name, biography)
VALUES
(1, 'A. Kumar', 'Database author');
```

**Expected Output:**

```text
1 row created.
```

The message is displayed after each successful INSERT statement.

### 3. UPDATE Command

The UPDATE command is used to modify existing records in a table.

**Syntax:**

```sql
UPDATE table_name
SET column_name = value
WHERE condition;
```

**Example:**

```sql
UPDATE BOOK
SET available_copies = 5
WHERE book_id = 101;
```

**Expected Output:**

```text
1 row updated.
```

The row is updated only if BOOK_ID 101 exists.

**Important Note:**

Always use a WHERE clause when you want to update only selected records. Without WHERE, all rows in the table may be updated.

### 4. DELETE Command

The DELETE command is used to remove existing records from a table.

**Syntax:**

```sql
DELETE FROM table_name
WHERE condition;
```

**Example:**

```sql
DELETE FROM MEMBER
WHERE member_id = 105;
```

**Expected Output:**

```text
1 row deleted.
```

The record is deleted only if the member exists and no database constraint prevents deletion.

**Important Note:**

A foreign key constraint may prevent deleting a parent record when it is referenced by a child table, such as BOOK_ISSUE.

### 5. SELECT, WHERE and ORDER BY

The SELECT command retrieves data from database tables.

The WHERE clause filters records based on a specified condition.

The ORDER BY clause sorts the retrieved records.

**Syntax:**

```sql
SELECT column1, column2
FROM table_name
WHERE condition
ORDER BY column_name;
```

**Example:**

```sql
SELECT book_id, title, price
FROM BOOK
WHERE price > 500
ORDER BY price DESC;
```

**Explanation:**

- SELECT – Specifies the columns to retrieve.
- FROM – Specifies the table name.
- WHERE – Filters records based on a condition.
- ORDER BY – Sorts the retrieved records.
- ASC – Sorts in ascending order (default).
- DESC – Sorts in descending order.

### 6. Arithmetic Expressions

Arithmetic expressions are used to perform mathematical calculations on column values.

SQL supports the following arithmetic operators:

| Operator | Description |
|---|---|
| + | Addition |
| - | Subtraction |
| * | Multiplication |
| / | Division |

**Example:**

```sql
SELECT title, price,
price * 0.10 AS discount
FROM BOOK;
```

**Explanation:**

- price represents the original book price.
- 0.10 represents 10%.
- Multiplication calculates the 10% discount amount.
- AS discount assigns an alias to the calculated column.

**Important Note:**

This query only displays the calculated discount. It does not modify the original price stored in the database.

### 7. CASE Expression

The CASE expression is used to return different values based on specified conditions.

It works like an IF-ELSE statement in programming languages.

**Syntax:**

```sql
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    ELSE result
END
```

**Example:**

```sql
SELECT title, available_copies,
CASE
    WHEN available_copies > 0 THEN 'Available'
    ELSE 'Not Available'
END AS book_status
FROM BOOK;
```

**Explanation:**

- CASE checks the specified condition.
- WHEN checks whether available_copies is greater than zero.
- THEN returns 'Available' if the condition is true.
- ELSE returns 'Not Available' if the condition is false.
- END terminates the CASE expression.
- AS book_status assigns a name to the calculated column.

**Result:**

The query displays the availability status of each book without modifying the original table.

### 8. Substitution Variables in SQL*Plus

Substitution variables are used to accept values from users while executing SQL statements in SQL*Plus.

The ampersand (&) symbol is used to define a substitution variable.

**Example 1:**

```sql
SELECT book_id, title
FROM BOOK
WHERE category_id = &category_no;
```

When this statement executes, SQL*Plus prompts the user to enter a category number.

**Example 2:**

```sql
ACCEPT p_member NUMBER
PROMPT 'Enter member ID: '

SELECT issue_id, book_id, issue_date
FROM BOOK_ISSUE
WHERE member_id = &p_member;
```

**Explanation:**

- ACCEPT – Accepts input from the user.
- p_member – Name of the substitution variable.
- NUMBER – Specifies the expected input type.
- PROMPT – Displays a message to the user.
- &p_member – Substitutes the entered value into the SQL statement.

**Important Note:**

Substitution variables perform text replacement in SQL*Plus. They are different from bind variables.

### 9. Transaction Control

Transaction control commands are used to manage changes made to database tables.

The main transaction control commands are:

**1. COMMIT**

COMMIT permanently saves the changes made during the current transaction.

```sql
COMMIT;
```

**2. ROLLBACK**

ROLLBACK cancels uncommitted changes made during the current transaction.

```sql
ROLLBACK;
```

**3. SAVEPOINT**

SAVEPOINT creates a point within a transaction to which we can roll back later.

```sql
SAVEPOINT save_point1;
```

**Example:**

```sql
UPDATE BOOK
SET available_copies = available_copies - 1
WHERE book_id = 101;

SAVEPOINT after_update;

-- Check the affected data before deciding

COMMIT;
```

**Explanation:**

- UPDATE modifies the available book copies.
- SAVEPOINT creates a transaction checkpoint.
- COMMIT permanently saves the transaction.

