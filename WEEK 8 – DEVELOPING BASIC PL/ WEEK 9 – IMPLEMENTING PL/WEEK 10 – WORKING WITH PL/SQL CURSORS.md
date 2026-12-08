
# ONLINE LIBRARY MANAGEMENT SYSTEM
# WEEK 10 – WORKING WITH PL/SQL CURSORS

## 1. Introduction

A cursor is an important concept in Oracle PL/SQL. It is used to process the records returned by an SQL statement.

When an SQL query retrieves multiple rows from a database table, a cursor allows PL/SQL to process those rows one by one.

For example, an Online Library Management System may contain hundreds of book records. If the application needs to display the details of every book, a cursor can retrieve and process each book record individually.

Cursors are useful for:

- Retrieving multiple book records.
- Displaying member information.
- Checking book availability.
- Updating book quantities.
- Processing library transactions.
- Generating reports.
- Performing operations on selected records.

### 1.1 Learning Objectives

After completing this week, students will be able to:

1. Understand the meaning and purpose of cursors.
2. Identify different types of cursors.
3. Understand implicit cursors and their attributes.
4. Declare and use explicit cursors.
5. Perform OPEN, FETCH, and CLOSE operations.
6. Use cursor attributes to check records.
7. Implement cursor FOR loops.
8. Create parameterized cursors.
9. Understand cursor variables using REF CURSOR.
10. Lock database records using SELECT FOR UPDATE.
11. Update or delete records using WHERE CURRENT OF.
12. Develop cursor-based programs for library management.

## 2. What Is a Cursor?

A cursor is a pointer to the context area associated with an SQL statement.

In simple words, a cursor helps a PL/SQL program access and process the rows returned by an SQL query.

When a query retrieves multiple records, the cursor allows the program to access one record at a time.

### 2.1 Real-Time Example

Consider the following BOOK table:

| BOOK_ID | TITLE | AVAILABLE_COPIES |
|---|---|---:|
| 201 | Database Systems | 5 |
| 202 | Learning Oracle SQL | 3 |
| 203 | Python Basics | 4 |
| 204 | Java Programming | 2 |

Suppose the library administrator wants to display all book details.

The SQL statement is:

```sql
SELECT * FROM BOOK;
```

This query returns multiple records.

A cursor can process these records one by one:

1. Retrieve the first book.
2. Display its details.
3. Retrieve the second book.
4. Display its details.
5. Continue until all records are processed.

Thus, a cursor makes row-by-row processing possible in PL/SQL.

## 3. Types of Cursors

Oracle PL/SQL mainly uses two types of cursors:

1. Implicit cursor.
2. Explicit cursor.

Cursor variables, commonly implemented using REF CURSOR, provide another way to work with query result sets.

### 3.1 Implicit Cursor

An implicit cursor is automatically created and managed by Oracle whenever certain SQL statements are executed.

The programmer does not need to declare, open, fetch, or close an implicit cursor.

It is commonly used with:

- INSERT
- UPDATE
- DELETE
- SELECT INTO

### 3.2 Explicit Cursor

An explicit cursor is declared and controlled by the programmer.

It is mainly used when a SELECT statement returns multiple records that need to be processed individually.

The programmer controls the following operations:

1. DECLARE
2. OPEN
3. FETCH
4. CLOSE

### 3.3 Difference Between Implicit and Explicit Cursors

| Implicit Cursor | Explicit Cursor |
|---|---|
| Created automatically by Oracle. | Declared by the programmer. |
| Used for individual SQL statements. | Used for processing query result sets. |
| Programmer does not manage OPEN and CLOSE. | Programmer can manage OPEN and CLOSE manually. |
| Commonly used with INSERT, UPDATE, DELETE, and SELECT INTO. | Commonly used with SELECT statements returning multiple rows. |
| Requires less coding. | Requires more programming control. |

## 4. Preparing the Sample BOOK Table

The following examples use a simplified BOOK table for cursor demonstrations.

### 4.1 Creating the Table

```sql
CREATE TABLE BOOK (
    BOOK_ID NUMBER PRIMARY KEY,
    TITLE VARCHAR2(100),
    AVAILABLE_COPIES NUMBER
);
```

### 4.2 Inserting Sample Records

```sql
INSERT INTO BOOK VALUES
(201, 'Database Systems', 5);

INSERT INTO BOOK VALUES
(202, 'Learning Oracle SQL', 3);

INSERT INTO BOOK VALUES
(203, 'Python Basics', 4);

INSERT INTO BOOK VALUES
(204, 'Java Programming', 2);

COMMIT;
```

**Important:** If the BOOK table already exists, do not create it again. If these records are already present, do not insert the same primary key values again.

### 4.3 Displaying the Records

```sql
SELECT * FROM BOOK ORDER BY BOOK_ID;
```

Expected result:

| BOOK_ID | TITLE | AVAILABLE_COPIES |
|---|---|---:|
| 201 | Database Systems | 5 |
| 202 | Learning Oracle SQL | 3 |
| 203 | Python Basics | 4 |
| 204 | Java Programming | 2 |

Before executing PL/SQL programs in SQL*Plus, enable output:

```sql
SET SERVEROUTPUT ON;
```

## 5. Implicit Cursors

An implicit cursor is automatically created by Oracle when an SQL statement is executed.

It is useful for checking the result of SQL operations without manually declaring a cursor.

For example, when a program updates the available copies of a book, an implicit cursor can determine how many rows were updated.

### 5.1 Implicit Cursor Attributes

Oracle provides four important implicit cursor attributes.

| Attribute | Description |
|---|---|
| SQL%FOUND | Returns TRUE if the SQL statement affected or returned at least one row. |
| SQL%NOTFOUND | Returns TRUE if the SQL statement did not affect or return any row. |
| SQL%ROWCOUNT | Returns the number of rows affected or returned. |
| SQL%ISOPEN | Checks whether the implicit cursor is open. It is FALSE after the SQL statement finishes. |

### 5.2 SQL%FOUND

SQL%FOUND checks whether the most recent relevant SQL statement affected or returned at least one row.

**Example Program:**

```sql
SET SERVEROUTPUT ON;

BEGIN
    UPDATE BOOK
    SET AVAILABLE_COPIES = AVAILABLE_COPIES + 1
    WHERE BOOK_ID = 201;

    IF SQL%FOUND THEN
        DBMS_OUTPUT.PUT_LINE(
            'Book stock updated successfully.'
        );
    ELSE
        DBMS_OUTPUT.PUT_LINE(
            'Book not found.'
        );
    END IF;
END;
/
```

**Expected Output:**

```text
Book stock updated successfully.
```

**Explanation:**

- The UPDATE statement searches for book ID 201.
- If the record exists, its available copies increase by one.
- SQL%FOUND checks whether any row was affected.
- If a row was updated, the success message is displayed.

### 5.3 SQL%NOTFOUND

SQL%NOTFOUND checks whether the SQL statement did not affect or return any records.

**Example Program:**

```sql
SET SERVEROUTPUT ON;

BEGIN
    UPDATE BOOK
    SET AVAILABLE_COPIES = AVAILABLE_COPIES + 1
    WHERE BOOK_ID = 999;

    IF SQL%NOTFOUND THEN
        DBMS_OUTPUT.PUT_LINE(
            'No matching book was found.'
        );
    END IF;
END;
/
```

**Expected Output:**

```text
No matching book was found.
```

**Explanation:**

- The program searches for book ID 999.
- If no such record exists, no row is updated.
- SQL%NOTFOUND becomes TRUE.
- The message is displayed.

### 5.4 SQL%ROWCOUNT

SQL%ROWCOUNT returns the number of rows affected by the most recent relevant SQL statement.

**Example Program:**

```sql
SET SERVEROUTPUT ON;

BEGIN
    UPDATE BOOK
    SET AVAILABLE_COPIES = AVAILABLE_COPIES + 1
    WHERE AVAILABLE_COPIES < 5;

    DBMS_OUTPUT.PUT_LINE(
        'Total Rows Updated: ' || SQL%ROWCOUNT
    );
END;
/
```

**Expected Output with the original sample data:**

```text
Total Rows Updated: 3
```

**Explanation:**

The original records with available copies 3, 4, and 2 satisfy the condition. Therefore, three rows are updated.

### 5.5 SQL%ISOPEN

SQL%ISOPEN checks whether an implicit cursor is open.

An implicit cursor is automatically managed by Oracle, so SQL%ISOPEN is FALSE after the SQL statement has finished.

**Example Program:**

```sql
SET SERVEROUTPUT ON;

BEGIN
    UPDATE BOOK
    SET AVAILABLE_COPIES = AVAILABLE_COPIES
    WHERE BOOK_ID = 201;

    IF SQL%ISOPEN THEN
        DBMS_OUTPUT.PUT_LINE('Cursor is Open');
    ELSE
        DBMS_OUTPUT.PUT_LINE('Cursor is Closed');
    END IF;
END;
/
```

**Expected Output:**

```text
Cursor is Closed
```

**Important:** Check implicit cursor attributes immediately after the SQL statement you want to examine. Another SQL statement can replace the previous implicit cursor information.

## 6. Explicit Cursors

An explicit cursor is declared by the programmer to process multiple rows returned by an SQL query.

Unlike an implicit cursor, an explicit cursor provides more control over the retrieval of records.

It is particularly useful for displaying or modifying multiple records one by one.

### 6.1 Four Steps of an Explicit Cursor

An explicit cursor involves four important operations.

**1. DECLARE**

The cursor is declared with a SELECT statement.

**2. OPEN**

The OPEN statement executes the query and makes its result set available for fetching.

**3. FETCH**

The FETCH statement retrieves one row from the cursor and stores the selected values in variables.

**4. CLOSE**

The CLOSE statement closes the cursor and releases its resources.

### 6.2 General Syntax

```sql
DECLARE
    CURSOR cursor_name IS
        SELECT column1, column2
        FROM table_name;

BEGIN
    OPEN cursor_name;

    FETCH cursor_name
    INTO variable1, variable2;

    CLOSE cursor_name;
END;
/
```

### 6.3 Example: Display All Book Records

```sql
SET SERVEROUTPUT ON;

DECLARE
    CURSOR BOOK_CUR IS
        SELECT BOOK_ID, TITLE, AVAILABLE_COPIES
        FROM BOOK
        ORDER BY BOOK_ID;

    V_ID BOOK.BOOK_ID%TYPE;
    V_TITLE BOOK.TITLE%TYPE;
    V_COPIES BOOK.AVAILABLE_COPIES%TYPE;

BEGIN
    OPEN BOOK_CUR;

    LOOP
        FETCH BOOK_CUR
        INTO V_ID, V_TITLE, V_COPIES;

        EXIT WHEN BOOK_CUR%NOTFOUND;

        DBMS_OUTPUT.PUT_LINE(
            V_ID || ' - ' ||
            V_TITLE || ' - Available: ' ||
            V_COPIES
        );
    END LOOP;

    CLOSE BOOK_CUR;
END;
/
```

**Expected Output:**

The values below assume the original sample data has not been changed.

```text
201 - Database Systems - Available: 5
202 - Learning Oracle SQL - Available: 3
203 - Python Basics - Available: 4
204 - Java Programming - Available: 2
```

### Explanation

1. BOOK_CUR is declared to retrieve book details.
2. OPEN BOOK_CUR executes the SELECT statement.
3. FETCH retrieves one record at a time.
4. BOOK_CUR%NOTFOUND checks whether another record is available.
5. DBMS_OUTPUT.PUT_LINE displays the retrieved values.
6. CLOSE BOOK_CUR closes the cursor.

### 6.4 Why Is a LOOP Used?

A single FETCH statement retrieves only one record.

If the query returns four records, the program must fetch four times.

A LOOP is used to repeat the FETCH operation until all records are processed.

The condition:

```sql
EXIT WHEN BOOK_CUR%NOTFOUND;
```

stops the loop when no more records are available.

## 7. Explicit Cursor Attributes

Oracle provides four attributes for explicit cursors.

| Attribute | Purpose |
|---|---|
| cursor_name%FOUND | TRUE if the last FETCH returned a row. |
| cursor_name%NOTFOUND | TRUE if the last FETCH did not return a row. |
| cursor_name%ROWCOUNT | Number of rows fetched so far. |
| cursor_name%ISOPEN | TRUE if the cursor is currently open. |

### 7.1 Example: Using Cursor Attributes

```sql
SET SERVEROUTPUT ON;

DECLARE
    CURSOR BOOK_CUR IS
        SELECT BOOK_ID, TITLE
        FROM BOOK
        ORDER BY BOOK_ID;

    V_ID BOOK.BOOK_ID%TYPE;
    V_TITLE BOOK.TITLE%TYPE;

BEGIN
    OPEN BOOK_CUR;

    LOOP
        FETCH BOOK_CUR INTO V_ID, V_TITLE;

        EXIT WHEN BOOK_CUR%NOTFOUND;

        DBMS_OUTPUT.PUT_LINE(
            V_ID || ' - ' || V_TITLE
        );
    END LOOP;

    DBMS_OUTPUT.PUT_LINE(
        'Total Rows Fetched: ' || BOOK_CUR%ROWCOUNT
    );

    CLOSE BOOK_CUR;
END;
/
```

**Expected Output:**

```text
201 - Database Systems
202 - Learning Oracle SQL
203 - Python Basics
204 - Java Programming
Total Rows Fetched: 4
```

### 7.2 Importance of Cursor Attributes

- %FOUND identifies successful retrieval.
- %NOTFOUND identifies the end of the result set.
- %ROWCOUNT tracks the number of fetched rows.
- %ISOPEN checks the current cursor status.

## 8. Cursor FOR Loops

A cursor FOR loop is a simplified method of processing records using a cursor.

It automatically performs the following operations:

- Opens the cursor.
- Fetches records one by one.
- Repeats until all records are processed.
- Closes the cursor automatically.

Therefore, the programmer does not need to write OPEN, FETCH, and CLOSE statements manually.

### 8.1 Syntax

```sql
FOR record_name IN cursor_name LOOP
    statements;
END LOOP;
```

### 8.2 Example: Display All Book Details

```sql
SET SERVEROUTPUT ON;

DECLARE
    CURSOR BOOK_CUR IS
        SELECT BOOK_ID, TITLE, AVAILABLE_COPIES
        FROM BOOK
        ORDER BY BOOK_ID;

BEGIN
    FOR BOOK_REC IN BOOK_CUR LOOP

        DBMS_OUTPUT.PUT_LINE(
            BOOK_REC.BOOK_ID || ' - ' ||
            BOOK_REC.TITLE || ' - ' ||
            BOOK_REC.AVAILABLE_COPIES
        );

    END LOOP;
END;
/
```

**Expected Output:**

```text
201 - Database Systems - 5
202 - Learning Oracle SQL - 3
203 - Python Basics - 4
204 - Java Programming - 2
```

### Explanation

- BOOK_CUR is the declared cursor.
- BOOK_REC is the record variable automatically created for the cursor FOR loop.
- Each iteration stores the current row in BOOK_REC.
- The program displays the selected columns.
- Oracle automatically closes the cursor after the loop finishes.

### 8.3 Cursor FOR Loop Without Declaring a Cursor Separately

A cursor FOR loop can directly contain a SELECT statement.

This is useful for short queries that do not need to be reused.

**Example:**

```sql
SET SERVEROUTPUT ON;

BEGIN
    FOR BOOK_REC IN (
        SELECT BOOK_ID, TITLE
        FROM BOOK
        ORDER BY BOOK_ID
    ) LOOP

        DBMS_OUTPUT.PUT_LINE(
            BOOK_REC.BOOK_ID || ' - ' ||
            BOOK_REC.TITLE
        );

    END LOOP;
END;
/
```

**Expected Output:**

```text
201 - Database Systems
202 - Learning Oracle SQL
203 - Python Basics
204 - Java Programming
```

## 9. Parameterized Cursors

A parameterized cursor is an explicit cursor that accepts one or more values when it is opened.

These parameters are used to filter the records returned by the SELECT statement.

The same cursor can be reused with different parameter values.

### 9.1 Syntax

```sql
CURSOR cursor_name(parameter_name datatype) IS
    SELECT columns
    FROM table_name
    WHERE column_name = parameter_name;
```

### 9.2 Example: Display Books Based on Available Copies

```sql
SET SERVEROUTPUT ON;

DECLARE
    CURSOR BOOK_CUR(P_MIN_COPIES NUMBER) IS
        SELECT BOOK_ID, TITLE, AVAILABLE_COPIES
        FROM BOOK
        WHERE AVAILABLE_COPIES >= P_MIN_COPIES
        ORDER BY BOOK_ID;

BEGIN
    DBMS_OUTPUT.PUT_LINE(
        'Books with at least 3 available copies:'
    );

    FOR BOOK_REC IN BOOK_CUR(3) LOOP

        DBMS_OUTPUT.PUT_LINE(
            BOOK_REC.BOOK_ID || ' - ' ||
            BOOK_REC.TITLE || ' - ' ||
            BOOK_REC.AVAILABLE_COPIES
        );

    END LOOP;
END;
/
```

**Expected Output with the original sample data:**

```text
Books with at least 3 available copies:
201 - Database Systems - 5
202 - Learning Oracle SQL - 3
203 - Python Basics - 4
```

### Explanation

- P_MIN_COPIES is the cursor parameter.
- The value 3 is passed when the cursor is used.
- The SELECT statement retrieves books having at least three available copies.
- The cursor FOR loop displays the matching records.

### 9.3 Reusing a Parameterized Cursor

The same cursor can be used with different parameter values.

**Example:**

```sql
SET SERVEROUTPUT ON;

DECLARE
    CURSOR BOOK_CUR(P_MIN_COPIES NUMBER) IS
        SELECT BOOK_ID, TITLE, AVAILABLE_COPIES
        FROM BOOK
        WHERE AVAILABLE_COPIES >= P_MIN_COPIES
        ORDER BY BOOK_ID;

BEGIN
    DBMS_OUTPUT.PUT_LINE('Minimum Stock: 2');

    FOR BOOK_REC IN BOOK_CUR(2) LOOP
        DBMS_OUTPUT.PUT_LINE(BOOK_REC.TITLE);
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('Minimum Stock: 4');

    FOR BOOK_REC IN BOOK_CUR(4) LOOP
        DBMS_OUTPUT.PUT_LINE(BOOK_REC.TITLE);
    END LOOP;
END;
/
```

**Expected Output with the original sample data:**

```text
Minimum Stock: 2
Database Systems
Learning Oracle SQL
Python Basics
Java Programming

Minimum Stock: 4
Database Systems
Python Basics
```

### 9.4 Advantages of Parameterized Cursors

1. The same cursor can be reused.
2. Different values can be passed to the cursor.
3. Unnecessary duplicate cursor declarations are avoided.
4. Queries can retrieve filtered records.
5. Programs become more flexible and maintainable.

## 10. Cursor Variables (REF CURSOR)

A cursor variable is a variable that refers to a query result set.

Unlike a normal explicit cursor, a cursor variable can be opened for different queries during program execution.

Oracle provides REF CURSOR types for declaring cursor variables.

`SYS_REFCURSOR` is a predefined weak REF CURSOR type.

### 10.1 Syntax

```sql
DECLARE
    cursor_variable SYS_REFCURSOR;
BEGIN
    OPEN cursor_variable FOR
        SELECT columns
        FROM table_name;

    -- Fetch records

    CLOSE cursor_variable;
END;
/
```

### 10.2 Example: Retrieve Book Details Using SYS_REFCURSOR

```sql
SET SERVEROUTPUT ON;

DECLARE
    BOOK_CV SYS_REFCURSOR;

    V_ID BOOK.BOOK_ID%TYPE;
    V_TITLE BOOK.TITLE%TYPE;

BEGIN
    OPEN BOOK_CV FOR
        SELECT BOOK_ID, TITLE
        FROM BOOK
        ORDER BY BOOK_ID;

    LOOP
        FETCH BOOK_CV INTO V_ID, V_TITLE;

        EXIT WHEN BOOK_CV%NOTFOUND;

        DBMS_OUTPUT.PUT_LINE(
            V_ID || ' - ' || V_TITLE
        );
    END LOOP;

    CLOSE BOOK_CV;
END;
/
```

**Expected Output:**

```text
201 - Database Systems
202 - Learning Oracle SQL
203 - Python Basics
204 - Java Programming
```

### 10.3 Explanation

- BOOK_CV is a cursor variable.
- SYS_REFCURSOR defines its cursor type.
- OPEN FOR executes the SELECT statement.
- FETCH retrieves records one by one.
- %NOTFOUND checks whether more records are available.
- CLOSE releases the cursor resources.

### 10.4 Advantages of REF CURSOR

- Can refer to different query result sets.
- Supports dynamic query processing.
- Useful when passing result sets between PL/SQL program units.
- Provides flexibility in database application development.

**Important:** The number and data types of variables used in FETCH must match the selected columns in the query.

## 11. SELECT FOR UPDATE

SELECT FOR UPDATE is used to retrieve records and lock the selected rows for modification.

When a row is locked, another transaction cannot modify that row until the current transaction ends.

This is useful when a program selects a record and then updates or deletes the same record.

### 11.1 Syntax

```sql
SELECT columns
FROM table_name
WHERE condition
FOR UPDATE;
```

### 11.2 Example: Lock and Update a Book Record

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_COPIES BOOK.AVAILABLE_COPIES%TYPE;

BEGIN
    SELECT AVAILABLE_COPIES
    INTO V_COPIES
    FROM BOOK
    WHERE BOOK_ID = 201
    FOR UPDATE;

    DBMS_OUTPUT.PUT_LINE(
        'Current Available Copies: ' || V_COPIES
    );

    IF V_COPIES > 0 THEN

        UPDATE BOOK
        SET AVAILABLE_COPIES = AVAILABLE_COPIES - 1
        WHERE BOOK_ID = 201;

        DBMS_OUTPUT.PUT_LINE(
            'Book issued successfully.'
        );

    ELSE
        DBMS_OUTPUT.PUT_LINE(
            'Book is not available.'
        );
    END IF;

    COMMIT;

END;
/
```

**Expected Output if book 201 initially has five available copies:**

```text
Current Available Copies: 5
Book issued successfully.
```

After execution, the available copies become four.

### 11.3 Explanation

1. The SELECT statement retrieves the available copies of book 201.
2. FOR UPDATE locks the selected row.
3. The IF condition checks whether copies are available.
4. If copies are available, the UPDATE statement reduces the quantity by one.
5. COMMIT saves the changes and releases the row lock.

### 11.4 Advantages of SELECT FOR UPDATE

- Prevents conflicting modifications to selected rows.
- Helps protect records during important transactions.
- Supports safer update and delete operations.
- Useful in book issuing and stock management.

**Important:** A row lock remains until COMMIT or ROLLBACK. Keep transactions short and commit or roll back appropriately.

## 12. WHERE CURRENT OF

WHERE CURRENT OF is used with an explicit cursor declared with FOR UPDATE.

It identifies the current row fetched by the cursor.

It allows a program to update or delete the current cursor row without writing the primary-key condition again.

### 12.1 Syntax

```sql
UPDATE table_name
SET column_name = value
WHERE CURRENT OF cursor_name;
```

For deleting the current row:

```sql
DELETE FROM table_name
WHERE CURRENT OF cursor_name;
```

### 12.2 Example: Update Available Copies of Books

The following program selects books with more than three available copies and reduces their stock by one.

```sql
SET SERVEROUTPUT ON;

DECLARE
    CURSOR BOOK_CUR IS
        SELECT BOOK_ID, TITLE, AVAILABLE_COPIES
        FROM BOOK
        WHERE AVAILABLE_COPIES > 3
        FOR UPDATE;

BEGIN
    FOR BOOK_REC IN BOOK_CUR LOOP

        UPDATE BOOK
        SET AVAILABLE_COPIES = AVAILABLE_COPIES - 1
        WHERE CURRENT OF BOOK_CUR;

        DBMS_OUTPUT.PUT_LINE(
            'Updated Book: ' || BOOK_REC.TITLE
        );

    END LOOP;

    COMMIT;

END;
/
```

**Expected Output with the original sample data:**

```text
Updated Book: Database Systems
Updated Book: Python Basics
```

### Explanation

1. BOOK_CUR selects books having more than three available copies.
2. FOR UPDATE locks the selected records.
3. The cursor FOR loop processes each selected book.
4. WHERE CURRENT OF identifies the current record.
5. The UPDATE statement decreases its available copies by one.
6. COMMIT saves the changes.
