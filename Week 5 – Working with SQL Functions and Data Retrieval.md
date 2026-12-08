
# Online Library Management System – Week 5

## Week 5 – Working with SQL Functions and Data Retrieval

### 1. What is a SQL Function?

A SQL function is a predefined operation that accepts one or more input values and returns a result.

Oracle SQL provides built-in functions to perform calculations, manipulate text, work with dates, convert data types and perform group calculations.

**Types of SQL Functions:**

1. Number Functions
2. Character Functions
3. Date Functions
4. Conversion Functions
5. Aggregate Functions

### 2. Number Functions

Number functions are used to perform mathematical calculations on numeric values.

**Common Number Functions:**

| Function | Purpose | Example | Result |
|---|---|---|---|
| ROUND(n, d) | Rounds a number | ROUND(125.678, 2) | 125.68 |
| TRUNC(n, d) | Truncates decimal places | TRUNC(125.678, 2) | 125.67 |
| MOD(m, n) | Returns remainder | MOD(17, 5) | 2 |
| ABS(n) | Returns absolute value | ABS(-25) | 25 |

**Example:**

```sql
SELECT book_id,
       price,
       ROUND(price, 0) AS rounded_price,
       MOD(book_id, 2) AS remainder
FROM BOOK;
```

**Explanation:**

- ROUND(price, 0) – Rounds the book price to the nearest whole number.
- MOD(book_id, 2) – Returns the remainder when the book ID is divided by 2.
- AS rounded_price – Assigns an alias to the calculated column.
- AS remainder – Assigns a name to the remainder column.

**Uses:**

- Calculating rounded prices.
- Finding even and odd numbers.
- Performing mathematical operations.
- Handling decimal values.

### 3. Character Functions

Character functions are used to manipulate character or string data.

They help convert text into uppercase or lowercase, extract characters, find string positions and remove unwanted spaces.

**Common Character Functions:**

| Function | Purpose | Example | Result |
|---|---|---|---|
| UPPER(text) | Converts to uppercase | UPPER('oracle') | ORACLE |
| LOWER(text) | Converts to lowercase | LOWER('SQL') | sql |
| INITCAP(text) | Capitalizes the first letter of each word | INITCAP('online library') | Online Library |
| LENGTH(text) | Returns character count | LENGTH('BOOK') | 4 |
| SUBSTR(text, start, length) | Extracts part of a string | SUBSTR('DATABASE', 1, 4) | DATA |
| INSTR(text, search) | Finds the position of a character or substring | INSTR('ORACLE', 'A') | 3 |
| TRIM(text) | Removes leading and trailing spaces | TRIM(' SQL ') | SQL |

**Example:**

```sql
SELECT member_id,
       UPPER(member_name) AS member_name_upper,
       LENGTH(member_name) AS name_length
FROM MEMBER;
```

**Explanation:**

- UPPER(member_name) – Converts member names into uppercase.
- LENGTH(member_name) – Calculates the number of characters in each member name.
- AS member_name_upper – Gives a name to the uppercase result.
- AS name_length – Gives a name to the character count.

**Other Examples:**

```sql
SELECT UPPER('oracle') FROM DUAL;

SELECT LOWER('SQL') FROM DUAL;

SELECT INITCAP('online library') FROM DUAL;

SELECT LENGTH('BOOK') FROM DUAL;

SELECT SUBSTR('DATABASE', 1, 4) FROM DUAL;

SELECT INSTR('ORACLE', 'A') FROM DUAL;

SELECT TRIM(' SQL ') FROM DUAL;
```

**Uses:**

- Formatting member names.
- Searching for specific text.
- Extracting parts of book titles.
- Counting characters.
- Removing unnecessary spaces.

### 4. Date Functions

Date functions are used to perform operations on date values.

Oracle provides date functions to retrieve the current date, add months, calculate differences between dates and find specific days.

**Common Date Functions:**

| Function | Purpose |
|---|---|
| SYSDATE | Returns the current database server date and time |
| ADD_MONTHS(date, n) | Adds a specified number of months to a date |
| MONTHS_BETWEEN(d1, d2) | Calculates the difference between two dates in months |
| LAST_DAY(date) | Returns the last day of the month |
| NEXT_DAY(date, 'MONDAY') | Returns the next specified weekday |

**Example:**

```sql
SELECT member_id,
       member_name,
       join_date,
       ADD_MONTHS(join_date, 12) AS renewal_date
FROM MEMBER;
```

**Explanation:**

- member_id – Displays the member identification number.
- member_name – Displays the member name.
- join_date – Displays the date the member joined the library.
- ADD_MONTHS(join_date, 12) – Adds 12 months to the joining date.
- AS renewal_date – Displays the calculated date with the column name renewal_date.

**Other Examples:**

```sql
SELECT SYSDATE FROM DUAL;

SELECT ADD_MONTHS(SYSDATE, 1) FROM DUAL;

SELECT MONTHS_BETWEEN(SYSDATE, DATE '2025-01-01')
FROM DUAL;

SELECT LAST_DAY(SYSDATE) FROM DUAL;

SELECT NEXT_DAY(SYSDATE, 'MONDAY') FROM DUAL;
```

**Uses:**

- Calculating membership renewal dates.
- Finding the current date.
- Calculating membership duration.
- Finding the last day of a month.
- Identifying upcoming weekdays.

### 5. Conversion Functions

Conversion functions are used to convert data from one data type into another.

Oracle provides three important conversion functions:

**1. TO_CHAR()**

TO_CHAR converts a number or date value into character format.

**Syntax:**

```sql
TO_CHAR(value, format);
```

**Example:**

```sql
SELECT TO_CHAR(SYSDATE, 'DD-MON-YYYY') AS today
FROM DUAL;
```

**Explanation:**

It converts the current date into a readable character format.

**2. TO_DATE()**

TO_DATE converts character data into a DATE value using a specified format model.

**Syntax:**

```sql
TO_DATE(character_value, format);
```

**Example:**

```sql
SELECT TO_DATE('31-DEC-2026', 'DD-MON-YYYY') AS sample_date
FROM DUAL;
```

**Explanation:**

It converts the character value into an Oracle DATE value.

**3. TO_NUMBER()**

TO_NUMBER converts character data into a numeric value.

**Syntax:**

```sql
TO_NUMBER(character_value);
```

**Example:**

```sql
SELECT TO_NUMBER('1250') + 50 AS total
FROM DUAL;
```

**Explanation:**

- '1250' is initially a character value.
- TO_NUMBER converts it into a numeric value.
- 50 is added to the converted number.
- The result is 1300.

**Difference Between Conversion Functions:**

| Function | Conversion |
|---|---|
| TO_CHAR() | Number or Date → Character |
| TO_DATE() | Character → Date |
| TO_NUMBER() | Character → Number |

**Uses:**

- Formatting dates for display.
- Converting text into numeric values.
- Handling date values in queries.
- Performing calculations after conversion.

### 6. Aggregate (Group) Functions

Aggregate functions perform calculations on a group of rows and return a single result for the group.

They are useful for calculating the total number of books, average price and highest or lowest book price.

**Common Aggregate Functions:**

| Function | Purpose |
|---|---|
| COUNT(*) | Counts the total number of rows |
| SUM(column) | Calculates the sum of numeric values |
| AVG(column) | Calculates the average value |
| MIN(column) | Finds the minimum value |
| MAX(column) | Finds the maximum value |

**Example:**

```sql
SELECT COUNT(*) AS total_books,
       AVG(price) AS average_price,
       MIN(price) AS lowest_price,
       MAX(price) AS highest_price
FROM BOOK;
```

**Explanation:**

- COUNT(*) – Counts all rows in the BOOK table.
- AVG(price) – Calculates the average book price.
- MIN(price) – Finds the lowest book price.
- MAX(price) – Finds the highest book price.
- AS – Assigns meaningful names to the output columns.

**Example Using SUM():**

```sql
SELECT SUM(price) AS total_price
FROM BOOK;
```

This query calculates the total price of all books.

**Uses:**

- Counting library books.
- Calculating total book prices.
- Finding average prices.
- Identifying the cheapest book.
- Identifying the most expensive book.

### 7. GROUP BY and HAVING

GROUP BY and HAVING are used to organize and filter grouped records.

**GROUP BY Clause:**

GROUP BY is used to arrange rows into groups based on one or more columns.

Aggregate functions can then perform calculations for each group.

**Syntax:**

```sql
SELECT column_name, aggregate_function(column_name)
FROM table_name
GROUP BY column_name;
```

**Example:**

```sql
SELECT category_id,
       COUNT(*) AS book_count
FROM BOOK
GROUP BY category_id;
```

**Explanation:**

- SELECT category_id – Displays the category ID.
- COUNT(*) – Counts the number of books.
- FROM BOOK – Retrieves records from the BOOK table.
- GROUP BY category_id – Groups books belonging to the same category.

**HAVING Clause:**

HAVING is used to filter groups based on aggregate conditions.

**Syntax:**

```sql
SELECT column_name, aggregate_function(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Example:**

```sql
SELECT category_id,
       COUNT(*) AS book_count
FROM BOOK
GROUP BY category_id
HAVING COUNT(*) > 1
ORDER BY category_id;
```

**Explanation:**

- GROUP BY category_id – Creates groups based on category IDs.
- COUNT(*) – Counts books in each category.
- HAVING COUNT(*) > 1 – Displays only categories containing more than one book.
- ORDER BY category_id – Sorts the results by category ID.

**Difference Between WHERE and HAVING:**

| WHERE | HAVING |
|---|---|
| Filters individual rows. | Filters groups of rows. |
| Applied before GROUP BY. | Applied after GROUP BY. |
| Generally used with normal conditions. | Commonly used with aggregate conditions. |
| Cannot directly filter using aggregate functions in the same query block. | Can filter using aggregate functions. |

**Example Using WHERE and HAVING Together:**

```sql
SELECT category_id,
       COUNT(*) AS book_count
FROM BOOK
WHERE price > 200
GROUP BY category_id
HAVING COUNT(*) > 1;
```

This query first selects books costing more than 200, groups them by category and displays only categories containing more than one qualifying book.

