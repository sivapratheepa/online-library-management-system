
# Online Library Management System – Week 6

## Week 6 – Implementing SQL Operators and Joins

### 1. Introduction to SQL Operators

SQL operators are special symbols or keywords used to perform operations on database values and conditions.

They help retrieve specific records, compare values, combine conditions, perform calculations and combine the results of multiple queries.

In an Online Library Management System, SQL operators can be used to:

- Find books within a particular price range.
- Search for books beginning with a specific letter.
- Identify members who have not provided an email address.
- Retrieve books belonging to selected categories.
- Compare book issue and return records.
- Perform mathematical calculations on book prices.

**Types of SQL Operators:**

1. Arithmetic Operators
2. Comparison Operators
3. Logical Operators
4. Special Operators
5. Set Operators

#### 1.1 Arithmetic Operators

Arithmetic operators are used to perform mathematical calculations on numeric values.

| Operator | Name | Example | Result |
|---|---|---|---|
| + | Addition | 100 + 50 | 150 |
| - | Subtraction | 100 - 50 | 50 |
| * | Multiplication | 100 * 2 | 200 |
| / | Division | 100 / 2 | 50 |

**Example 1: Addition**

```sql
SELECT title, price, price + 50 AS increased_price
FROM BOOK;
```

Explanation:

- Displays the book title and original price.
- Adds 50 to the original price.
- Displays the calculated value as increased_price.
- Does not modify the original database value.

**Example 2: Subtraction**

```sql
SELECT title, price, price - 50 AS reduced_price
FROM BOOK;
```

This query calculates the book price after subtracting 50.

**Example 3: Multiplication**

```sql
SELECT title, price, price * 2 AS double_price
FROM BOOK;
```

This query displays twice the original book price.

**Example 4: Division**

```sql
SELECT title, price, price / 2 AS half_price
FROM BOOK;
```

This query displays half of the original book price.

#### 1.2 Comparison Operators

Comparison operators are used to compare two values.

They are commonly used in the WHERE clause to retrieve records that satisfy a particular condition.

| Operator | Meaning | Example |
|---|---|---|
| = | Equal to | price = 500 |
| <> | Not equal to | price <> 500 |
| > | Greater than | price > 500 |
| < | Less than | price < 500 |
| >= | Greater than or equal to | price >= 500 |
| <= | Less than or equal to | price <= 500 |

**Example 1: Equal to**

```sql
SELECT *
FROM BOOK
WHERE category_id = 1;
```

Displays books belonging to category 1.

**Example 2: Not equal to**

```sql
SELECT *
FROM BOOK
WHERE price <> 500;
```

Displays books whose price is not equal to 500.

**Example 3: Greater than**

```sql
SELECT *
FROM BOOK
WHERE price > 500;
```

Displays books costing more than 500.

**Example 4: Less than**

```sql
SELECT *
FROM BOOK
WHERE price < 300;
```

Displays books costing less than 300.

**Example 5: Greater than or equal to**

```sql
SELECT *
FROM BOOK
WHERE price >= 500;
```

Displays books costing 500 or more.

#### 1.3 Logical Operators

Logical operators are used to combine two or more conditions in a SQL statement.

The three main logical operators are AND, OR and NOT.

**A. AND Operator**

AND returns records only when all specified conditions are true.

Syntax:

```sql
SELECT column_name
FROM table_name
WHERE condition1 AND condition2;
```

Example:

```sql
SELECT title, price
FROM BOOK
WHERE price > 300 AND price < 800;
```

Explanation:

- The first condition checks whether the price is greater than 300.
- The second condition checks whether the price is less than 800.
- Both conditions must be true.

Result: Displays books priced between 300 and 800, excluding the boundary values.

**B. OR Operator**

OR returns records when at least one of the specified conditions is true.

Example:

```sql
SELECT title, category_id
FROM BOOK
WHERE category_id = 1 OR category_id = 2;
```

Explanation:

Displays books belonging to category 1 or category 2.

**C. NOT Operator**

NOT reverses the result of a condition.

Example:

```sql
SELECT title, price
FROM BOOK
WHERE NOT price > 500;
```

Explanation:

Displays books whose price is not greater than 500.

#### 1.4 Special Operators

Special operators are used to perform specific operations on database values.

The main special operators are:

- IN
- BETWEEN
- LIKE
- IS NULL
- IS NOT NULL

**A. IN Operator**

The IN operator checks whether a value matches any value in a specified list.

Syntax:

```sql
SELECT column_name
FROM table_name
WHERE column_name IN (value1, value2, value3);
```

Example:

```sql
SELECT title, category_id
FROM BOOK
WHERE category_id IN (1, 2, 3);
```

Explanation:

Displays books belonging to category IDs 1, 2 or 3.

**B. BETWEEN Operator**

The BETWEEN operator retrieves records within a specified range.

It includes both the starting and ending values.

Syntax:

```sql
SELECT column_name
FROM table_name
WHERE column_name BETWEEN value1 AND value2;
```

Example:

```sql
SELECT title, price
FROM BOOK
WHERE price BETWEEN 300 AND 800;
```

Explanation:

Displays books priced from 300 to 800, including both 300 and 800.

**C. LIKE Operator**

The LIKE operator is used to search for records that match a particular character pattern.

It is commonly used for searching book titles and member names.

Two important wildcard characters are:

| Wildcard | Meaning |
|---|---|
| % | Matches zero or more characters |
| _ | Matches exactly one character |

Examples:

**1. Find titles beginning with D**

```sql
SELECT title
FROM BOOK
WHERE title LIKE 'D%';
```

**2. Find titles ending with SQL**

```sql
SELECT title
FROM BOOK
WHERE title LIKE '%SQL';
```

**3. Find titles containing the word Database**

```sql
SELECT title
FROM BOOK
WHERE title LIKE '%Database%';
```

**4. Find titles having D as the first character and one character before the remaining text**

```sql
SELECT title
FROM BOOK
WHERE title LIKE 'D_B%';
```

The underscore represents exactly one character.

**D. IS NULL Operator**

NULL represents a missing or unknown value.

The IS NULL operator is used to find records containing NULL values.

Example:

```sql
SELECT member_id, member_name
FROM MEMBER
WHERE email IS NULL;
```

Displays members who have not provided an email address.

**E. IS NOT NULL Operator**

IS NOT NULL retrieves records that contain a value instead of NULL.

Example:

```sql
SELECT member_id, member_name, email
FROM MEMBER
WHERE email IS NOT NULL;
```

Displays members who have provided their email addresses.

**Important Notes:**

- Use IS NULL instead of = NULL.
- Use IS NOT NULL instead of <> NULL.
- BETWEEN includes both boundary values.
- LIKE uses % and _ as wildcard characters.

### 2. Introduction to SQL Joins

A SQL JOIN is used to retrieve data from two or more related tables.

In a relational database, information is stored in separate tables to avoid unnecessary duplication.

For example, an Online Library Management System contains separate tables:

1. BOOK – Stores book information.
2. MEMBER – Stores library member information.
3. CATEGORY – Stores book categories.
4. AUTHOR – Stores author information.
5. BOOK_ISSUE – Stores book issue transactions.
6. BOOK_RETURN – Stores book return transactions.

Sometimes, we need information from multiple tables.

For example, when a library administrator wants to know which member borrowed which book, information must be retrieved from MEMBER, BOOK_ISSUE and BOOK tables.

A JOIN combines the related information using common columns.

**Why Are Joins Needed?**

- To retrieve information from multiple tables.
- To generate meaningful reports.
- To avoid unnecessary data duplication.
- To display related records together.
- To identify relationships between tables.

**Types of SQL Joins:**

1. INNER JOIN
2. LEFT OUTER JOIN
3. RIGHT OUTER JOIN
4. FULL OUTER JOIN
5. SELF JOIN
6. NATURAL JOIN
7. CROSS JOIN

### 3. INNER JOIN

INNER JOIN retrieves records that have matching values in both tables.

If a record does not have a matching value in the related table, it will not appear in the result.

**Syntax:**

```sql
SELECT table1.column_name,
       table2.column_name
FROM table1
INNER JOIN table2
ON table1.common_column = table2.common_column;
```

**Example:**

```sql
SELECT i.issue_id,
       m.member_name,
       b.title,
       i.issue_date
FROM BOOK_ISSUE i
INNER JOIN MEMBER m
ON i.member_id = m.member_id
INNER JOIN BOOK b
ON i.book_id = b.book_id;
```

**Explanation:**

- BOOK_ISSUE stores issue transaction details.
- MEMBER stores member information.
- BOOK stores book information.
- The first JOIN connects issue records with members.
- The second JOIN connects issue records with books.
- The result displays the issue ID, member name, book title and issue date.

**Expected Result Structure:**

| ISSUE_ID | MEMBER_NAME | TITLE | ISSUE_DATE |
|---|---|---|---|
| 101 | Arun | Python Basics | 01-DEC-2026 |
| 102 | Priya | Database Systems | 02-DEC-2026 |
| 103 | Kumar | Java Programming | 03-DEC-2026 |

*Illustrative output only. Actual records depend on the sample data.*

**Uses of INNER JOIN:**

- Displaying borrowed book details.
- Finding members who have issued books.
- Preparing library transaction reports.
- Retrieving related information from multiple tables.

### 4. OUTER JOIN

An OUTER JOIN retrieves matching records along with certain non-matching records.

Unlike INNER JOIN, OUTER JOIN can display records even when a matching record does not exist in the related table.

There are three types:

1. LEFT OUTER JOIN
2. RIGHT OUTER JOIN
3. FULL OUTER JOIN

#### 4.1 LEFT OUTER JOIN

LEFT OUTER JOIN returns all records from the left table and matching records from the right table.

If there is no matching record in the right table, NULL values are displayed for its columns.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT OUTER JOIN table2
ON table1.common_column = table2.common_column;
```

**Example:**

```sql
SELECT m.member_id,
       m.member_name,
       i.issue_id
FROM MEMBER m
LEFT OUTER JOIN BOOK_ISSUE i
ON m.member_id = i.member_id;
```

**Explanation:**

- MEMBER is the left table.
- BOOK_ISSUE is the right table.
- All members are displayed.
- Members who have issued books display their issue IDs.
- Members who have not issued any books display NULL in the issue_id column.

**Uses:**

- Finding members who have never borrowed books.
- Displaying all registered library members.
- Preparing complete member reports.

#### 4.2 RIGHT OUTER JOIN

RIGHT OUTER JOIN returns all records from the right table and matching records from the left table.

If no matching record exists in the left table, NULL values are displayed for its columns.

**Example:**

```sql
SELECT m.member_name,
       i.issue_id,
       i.issue_date
FROM MEMBER m
RIGHT OUTER JOIN BOOK_ISSUE i
ON m.member_id = i.member_id;
```

**Explanation:**

- MEMBER is the left table.
- BOOK_ISSUE is the right table.
- All issue transactions are displayed.
- Matching member names are displayed.
- If no matching member exists, the member columns display NULL.

#### 4.3 FULL OUTER JOIN

FULL OUTER JOIN returns all matching and non-matching records from both tables.

When a matching record does not exist, the missing side displays NULL.

**Example:**

```sql
SELECT m.member_id,
       m.member_name,
       i.issue_id
FROM MEMBER m
FULL OUTER JOIN BOOK_ISSUE i
ON m.member_id = i.member_id;
```

**Explanation:**

- Displays all members.
- Displays all issue records.
- Displays matching records together.
- Displays unmatched records with NULL values.

**Difference Between Outer Joins:**

| Join Type | Result |
|---|---|
| LEFT OUTER JOIN | All rows from the left table |
| RIGHT OUTER JOIN | All rows from the right table |
| FULL OUTER JOIN | All rows from both tables |

### 5. SELF JOIN

A SELF JOIN is a type of join in which a table is joined with itself.

It is useful when we need to compare records within the same table.

In a self join, the same table is given two different aliases to identify the two instances.

**Syntax:**

```sql
SELECT A.column_name,
       B.column_name
FROM table_name A
JOIN table_name B
ON A.common_column = B.common_column;
```

**Example:**

```sql
SELECT b1.title AS book_one,
       b2.title AS book_two,
       b1.category_id
FROM BOOK b1
JOIN BOOK b2
ON b1.category_id = b2.category_id
AND b1.book_id < b2.book_id;
```

**Explanation:**

- BOOK b1 represents the first instance of the BOOK table.
- BOOK b2 represents the second instance.
- The query compares books belonging to the same category.
- The condition b1.book_id < b2.book_id prevents comparing a book with itself and avoids duplicate pairs.

**Expected Result Structure:**

| BOOK_ONE | BOOK_TWO | CATEGORY_ID |
|---|---|---|
| Python Basics | Java Programming | 1 |
| Database Systems | SQL Fundamentals | 2 |

*Illustrative output only.*

**Uses:**

- Comparing books in the same category.
- Finding related records within one table.
- Comparing employee and manager records in employee databases.
- Identifying relationships within a table.

### 6. NATURAL JOIN

NATURAL JOIN automatically joins two tables using all columns that have the same names and compatible data types.

The database identifies the common columns automatically, so an explicit ON condition is not required.

**Syntax:**

```sql
SELECT column_names
FROM table1
NATURAL JOIN table2;
```

**Example:**

```sql
SELECT category_id,
       category_name,
       title
FROM CATEGORY
NATURAL JOIN BOOK;
```

**Explanation:**

- CATEGORY contains category information.
- BOOK contains book information.
- Both tables share the category_id column.
- NATURAL JOIN automatically uses category_id as the joining column.
- The result displays category information with related book titles.

**Advantages:**

- Reduces the need to write explicit join conditions.
- Makes simple queries shorter.
- Automatically identifies common columns.

**Disadvantages:**

- Unexpected common columns may affect the join.
- The joining condition is less visible.
- Changes to table structures may change the query result.

**Important Note:**

NATURAL JOIN should be used carefully. An explicit JOIN with an ON condition is usually clearer and easier to maintain.

### 7. CROSS JOIN

CROSS JOIN returns the Cartesian product of two tables.

It combines every row from the first table with every row from the second table.

**Syntax:**

```sql
SELECT columns
FROM table1
CROSS JOIN table2;
```

**Example:**

```sql
SELECT c.category_name,
       a.author_name
FROM CATEGORY c
CROSS JOIN AUTHOR a;
```

**Explanation:**

- CATEGORY contains the category names.
- AUTHOR contains the author names.
- CROSS JOIN combines every category with every author.
- No matching condition is required.

**Example:**

If CATEGORY contains 3 records and AUTHOR contains 4 records:

Total rows = 3 × 4 = 12 rows.

**Expected Result Structure:**

| CATEGORY_NAME | AUTHOR_NAME |
|---|---|
| Computer Science | A. Kumar |
| Computer Science | R. Kumar |
| Computer Science | S. Priya |
| Computer Science | M. Raj |
| Database | A. Kumar |
| Database | R. Kumar |

*Only a sample of the possible combinations is shown.*

**Uses:**

- Generating combinations of records.
- Creating test data.
- Producing category-author combinations.
- Preparing combinations for reporting.

**Important Note:**

CROSS JOIN can generate a large number of records. Use it carefully when working with large tables.

### 8. SET OPERATORS

Set operators are used to combine the results of two or more SELECT statements.

They help compare records and retrieve common or different values from multiple queries.

Oracle provides the following set operators:

1. UNION
2. UNION ALL
3. INTERSECT
4. MINUS

**Important Rules for Set Operators:**

- Both SELECT statements must return the same number of columns.
- Corresponding columns must have compatible data types.
- Columns must appear in the same order.
- ORDER BY is generally written at the end of the complete compound query.

#### 8.1 UNION Operator

UNION combines the results of two SELECT statements and removes duplicate rows.

**Syntax:**

```sql
SELECT column_name FROM table1
UNION
SELECT column_name FROM table2;
```

**Example:**

```sql
SELECT member_id
FROM BOOK_ISSUE

UNION

SELECT member_id
FROM BOOK_RETURN;
```

**Explanation:**

- Retrieves member IDs from BOOK_ISSUE.
- Retrieves member IDs from BOOK_RETURN.
- Combines both results.
- Removes duplicate member IDs.

**Use:**

To identify all members who have either issued or returned books.

#### 8.2 UNION ALL Operator

UNION ALL combines the results of two SELECT statements without removing duplicates.

**Example:**

```sql
SELECT member_id
FROM BOOK_ISSUE

UNION ALL

SELECT member_id
FROM BOOK_RETURN;
```

**Explanation:**

Displays all member IDs from both tables, including duplicate values.

**Difference Between UNION and UNION ALL:**

| UNION | UNION ALL |
|---|---|
| Removes duplicate rows. | Keeps duplicate rows. |
| Returns distinct results. | Returns all results. |
| May require additional processing to remove duplicates. | Does not remove duplicates. |

#### 8.3 INTERSECT Operator

INTERSECT returns only the common records found in both SELECT statements.

**Example:**

```sql
SELECT member_id
FROM BOOK_ISSUE

INTERSECT

SELECT member_id
FROM BOOK_RETURN;
```

**Explanation:**

- Retrieves member IDs from BOOK_ISSUE.
- Retrieves member IDs from BOOK_RETURN.
- Displays only the member IDs found in both results.

**Use:**

To identify members who have both issued and returned books.

#### 8.4 MINUS Operator

MINUS returns records from the first SELECT statement that are not present in the second SELECT statement.

**Example:**

```sql
SELECT member_id
FROM BOOK_ISSUE

MINUS

SELECT member_id
FROM BOOK_RETURN;
```

**Explanation:**

- Retrieves member IDs from BOOK_ISSUE.
- Retrieves member IDs from BOOK_RETURN.
- Removes the IDs that appear in both results.
- Displays IDs that exist only in the first result.

**Use:**

To identify members who have issued books but do not appear in the return records.

**Comparison of Set Operators:**

| Operator | Purpose |
|---|---|
| UNION | Combines results and removes duplicates |
| UNION ALL | Combines results and retains duplicates |
| INTERSECT | Returns common records |
| MINUS | Returns records present only in the first query |

### 9. Practical SQL Queries for Online Library Management System

The following queries demonstrate how SQL operators and joins can be applied in real library operations.

**Query 1: Find books priced between 300 and 800.**

```sql
SELECT book_id, title, price
FROM BOOK
WHERE price BETWEEN 300 AND 800;
```

**Query 2: Find books belonging to categories 1, 2 and 3.**

```sql
SELECT title, category_id
FROM BOOK
WHERE category_id IN (1, 2, 3);
```

**Query 3: Find book titles beginning with the letter P.**

```sql
SELECT title
FROM BOOK
WHERE title LIKE 'P%';
```

**Query 4: Find members without email addresses.**

```sql
SELECT member_id, member_name
FROM MEMBER
WHERE email IS NULL;
```

**Query 5: Display member names and their borrowed book titles.**

```sql
SELECT m.member_name,
       b.title
FROM MEMBER m
INNER JOIN BOOK_ISSUE i
ON m.member_id = i.member_id
INNER JOIN BOOK b
ON i.book_id = b.book_id;
```

**Query 6: Display all members, including members who have not borrowed books.**

```sql
SELECT m.member_name,
       i.issue_id
FROM MEMBER m
LEFT OUTER JOIN BOOK_ISSUE i
ON m.member_id = i.member_id;
```

**Query 7: Display all book categories and authors in combinations.**

```sql
SELECT c.category_name,
       a.author_name
FROM CATEGORY c
CROSS JOIN AUTHOR a;
```

**Query 8: Find members who have issued and returned books.**

```sql
SELECT member_id
FROM BOOK_ISSUE

INTERSECT

SELECT member_id
FROM BOOK_RETURN;
```

**Query 9: Find members who have issued books but have no matching return records.**

```sql
SELECT member_id
FROM BOOK_ISSUE

MINUS

SELECT member_id
FROM BOOK_RETURN;
```

**Query 10: Display book titles and their category names.**

```sql
SELECT b.title,
       c.category_name
FROM BOOK b
INNER JOIN CATEGORY c
ON b.category_id = c.category_id;
```
