
# ONLINE LIBRARY MANAGEMENT SYSTEM
# WEEK 9 – IMPLEMENTING PL/SQL CONTROL STRUCTURES AND EXCEPTION HANDLING

## 1. Introduction

PL/SQL is Oracle's procedural extension of SQL. It provides programming features that help developers create database applications.

In the previous week, basic PL/SQL concepts such as variables, constants, arithmetic operators, embedded SQL statements, and conditional statements were studied.

In this week, advanced control structures and exception-handling techniques are introduced.

Control structures determine the order in which statements are executed. Loops allow a group of statements to execute repeatedly, while exception handling manages errors that occur during program execution.

In an Online Library Management System, these concepts can be used to:

- Display library menu options.
- Repeat operations such as book searches.
- Calculate library fines.
- Check book availability.
- Handle missing book records.
- Prevent issuing unavailable books.
- Manage database transactions safely.

## 2. Learning Objectives

After completing this week, students will be able to:

1. Understand CASE statements.
2. Differentiate simple CASE and searched CASE.
3. Understand the basic LOOP statement.
4. Implement WHILE LOOP statements.
5. Implement FOR LOOP statements.
6. Develop nested loops.
7. Understand exceptions in PL/SQL.
8. Handle predefined exceptions.
9. Create user-defined exceptions.
10. Understand transaction control statements.
11. Use COMMIT, ROLLBACK, and SAVEPOINT.
12. Develop practical PL/SQL programs for library management.

## 3. CASE Statement

The CASE statement is a conditional control structure used to execute one statement or group of statements based on a particular condition.

It is similar to the IF–ELSIF–ELSE statement.

The CASE statement is useful when a program needs to select one option from multiple alternatives.

### 3.1 Types of CASE Statements

PL/SQL supports two main types:

1. Simple CASE statement.
2. Searched CASE statement.

### 3.2 Simple CASE Statement

A simple CASE statement compares one expression with multiple possible values.

The matching WHEN condition is executed.

#### Syntax

```sql
CASE expression
    WHEN value1 THEN
        statements;
    WHEN value2 THEN
        statements;
    WHEN value3 THEN
        statements;
    ELSE
        statements;
END CASE;
```

#### Example: Library Menu Selection

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_CHOICE NUMBER := 2;

BEGIN
    CASE V_CHOICE
        WHEN 1 THEN
            DBMS_OUTPUT.PUT_LINE('Add Book');

        WHEN 2 THEN
            DBMS_OUTPUT.PUT_LINE('Issue Book');

        WHEN 3 THEN
            DBMS_OUTPUT.PUT_LINE('Return Book');

        WHEN 4 THEN
            DBMS_OUTPUT.PUT_LINE('View Book Details');

        ELSE
            DBMS_OUTPUT.PUT_LINE('Invalid Choice');
    END CASE;
END;
/
```

#### Expected Output

```text
Issue Book
```

#### Explanation

- `V_CHOICE` stores the selected menu option.
- The CASE statement checks the value of `V_CHOICE`.
- When the value is 2, the second WHEN condition is selected.
- The corresponding message is displayed.
- If no value matches, the ELSE section is executed.

### 3.3 Searched CASE Statement

A searched CASE statement evaluates multiple Boolean conditions.

Unlike simple CASE, it does not compare one expression with fixed values.

#### Syntax

```sql
CASE
    WHEN condition1 THEN
        statements;
    WHEN condition2 THEN
        statements;
    WHEN condition3 THEN
        statements;
    ELSE
        statements;
END CASE;
```

#### Example: Student Grade Calculation

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_MARK NUMBER := 76;

BEGIN
    CASE
        WHEN V_MARK >= 90 THEN
            DBMS_OUTPUT.PUT_LINE('Grade A+');

        WHEN V_MARK >= 80 THEN
            DBMS_OUTPUT.PUT_LINE('Grade A');

        WHEN V_MARK >= 70 THEN
            DBMS_OUTPUT.PUT_LINE('Grade B');

        WHEN V_MARK >= 50 THEN
            DBMS_OUTPUT.PUT_LINE('Grade C');

        ELSE
            DBMS_OUTPUT.PUT_LINE('Fail');
    END CASE;
END;
/
```

#### Expected Output

```text
Grade B
```

#### Explanation

The program checks the mark against each condition in order.

Since 76 is greater than or equal to 70, the program displays Grade B.

### 3.4 Advantages of CASE Statements

- Easy to understand and maintain.
- Useful for multiple conditions.
- Reduces complicated IF–ELSIF structures.
- Helps implement menu-driven programs.
- Improves program readability.

## 4. LOOP Statement

A LOOP statement is used to execute a group of statements repeatedly.

A basic LOOP continues executing until an EXIT statement or EXIT WHEN condition terminates it.

It is useful when the number of repetitions is not fixed in advance.

### 4.1 Syntax

```sql
LOOP
    statements;

    EXIT WHEN condition;
END LOOP;
```

### 4.2 Example Program

The following program displays numbers from 1 to 5.

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_NUM NUMBER := 1;

BEGIN
    LOOP
        DBMS_OUTPUT.PUT_LINE('Number: ' || V_NUM);

        V_NUM := V_NUM + 1;

        EXIT WHEN V_NUM > 5;
    END LOOP;
END;
/
```

### Expected Output

```text
Number: 1
Number: 2
Number: 3
Number: 4
Number: 5
```

### Explanation

1. The variable `V_NUM` starts with 1.
2. The LOOP statement begins execution.
3. The current number is displayed.
4. The value is increased by 1.
5. The EXIT WHEN condition checks whether the value is greater than 5.
6. When the condition becomes TRUE, the loop terminates.

### 4.3 Importance of EXIT WHEN

EXIT WHEN is used to stop a loop when a particular condition becomes TRUE.

Without a suitable exit condition, a basic LOOP may continue indefinitely.

## 5. WHILE LOOP

A WHILE LOOP executes a group of statements repeatedly as long as a specified condition remains TRUE.

The condition is checked before every iteration.

If the condition is FALSE initially, the loop body is not executed.

### 5.1 Syntax

```sql
WHILE condition LOOP
    statements;
END LOOP;
```

### 5.2 Example Program

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_NUM NUMBER := 1;

BEGIN
    WHILE V_NUM <= 5 LOOP
        DBMS_OUTPUT.PUT_LINE('Number: ' || V_NUM);

        V_NUM := V_NUM + 1;
    END LOOP;
END;
/
```

### Expected Output

```text
Number: 1
Number: 2
Number: 3
Number: 4
Number: 5
```

### Explanation

- The variable starts at 1.
- The condition `V_NUM <= 5` is checked.
- If the condition is TRUE, the number is displayed.
- The variable is increased by 1.
- The process continues until the condition becomes FALSE.

### 5.3 Example: Display Even Numbers

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_NUM NUMBER := 2;

BEGIN
    WHILE V_NUM <= 20 LOOP
        DBMS_OUTPUT.PUT_LINE(V_NUM);

        V_NUM := V_NUM + 2;
    END LOOP;
END;
/
```

### Expected Output

```text
2
4
6
8
10
12
14
16
18
20
```

## 6. FOR LOOP

A FOR LOOP is used to execute statements for a specified number of iterations.

The loop index is automatically declared by PL/SQL.

The programmer does not need to initialize or increment the loop index manually.

### 6.1 Syntax

```sql
FOR variable_name IN lower_limit..upper_limit LOOP
    statements;
END LOOP;
```

### 6.2 Example Program

```sql
SET SERVEROUTPUT ON;

BEGIN
    FOR V_NUM IN 1..5 LOOP
        DBMS_OUTPUT.PUT_LINE('Number: ' || V_NUM);
    END LOOP;
END;
/
```

### Expected Output

```text
Number: 1
Number: 2
Number: 3
Number: 4
Number: 5
```

### Explanation

- `FOR` starts the loop.
- `V_NUM` is the loop index.
- `1` is the starting value.
- `5` is the ending value.
- The loop executes five times.
- PL/SQL automatically increases the index.

### 6.3 Reverse FOR LOOP

A reverse FOR LOOP executes statements in descending order.

The REVERSE keyword is used to reverse the iteration direction.

#### Syntax

```sql
FOR variable_name IN REVERSE lower_limit..upper_limit LOOP
    statements;
END LOOP;
```

#### Example Program

```sql
SET SERVEROUTPUT ON;

BEGIN
    FOR V_NUM IN REVERSE 1..5 LOOP
        DBMS_OUTPUT.PUT_LINE('Number: ' || V_NUM);
    END LOOP;
END;
/
```

#### Expected Output

```text
Number: 5
Number: 4
Number: 3
Number: 2
Number: 1
```

### 6.4 Example: Multiplication Table

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_NUMBER NUMBER := 5;

BEGIN
    FOR I IN 1..10 LOOP
        DBMS_OUTPUT.PUT_LINE(
            V_NUMBER || ' x ' || I || ' = ' || (V_NUMBER * I)
        );
    END LOOP;
END;
/
```

### Expected Output

```text
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

## 7. Nested Loops

A nested loop means placing one loop inside another loop.

The inner loop executes completely for each iteration of the outer loop.

Nested loops are useful for generating patterns, tables, and combinations of values.

### 7.1 Example Program

```sql
SET SERVEROUTPUT ON;

BEGIN
    FOR I IN 1..3 LOOP
        FOR J IN 1..2 LOOP
            DBMS_OUTPUT.PUT_LINE(
                'I = ' || I || ', J = ' || J
            );
        END LOOP;
    END LOOP;
END;
/
```

### Expected Output

```text
I = 1, J = 1
I = 1, J = 2
I = 2, J = 1
I = 2, J = 2
I = 3, J = 1
I = 3, J = 2
```

### Explanation

- The outer loop runs three times.
- The inner loop runs two times for each outer iteration.
- Therefore, the total number of executions is 3 × 2 = 6.

### 7.2 Example: Number Pattern

```sql
SET SERVEROUTPUT ON;

BEGIN
    FOR I IN 1..3 LOOP
        FOR J IN 1..3 LOOP
            DBMS_OUTPUT.PUT(J || ' ');
        END LOOP;

        DBMS_OUTPUT.NEW_LINE;
    END LOOP;
END;
/
```

### Expected Output

```text
1 2 3
1 2 3
1 2 3
```

## 8. Difference Between LOOP, WHILE LOOP, and FOR LOOP

| Basic LOOP | WHILE LOOP | FOR LOOP |
|---|---|---|
| Executes until an exit condition is met. | Executes while a condition is TRUE. | Executes over a specified range. |
| Uses EXIT or EXIT WHEN to terminate. | Checks the condition before each iteration. | Automatically manages the loop index. |
| Initialization is usually performed separately. | Initialization is usually performed separately. | Index is automatically declared. |
| Useful when the termination condition is controlled inside the loop. | Useful when repetition depends on a condition. | Useful when the number of iterations is known. |

## 9. Exception Handling in PL/SQL

An exception is a runtime error or exceptional condition that changes the normal flow of program execution.

Exception handling is used to detect and manage these errors.

It helps a PL/SQL program respond to problems in a controlled manner.

For example, in a library system:

- A requested book may not exist.
- A member ID may be invalid.
- A division operation may attempt to divide by zero.
- A duplicate book ID may be inserted.
- A SELECT statement may return multiple rows.

PL/SQL provides an EXCEPTION section to handle such situations.

### 9.1 General Structure

```sql
DECLARE
    -- Variable declarations

BEGIN
    -- Executable statements

EXCEPTION
    WHEN exception_name THEN
        -- Handling statements

    WHEN OTHERS THEN
        -- General error handling
END;
/
```

### 9.2 Explanation

**DECLARE:** Used to declare variables and other local items.

**BEGIN:** Contains the executable statements.

**EXCEPTION:** Identifies the section used to handle runtime errors.

**WHEN:** Specifies the exception to be handled.

**WHEN OTHERS:** Handles exceptions not handled by earlier exception handlers.

## 10. Types of Exceptions

PL/SQL exceptions can be divided into three main types:

1. Predefined exceptions.
2. Non-predefined exceptions.
3. User-defined exceptions.

### 10.1 Predefined Exceptions

Predefined exceptions are already declared by Oracle.

They are raised automatically when particular runtime errors occur.

Some commonly used predefined exceptions are:

| Exception | Description |
|---|---|
| ZERO_DIVIDE | Occurs when a number is divided by zero. |
| NO_DATA_FOUND | Occurs when SELECT INTO returns no rows. |
| TOO_MANY_ROWS | Occurs when SELECT INTO returns multiple rows. |
| DUP_VAL_ON_INDEX | Occurs when a duplicate value violates a unique constraint. |
| INVALID_CURSOR | Occurs when an invalid cursor operation is attempted. |
| VALUE_ERROR | Occurs when a conversion or value-related error occurs. |

## 11. Handling ZERO_DIVIDE Exception

ZERO_DIVIDE occurs when a program attempts to divide a number by zero.

### Example Program

```sql
SET SERVEROUTPUT ON;

DECLARE
    A NUMBER := 10;
    B NUMBER := 0;
    V_RESULT NUMBER;

BEGIN
    V_RESULT := A / B;

    DBMS_OUTPUT.PUT_LINE('Result: ' || V_RESULT);

EXCEPTION
    WHEN ZERO_DIVIDE THEN
        DBMS_OUTPUT.PUT_LINE(
            'Error: Division by zero is not allowed.'
        );
END;
/
```

### Expected Output

```text
Error: Division by zero is not allowed.
```

### Explanation

- A contains 10.
- B contains 0.
- The program attempts to divide A by B.
- Oracle raises ZERO_DIVIDE.
- The exception handler catches the error.
- A suitable message is displayed.

## 12. Handling NO_DATA_FOUND Exception

NO_DATA_FOUND occurs when a SELECT INTO statement does not return any records.

### Example Program

This example assumes that the BOOK table has a BOOK_ID and TITLE column and no record exists with BOOK_ID 99999.

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_TITLE BOOK.TITLE%TYPE;

BEGIN
    SELECT TITLE
    INTO V_TITLE
    FROM BOOK
    WHERE BOOK_ID = 99999;

    DBMS_OUTPUT.PUT_LINE('Book Title: ' || V_TITLE);

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE(
            'No book found for the given ID.'
        );
END;
/
```

### Expected Output

```text
No book found for the given ID.
```

### Explanation

- The program searches for a book with ID 99999.
- If no matching record exists, Oracle raises NO_DATA_FOUND.
- The exception handler displays an appropriate message.

## 13. Handling TOO_MANY_ROWS Exception

TOO_MANY_ROWS occurs when a SELECT INTO statement returns more than one record.

A scalar variable can hold only one value at a time, so the query must return exactly one row.

### Example Program

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_TITLE BOOK.TITLE%TYPE;

BEGIN
    SELECT TITLE
    INTO V_TITLE
    FROM BOOK;

    DBMS_OUTPUT.PUT_LINE('Book: ' || V_TITLE);

EXCEPTION
    WHEN TOO_MANY_ROWS THEN
        DBMS_OUTPUT.PUT_LINE(
            'More than one book was found.'
        );

    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE(
            'No books are available.'
        );
END;
/
```

### Expected Result

If the BOOK table contains multiple records:

```text
More than one book was found.
```

If the table contains no records:

```text
No books are available.
```

## 14. Handling OTHERS Exception

The OTHERS exception handler is used to handle exceptions that are not handled by earlier exception handlers.

It should generally be written after all specific exception handlers.

Two useful built-in functions are:

- SQLCODE: Returns the Oracle error number.
- SQLERRM: Returns the Oracle error message.

### Example Program

```sql
SET SERVEROUTPUT ON;

BEGIN
    INSERT INTO BOOK
        (BOOK_ID, TITLE, CATEGORY_ID, AUTHOR_ID,
         PUBLISHER_ID, PRICE, TOTAL_COPIES, AVAILABLE_COPIES)
    VALUES
        (201, 'Duplicate Book', 1, 1, 1, 300, 5, 5);

EXCEPTION
    WHEN DUP_VAL_ON_INDEX THEN
        DBMS_OUTPUT.PUT_LINE(
            'Error: Duplicate book ID or unique value.'
        );

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE(
            'Error Code: ' || SQLCODE
        );

        DBMS_OUTPUT.PUT_LINE(
            'Error Message: ' || SQLERRM
        );
END;
/
```

### Explanation

- The program attempts to insert a book.
- If a unique constraint is violated, DUP_VAL_ON_INDEX handles the error.
- Other errors are handled by OTHERS.
- SQLCODE displays the error number.
- SQLERRM displays the error message.

**Note:** This example assumes the full Week 3 BOOK table structure. Its insert may succeed if BOOK_ID 201 does not already exist and all referenced IDs are valid. Use a test record and roll back successful test changes when appropriate.

## 15. User-Defined Exceptions

A user-defined exception is an exception created by the programmer.

It is used when a particular application condition must be treated as an error.

For example, a library may not allow a book to be issued when no copies are available.

### 15.1 Syntax

```sql
DECLARE
    exception_name EXCEPTION;

BEGIN
    RAISE exception_name;

EXCEPTION
    WHEN exception_name THEN
        statements;
END;
/
```

### 15.2 Example: Book Availability

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_COPIES NUMBER := 0;

    E_NO_COPIES EXCEPTION;

BEGIN
    IF V_COPIES <= 0 THEN
        RAISE E_NO_COPIES;
    END IF;

    DBMS_OUTPUT.PUT_LINE('Book can be issued.');

EXCEPTION
    WHEN E_NO_COPIES THEN
        DBMS_OUTPUT.PUT_LINE(
            'Cannot issue the book: no copies available.'
        );
END;
/
```

### Expected Output

```text
Cannot issue the book: no copies available.
```

### Explanation

1. The variable V_COPIES stores the number of available copies.
2. A user-defined exception named E_NO_COPIES is declared.
3. The IF statement checks whether the available copies are zero or less.
4. RAISE activates the exception.
5. The exception handler displays the error message.

## 16. Transaction Control Statements

Transaction control statements are used to manage database transactions.

A transaction is a group of database operations treated as a logical unit of work.

For example, issuing a book may involve reducing the available book count and inserting a borrowing record.

Transaction control helps maintain database consistency.

The three important transaction control statements are:

1. COMMIT.
2. ROLLBACK.
3. SAVEPOINT.

### 16.1 COMMIT Statement

COMMIT permanently saves the changes made during the current transaction.

After COMMIT, the changes become permanent.

#### Syntax

```sql
COMMIT;
```

#### Example

```sql
INSERT INTO MEMBER
    (MEMBER_ID, MEMBER_NAME, EMAIL, PHONE, JOIN_DATE, MEMBER_TYPE)
VALUES
    (107, 'Nila', 'nila@example.com',
     '9876500000', SYSDATE, 'STUDENT');

COMMIT;
```

#### Explanation

- A new member record is inserted.
- COMMIT saves the inserted record permanently.
- The changes are no longer cancelled by a normal ROLLBACK in that session.

### 16.2 ROLLBACK Statement

ROLLBACK cancels changes made in the current transaction that have not yet been committed.

It restores the database to the state before those uncommitted changes.

#### Syntax

```sql
ROLLBACK;
```

#### Example

```sql
UPDATE BOOK
SET AVAILABLE_COPIES = AVAILABLE_COPIES - 1
WHERE BOOK_ID = 201;

ROLLBACK;
```

#### Explanation

- The available book count is reduced by one.
- ROLLBACK cancels the uncommitted update.
- The previous value is restored.

### 16.3 SAVEPOINT Statement

SAVEPOINT creates a marker within the current transaction.

It allows a transaction to be partially rolled back.

#### Syntax

```sql
SAVEPOINT savepoint_name;
```

#### Example

```sql
UPDATE BOOK
SET AVAILABLE_COPIES = AVAILABLE_COPIES - 1
WHERE BOOK_ID = 201;

SAVEPOINT AFTER_BOOK_UPDATE;

UPDATE BOOK
SET AVAILABLE_COPIES = AVAILABLE_COPIES - 1
WHERE BOOK_ID = 202;

ROLLBACK TO AFTER_BOOK_UPDATE;

COMMIT;
```

#### Explanation

1. The available copies of book 201 are reduced.
2. A savepoint is created.
3. The available copies of book 202 are reduced.
4. ROLLBACK TO restores the transaction to the savepoint.
5. The update to book 202 is cancelled.
6. COMMIT saves the remaining change to book 201.

Use this example only when both book IDs exist and the update conditions match the intended test.

### 16.4 Difference Between COMMIT, ROLLBACK, and SAVEPOINT

| COMMIT | ROLLBACK | SAVEPOINT |
|---|---|---|
| Permanently saves changes. | Cancels uncommitted changes. | Creates a transaction marker. |
| Ends the current transaction. | Ends the current transaction when used without TO. | Does not end the transaction. |
| Makes changes permanent. | Restores previous uncommitted state. | Allows partial rollback. |
| Example: COMMIT; | Example: ROLLBACK; | Example: SAVEPOINT S1; |

## 17. Practical Library Management Examples

### 17.1 Display Library Menu Using CASE

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_CHOICE NUMBER := 3;

BEGIN
    CASE V_CHOICE
        WHEN 1 THEN
            DBMS_OUTPUT.PUT_LINE('1. Add New Book');

        WHEN 2 THEN
            DBMS_OUTPUT.PUT_LINE('2. Issue Book');

        WHEN 3 THEN
            DBMS_OUTPUT.PUT_LINE('3. Return Book');

        WHEN 4 THEN
            DBMS_OUTPUT.PUT_LINE('4. View Members');

        ELSE
            DBMS_OUTPUT.PUT_LINE('Invalid Menu Option');
    END CASE;
END;
/
```

Expected Output:

```text
3. Return Book
```

### 17.2 Calculate Library Fine Using a FOR LOOP

```sql
SET SERVEROUTPUT ON;

DECLARE
    C_FINE CONSTANT NUMBER := 5;
    V_DAYS NUMBER := 5;
    V_TOTAL NUMBER := 0;

BEGIN
    FOR I IN 1..V_DAYS LOOP
        V_TOTAL := V_TOTAL + C_FINE;
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('Overdue Days: ' || V_DAYS);
    DBMS_OUTPUT.PUT_LINE('Total Fine: ' || V_TOTAL);
END;
/
```

Expected Output:

```text
Overdue Days: 5
Total Fine: 25
```

### 17.3 Check Book Availability Using IF and Exception

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_COPIES NUMBER := 0;
    E_BOOK_UNAVAILABLE EXCEPTION;

BEGIN
    IF V_COPIES = 0 THEN
        RAISE E_BOOK_UNAVAILABLE;
    ELSE
        DBMS_OUTPUT.PUT_LINE('Book is available.');
    END IF;

EXCEPTION
    WHEN E_BOOK_UNAVAILABLE THEN
        DBMS_OUTPUT.PUT_LINE('Book is currently unavailable.');
END;
/
```

Expected Output:

```text
Book is currently unavailable.
```

## 18. Advantages of Control Structures and Exception Handling

1. **Decision Making:** CASE and IF statements help programs select the correct operation.
2. **Repetition:** LOOP, WHILE LOOP, and FOR LOOP reduce repeated coding.
3. **Error Management:** Exception handling manages runtime errors.
4. **Program Reliability:** Programs can respond to unexpected conditions.
5. **Transaction Safety:** COMMIT and ROLLBACK help protect database changes.
6. **Partial Recovery:** SAVEPOINT allows selected changes to be cancelled.
7. **Application Development:** These features support complex database applications.

## 19. Common Errors and Troubleshooting

| Error | Possible Reason | Solution |
|---|---|---|
| PLS-00103 | Incorrect PL/SQL syntax. | Check keywords and semicolons. |
| ORA-01403 | No data found. | Check the SELECT condition or handle NO_DATA_FOUND. |
| ORA-01422 | More than one row returned. | Use a unique condition or a cursor. |
| ORA-00001 | Duplicate value violates a unique constraint. | Use a unique primary key value. |
| ORA-00942 | Table does not exist or is inaccessible. | Verify the table name and privileges. |
| ORA-06512 | Error location information in the PL/SQL call stack. | Examine the accompanying error message and line number. |
| ORA-01476 | Attempt to divide by zero in SQL. | Check the divisor before division. |
.

