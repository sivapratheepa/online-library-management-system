
# ONLINE LIBRARY MANAGEMENT SYSTEM
# WEEK 8 – DEVELOPING BASIC PL/SQL PROGRAMS

## 1. Introduction

PL/SQL stands for Procedural Language Extension to SQL. It is Oracle's programming language used to write programs that interact with an Oracle database.

SQL is mainly used to retrieve, insert, update, and delete database records. PL/SQL extends SQL by providing programming features such as variables, constants, conditions, loops, calculations, and exception handling.

In the Online Library Management System, PL/SQL can be used to:

- Display book and member information.
- Calculate library fines.
- Check book availability.
- Insert new member records.
- Update available book quantities.
- Determine whether a member is eligible to borrow a book.
- Generate simple reports.

### 1.1 Difference Between SQL and PL/SQL

| SQL | PL/SQL |
|---|---|
| SQL stands for Structured Query Language. | PL/SQL stands for Procedural Language/SQL. |
| It is a database query language. | It is a procedural programming language. |
| Executes individual SQL statements. | Executes a group of statements in a block. |
| Does not directly provide procedural loops and conditional blocks. | Supports conditions, loops, and nested blocks. |
| Used to manipulate database data. | Used to develop database programs. |

## 2. Learning Objectives

After completing this week, students will be able to:

1. Understand the basic concepts of PL/SQL.
2. Identify the structure of a PL/SQL block.
3. Declare and initialize variables.
4. Understand different PL/SQL data types.
5. Create and use constants.
6. Perform arithmetic operations.
7. Write single-line and multi-line comments.
8. Execute SQL statements inside PL/SQL blocks.
9. Use conditional statements.
10. Develop nested PL/SQL blocks.
11. Write basic programs for library management operations.

## 3. Structure of a PL/SQL Block

A PL/SQL program is written inside a block. A block contains three main sections:

1. Declaration section
2. Execution section
3. Exception-handling section

### 3.1 General Syntax

```sql
DECLARE
    -- Declaration section
    variable_name datatype;
BEGIN
    -- Executable statements
EXCEPTION
    -- Exception-handling statements
END;
/
```

### 3.2 Explanation of Each Section

**DECLARE Section**

- It is an optional section.
- Variables, constants, and cursors are declared here.
- It begins with the keyword `DECLARE`.

**BEGIN Section**

- It is a mandatory section.
- It contains executable statements.
- It performs calculations, displays output, and executes SQL statements.
- Every PL/SQL block must contain `BEGIN` and `END`.

**EXCEPTION Section**

- It is an optional section.
- It handles errors that occur while executing the program.
- It prevents unexpected errors from terminating the program without a suitable response.

**END Section**

- It indicates the end of the PL/SQL block.

**Slash (/)**

- The slash is used in SQL*Plus to execute the PL/SQL block stored in the SQL buffer.
- It is not a PL/SQL statement.

### 3.3 Enabling Output

Before executing PL/SQL programs that use `DBMS_OUTPUT.PUT_LINE`, execute:

```sql
SET SERVEROUTPUT ON;
```

This command enables the display of output messages in SQL*Plus.

## 4. First PL/SQL Program

The following program displays a welcome message.

### Program

```sql
SET SERVEROUTPUT ON;

BEGIN
    DBMS_OUTPUT.PUT_LINE('Welcome to PL/SQL');
END;
/
```

### Explanation

- `SET SERVEROUTPUT ON` enables output.
- `BEGIN` starts the executable section.
- `DBMS_OUTPUT.PUT_LINE` displays a message.
- `END` terminates the block.
- `/` executes the block in SQL*Plus.

### Expected Output

```text
Welcome to PL/SQL

PL/SQL procedure successfully completed.
```

## 5. Variables in PL/SQL

A variable is a named memory location used to store data during program execution.

The value of a variable can be changed while the program is running.

Variables are useful for storing temporary information such as:

- Student names.
- Book titles.
- Book prices.
- Member IDs.
- Available book copies.
- Fine amounts.

### 5.1 Syntax

```sql
variable_name datatype;
```

A variable can also be initialized during declaration.

```sql
variable_name datatype := value;
```

### 5.2 Example Program

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_NAME VARCHAR2(30) := 'Arun';
    V_MARK NUMBER := 85;
    V_RESULT VARCHAR2(10);

BEGIN
    V_RESULT := 'PASS';

    DBMS_OUTPUT.PUT_LINE('Student Name: ' || V_NAME);
    DBMS_OUTPUT.PUT_LINE('Student Mark: ' || V_MARK);
    DBMS_OUTPUT.PUT_LINE('Result: ' || V_RESULT);
END;
/
```

### Expected Output

```text
Student Name: Arun
Student Mark: 85
Result: PASS
```

### Explanation

- `V_NAME` stores the student's name.
- `VARCHAR2(30)` allows a character string of up to 30 bytes.
- `V_MARK` stores a numeric value.
- `V_RESULT` stores the result.
- `:=` assigns a value to a variable.
- `||` joins two or more strings or values for display.

## 6. Data Types in PL/SQL

A data type specifies what kind of value a variable can store.

### 6.1 Common Data Types

| Data Type | Description | Example |
|---|---|---|
| NUMBER | Stores numeric values. | 100, 85.5 |
| VARCHAR2 | Stores variable-length character strings. | 'Arun' |
| CHAR | Stores fixed-length character strings. | 'A' |
| DATE | Stores date and time values. | SYSDATE |
| BOOLEAN | Stores TRUE, FALSE, or NULL. | TRUE |
| BINARY_INTEGER | Stores integer values. | 100 |

### 6.2 Example Using Different Data Types

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_BOOK_ID NUMBER := 201;
    V_BOOK_TITLE VARCHAR2(50) := 'Database Systems';
    V_CATEGORY CHAR(10) := 'Computer';
    V_DATE DATE := SYSDATE;
    V_AVAILABLE BOOLEAN := TRUE;

BEGIN
    DBMS_OUTPUT.PUT_LINE('Book ID: ' || V_BOOK_ID);
    DBMS_OUTPUT.PUT_LINE('Book Title: ' || V_BOOK_TITLE);
    DBMS_OUTPUT.PUT_LINE('Category: ' || V_CATEGORY);
    DBMS_OUTPUT.PUT_LINE('Date: ' || TO_CHAR(V_DATE, 'DD-MM-YYYY'));

    IF V_AVAILABLE THEN
        DBMS_OUTPUT.PUT_LINE('Book Status: Available');
    END IF;
END;
/
```

### Expected Output

The date will depend on the system date.

```text
Book ID: 201
Book Title: Database Systems
Category: Computer
Date: [Current system date]
Book Status: Available
```

## 7. Constants in PL/SQL

A constant is a fixed value that cannot be changed after declaration.

Constants are declared using the `CONSTANT` keyword.

### 7.1 Syntax

```sql
constant_name CONSTANT datatype := value;
```

### 7.2 Example Program

```sql
SET SERVEROUTPUT ON;

DECLARE
    C_FINE CONSTANT NUMBER := 5;
    V_DAYS NUMBER := 4;
    V_TOTAL NUMBER;

BEGIN
    V_TOTAL := C_FINE * V_DAYS;

    DBMS_OUTPUT.PUT_LINE('Fine Per Day: ' || C_FINE);
    DBMS_OUTPUT.PUT_LINE('Overdue Days: ' || V_DAYS);
    DBMS_OUTPUT.PUT_LINE('Total Fine: ' || V_TOTAL);
END;
/
```

### Expected Output

```text
Fine Per Day: 5
Overdue Days: 4
Total Fine: 20
```

### Explanation

- `C_FINE` is a constant.
- Its value is fixed at 5.
- `V_DAYS` stores the number of overdue days.
- The total fine is calculated by multiplying the fine rate by the number of days.

**Formula:**

Total Fine = Fine Per Day × Number of Overdue Days

## 8. Assignment Statements

An assignment statement is used to assign a value to a variable.

PL/SQL uses the `:=` operator for assignment.

### Example

```sql
DECLARE
    V_PRICE NUMBER;
BEGIN
    V_PRICE := 500;
    DBMS_OUTPUT.PUT_LINE('Book Price: ' || V_PRICE);
END;
/
```

### Expected Output

```text
Book Price: 500
```

### Difference Between Assignment and Equality

| Symbol | Purpose |
|---|---|
| `:=` | Assigns a value to a variable. |
| `=` | Compares two values for equality in a condition. |

Example:

```sql
V_MARK := 80;

IF V_MARK = 80 THEN
    DBMS_OUTPUT.PUT_LINE('Mark is 80');
END IF;
```

## 9. Arithmetic Operators in PL/SQL

Arithmetic operators are used to perform mathematical calculations.

| Operator | Operation | Example | Result |
|---|---|---|---|
| + | Addition | 20 + 5 | 25 |
| - | Subtraction | 20 - 5 | 15 |
| * | Multiplication | 20 * 5 | 100 |
| / | Division | 20 / 5 | 4 |
| ** | Exponentiation | 20 ** 2 | 400 |

### Example Program

```sql
SET SERVEROUTPUT ON;

DECLARE
    A NUMBER := 20;
    B NUMBER := 5;

BEGIN
    DBMS_OUTPUT.PUT_LINE('Addition: ' || (A + B));
    DBMS_OUTPUT.PUT_LINE('Subtraction: ' || (A - B));
    DBMS_OUTPUT.PUT_LINE('Multiplication: ' || (A * B));
    DBMS_OUTPUT.PUT_LINE('Division: ' || (A / B));
    DBMS_OUTPUT.PUT_LINE('Power: ' || (A ** 2));
END;
/
```

### Expected Output

```text
Addition: 25
Subtraction: 15
Multiplication: 100
Division: 4
Power: 400
```

## 10. Comments in PL/SQL

Comments are explanatory statements written inside a program. They are ignored during execution.

Comments make programs easier to understand and maintain.

PL/SQL supports two types of comments.

### 10.1 Single-Line Comments

Single-line comments begin with two hyphens (`--`).

Example:

```sql
DECLARE
    V_COUNT NUMBER := 10; -- Stores the initial count
BEGIN
    DBMS_OUTPUT.PUT_LINE('Count: ' || V_COUNT);
END;
/
```

### 10.2 Multi-Line Comments

Multi-line comments begin with `/*` and end with `*/`.

Example:

```sql
DECLARE
    V_PRICE NUMBER := 500;
BEGIN
    /*
       This program displays
       the price of a book.
    */
    DBMS_OUTPUT.PUT_LINE('Book Price: ' || V_PRICE);
END;
/
```

### Advantages of Comments

- Improve program readability.
- Explain complicated statements.
- Help developers understand program logic.
- Make debugging and maintenance easier.

## 11. Embedded SQL Statements in PL/SQL

Embedded SQL means writing SQL statements inside a PL/SQL program.

PL/SQL supports SQL statements such as:

- SELECT
- INSERT
- UPDATE
- DELETE

These statements allow a PL/SQL program to interact directly with database tables.

### 11.1 SELECT INTO Statement

The `SELECT INTO` statement retrieves data from a database table and stores the result in PL/SQL variables.

It is generally used when the query is expected to return exactly one row.

### Syntax

```sql
SELECT column1, column2
INTO variable1, variable2
FROM table_name
WHERE condition;
```

### Example

Run this example in the schema that owns the BOOK table and confirm that the table contains the required columns.

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_TITLE BOOK.TITLE%TYPE;
    V_PRICE BOOK.PRICE%TYPE;

BEGIN
    SELECT TITLE, PRICE
    INTO V_TITLE, V_PRICE
    FROM BOOK
    WHERE BOOK_ID = 201;

    DBMS_OUTPUT.PUT_LINE('Book Title: ' || V_TITLE);
    DBMS_OUTPUT.PUT_LINE('Book Price: ' || V_PRICE);
END;
/
```

### Explanation

- `BOOK.TITLE%TYPE` declares a variable using the data type of the TITLE column.
- `BOOK.PRICE%TYPE` uses the data type of the PRICE column.
- `SELECT` retrieves the required values.
- `INTO` stores the retrieved values in variables.
- `WHERE` identifies the required book.

### Important Points

- If no record is found, Oracle raises `NO_DATA_FOUND`.
- If multiple records are returned, Oracle raises `TOO_MANY_ROWS`.
- If the table or column does not exist, Oracle reports an appropriate SQL error.

### 11.2 INSERT Statement Inside PL/SQL

The INSERT statement adds a new record to a database table.

Example:

```sql
BEGIN
    INSERT INTO MEMBER
        (MEMBER_ID, MEMBER_NAME, EMAIL, PHONE, JOIN_DATE, MEMBER_TYPE)
    VALUES
        (106, 'Kavin', 'kavin@example.com',
         '9876543210', SYSDATE, 'STUDENT');

    COMMIT;
END;
/
```

### Explanation

- `INSERT INTO` specifies the table and columns.
- `VALUES` supplies the new record's values.
- `SYSDATE` provides the current database system date.
- `COMMIT` permanently saves the transaction.

**Note:** Execute this only if the MEMBER table contains these columns and MEMBER_ID 106 is not already used.

### 11.3 UPDATE Statement Inside PL/SQL

The UPDATE statement modifies existing records.

Example:

```sql
BEGIN
    UPDATE BOOK
    SET AVAILABLE_COPIES = AVAILABLE_COPIES + 1
    WHERE BOOK_ID = 201;

    COMMIT;
END;
/
```

This program increases the available copies of book 201 by one.

### 11.4 DELETE Statement Inside PL/SQL

The DELETE statement removes records from a table.

Example:

```sql
BEGIN
    DELETE FROM MEMBER
    WHERE MEMBER_ID = 106;

    COMMIT;
END;
/
```

This program deletes the member whose ID is 106.

**Important:** Always use a suitable WHERE condition when deleting records. Without it, all records in the table may be deleted.

## 12. Conditional Statements in PL/SQL

Conditional statements are used to make decisions based on specified conditions.

They help a program execute different statements depending on whether a condition is true or false.

PL/SQL provides:

1. IF statement
2. IF–THEN–ELSE statement
3. IF–ELSIF–ELSE statement
4. Nested IF statement

### 12.1 Simple IF Statement

The IF statement executes a group of statements only when the condition is TRUE.

#### Syntax

```sql
IF condition THEN
    statements;
END IF;
```

#### Example

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_MARK NUMBER := 75;

BEGIN
    IF V_MARK >= 50 THEN
        DBMS_OUTPUT.PUT_LINE('PASS');
    END IF;
END;
/
```

#### Expected Output

```text
PASS
```

### 12.2 IF–THEN–ELSE Statement

The IF–THEN–ELSE statement executes one group of statements when the condition is TRUE and another group when it is FALSE.

#### Syntax

```sql
IF condition THEN
    statements;
ELSE
    statements;
END IF;
```

#### Example

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_MARK NUMBER := 35;

BEGIN
    IF V_MARK >= 50 THEN
        DBMS_OUTPUT.PUT_LINE('PASS');
    ELSE
        DBMS_OUTPUT.PUT_LINE('FAIL');
    END IF;
END;
/
```

#### Expected Output

```text
FAIL
```

### 12.3 IF–ELSIF–ELSE Statement

This statement is used when multiple conditions must be checked.

#### Syntax

```sql
IF condition1 THEN
    statements;
ELSIF condition2 THEN
    statements;
ELSIF condition3 THEN
    statements;
ELSE
    statements;
END IF;
```

#### Example

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_MARK NUMBER := 82;

BEGIN
    IF V_MARK >= 90 THEN
        DBMS_OUTPUT.PUT_LINE('Grade A+');

    ELSIF V_MARK >= 80 THEN
        DBMS_OUTPUT.PUT_LINE('Grade A');

    ELSIF V_MARK >= 70 THEN
        DBMS_OUTPUT.PUT_LINE('Grade B');

    ELSIF V_MARK >= 50 THEN
        DBMS_OUTPUT.PUT_LINE('Grade C');

    ELSE
        DBMS_OUTPUT.PUT_LINE('Fail');
    END IF;
END;
/
```

#### Expected Output

```text
Grade A
```

### 12.4 Nested IF Statement

A nested IF statement means placing one IF statement inside another IF statement.

Example:

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_AGE NUMBER := 20;
    V_MEMBER VARCHAR2(10) := 'YES';

BEGIN
    IF V_AGE >= 18 THEN
        IF V_MEMBER = 'YES' THEN
            DBMS_OUTPUT.PUT_LINE('Eligible to Borrow Books');
        ELSE
            DBMS_OUTPUT.PUT_LINE('Membership Required');
        END IF;
    ELSE
        DBMS_OUTPUT.PUT_LINE('Age Requirement Not Met');
    END IF;
END;
/
```

Expected Output:

```text
Eligible to Borrow Books
```

## 13. Nested PL/SQL Blocks

A nested block is a PL/SQL block written inside another PL/SQL block.

The outer block contains the main program, while the inner block performs a separate operation.

A nested block can have its own:

- Declaration section.
- Execution section.
- Exception-handling section.

### 13.1 Example Program

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_OUTER NUMBER := 100;

BEGIN
    DBMS_OUTPUT.PUT_LINE('Outer Value: ' || V_OUTER);

    DECLARE
        V_INNER NUMBER := 50;

    BEGIN
        DBMS_OUTPUT.PUT_LINE('Inner Value: ' || V_INNER);
    END;

END;
/
```

### Expected Output

```text
Outer Value: 100
Inner Value: 50
```

### 13.2 Advantages of Nested Blocks

- Divide a large program into smaller sections.
- Improve program organization.
- Allow local variables to be declared inside inner blocks.
- Help isolate specific operations.
- Support separate exception handling.

### 13.3 Scope of Variables

A variable declared in an outer block can be accessed inside its nested block.

However, a variable declared only inside an inner block cannot normally be accessed outside that block.

Example:

```sql
DECLARE
    V_OUTER NUMBER := 100;

BEGIN
    DECLARE
        V_INNER NUMBER := 50;
    BEGIN
        DBMS_OUTPUT.PUT_LINE(V_OUTER);
        DBMS_OUTPUT.PUT_LINE(V_INNER);
    END;

    DBMS_OUTPUT.PUT_LINE(V_OUTER);
END;
/
```

The inner variable `V_INNER` is available only inside the inner block.

## 14. Additional Library Management PL/SQL Programs

The following examples connect basic PL/SQL concepts with the Online Library Management System.

### 14.1 Calculate Library Fine

```sql
SET SERVEROUTPUT ON;

DECLARE
    C_FINE_RATE CONSTANT NUMBER := 5;
    V_OVERDUE_DAYS NUMBER := 7;
    V_TOTAL_FINE NUMBER;

BEGIN
    V_TOTAL_FINE := C_FINE_RATE * V_OVERDUE_DAYS;

    DBMS_OUTPUT.PUT_LINE('Overdue Days: ' || V_OVERDUE_DAYS);
    DBMS_OUTPUT.PUT_LINE('Fine Per Day: ' || C_FINE_RATE);
    DBMS_OUTPUT.PUT_LINE('Total Fine: ' || V_TOTAL_FINE);
END;
/
```

Expected Output:

```text
Overdue Days: 7
Fine Per Day: 5
Total Fine: 35
```

### 14.2 Check Book Availability

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_AVAILABLE_COPIES NUMBER := 3;

BEGIN
    IF V_AVAILABLE_COPIES > 0 THEN
        DBMS_OUTPUT.PUT_LINE('Book is Available');
    ELSE
        DBMS_OUTPUT.PUT_LINE('Book is Not Available');
    END IF;
END;
/
```

Expected Output:

```text
Book is Available
```

### 14.3 Calculate Total Book Price

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_BOOK_PRICE NUMBER := 450;
    V_QUANTITY NUMBER := 3;
    V_TOTAL NUMBER;

BEGIN
    V_TOTAL := V_BOOK_PRICE * V_QUANTITY;

    DBMS_OUTPUT.PUT_LINE('Book Price: ' || V_BOOK_PRICE);
    DBMS_OUTPUT.PUT_LINE('Quantity: ' || V_QUANTITY);
    DBMS_OUTPUT.PUT_LINE('Total Amount: ' || V_TOTAL);
END;
/
```

Expected Output:

```text
Book Price: 450
Quantity: 3
Total Amount: 1350
```

## 15. Common Errors in PL/SQL

Students may encounter errors while writing and executing PL/SQL programs.

| Error | Meaning | Possible Solution |
|---|---|---|
| ORA-06550 | PL/SQL compilation or execution error location information. | Check the following error message and correct the syntax. |
| PLS-00103 | Unexpected symbol or incorrect syntax. | Check keywords, semicolons, and block structure. |
| ORA-01403 | No data found. | Verify the SELECT query and WHERE condition. |
| ORA-01422 | Exact fetch returns more than one row. | Ensure SELECT INTO returns only one row. |
| ORA-00942 | Table or view does not exist or is inaccessible. | Verify the table name and permissions. |
| ORA-00001 | Unique constraint violated. | Use a new primary key or unique value. |

### Important Programming Rules

1. Every declaration must have a valid data type.
2. Use `:=` to assign values.
3. Use semicolons after PL/SQL statements.
4. Every executable block must contain BEGIN and END.
5. Use `END IF;` to close IF statements.
6. Use `SET SERVEROUTPUT ON` to display output in SQL*Plus.
7. Use `INTO` with a single-row SELECT statement.
8. Check table and column names before executing embedded SQL.

## 16. Practical Implementation Steps

Follow these steps to execute PL/SQL programs using Oracle SQL*Plus.

### Step 1: Open SQL*Plus

Open the SQL*Plus application on your computer.

### Step 2: Connect to the Oracle Database

Connect to your Oracle database using an authorized account.

Example:

```sql
CONNECT username/password@localhost:1521/XEPDB1
```

Replace the username and password with your actual database credentials.

### Step 3: Enable Output

```sql
SET SERVEROUTPUT ON;
```

### Step 4: Write the PL/SQL Program

Enter the required program using DECLARE, BEGIN, and END.

### Step 5: Execute the Program

Enter `/` on a new line to execute the PL/SQL block in SQL*Plus.

### Step 6: Verify the Output

Check whether the displayed result matches the expected output.

### Step 7: Verify Database Changes

For INSERT, UPDATE, and DELETE operations, execute an appropriate SELECT query to verify the changes.

Example:

```sql
SELECT * FROM BOOK;
```

## 17. Advantages of PL/SQL

1. **Block Structure:** PL/SQL organizes programs into logical blocks.
2. **Code Reusability:** Programs can be developed for repeated database operations.
3. **Error Handling:** Exception handling helps manage runtime errors.
4. **Procedural Features:** Supports variables, conditions, loops, and nested blocks.
5. **SQL Integration:** SQL statements can be executed directly inside PL/SQL.
6. **Improved Maintainability:** Structured code is easier to understand and modify.
7. **Database Automation:** Repeated database tasks can be automated.

## 18. Applications of PL/SQL in the Library Management System

PL/SQL can be used to implement several library operations.

| Library Operation | PL/SQL Application |
|---|---|
| Member Registration | Insert member details. |
| Book Registration | Insert new book records. |
| Book Availability | Check available copies. |
| Book Issue | Update book availability. |
| Book Return | Increase available copies. |
| Fine Calculation | Calculate overdue charges. |
| Member Verification | Check member eligibility. |
| Book Information | Retrieve book details using SELECT INTO. |

