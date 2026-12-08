
# WEEK 11 – DEVELOPING PROCEDURES AND FUNCTIONS

**Subject:** RDBMS and Oracle  
**Project:** Online Library Management System  
**Database:** Oracle XE 21c  
**Topic:** Developing Procedures and Functions

---

# 1. Introduction to Procedures and Functions

PL/SQL is Oracle's procedural extension of SQL. It allows programmers to combine SQL statements with programming features such as variables, conditions, loops, and exception handling.

In a database application, the same SQL operations may need to be performed many times. Writing the same code repeatedly makes programs longer and harder to maintain.

Oracle provides two important reusable program units:

1. Procedures
2. Functions

These are stored in the database and can be executed whenever required.

### 1.1 What is a Procedure?

A procedure is a named PL/SQL program that performs a particular task.

A procedure can:
- Display messages.
- Insert new records.
- Update existing records.
- Delete records.
- Retrieve information.
- Accept parameters.
- Return values through OUT parameters.

**Example:** A procedure can be created to display the details of a book using its Book ID.

### 1.2 What is a Function?

A function is a named PL/SQL program that performs a calculation or operation and returns a value using the RETURN statement.

A function can:
- Calculate discounts.
- Calculate total book stock value.
- Count books.
- Retrieve a book price.
- Calculate the total fine amount.

**Example:** A function can calculate the discounted price of a book and return the final amount.

### 1.3 Advantages of Procedures and Functions

1. Code Reusability – The same program can be executed multiple times.
2. Easy Maintenance – Changes can be made in one stored program.
3. Reduced Code Duplication – Repeated statements can be stored in one place.
4. Better Organization – Large applications can be divided into smaller programs.
5. Improved Security – Users can be granted permission to execute a procedure without receiving direct access to all underlying tables.
6. Easy Testing – Individual procedures and functions can be tested separately.

---

# 2. Enabling Server Output

Before executing PL/SQL programs that display messages, enable server output.

### SQL Command

```sql
SET SERVEROUTPUT ON;
```

### Explanation

- `SET SERVEROUTPUT ON` enables the display of PL/SQL output.
- `DBMS_OUTPUT.PUT_LINE` displays messages.
- Without enabling server output, messages may not appear in SQL*Plus.

### Example

```sql
BEGIN
    DBMS_OUTPUT.PUT_LINE('Welcome to Oracle PL/SQL');
END;
/
```

### Expected Output

```text
Welcome to Oracle PL/SQL
```

---

# 3. Creating a Simple Procedure

A simple procedure does not require any parameters.

### General Syntax

```sql
CREATE OR REPLACE PROCEDURE procedure_name
IS
BEGIN
    statements;
END;
/
```

### Explanation of Syntax

- `CREATE PROCEDURE` creates a new procedure.
- `OR REPLACE` replaces an existing procedure with the same name.
- `IS` begins the declaration section.
- `BEGIN` starts the executable section.
- Statements contain the operations to be performed.
- `END` terminates the procedure.
- `/` submits the PL/SQL program in SQL*Plus.

### Example: Display a Library Welcome Message

```sql
CREATE OR REPLACE PROCEDURE LIBRARY_MESSAGE
IS
BEGIN
    DBMS_OUTPUT.PUT_LINE(
        'Welcome to Online Library Management System'
    );
END;
/
```

### Execute the Procedure

```sql
EXEC LIBRARY_MESSAGE;
```

### Expected Output

```text
Welcome to Online Library Management System
```

### Explanation

The procedure named `LIBRARY_MESSAGE` displays a welcome message whenever it is executed.

It does not accept any input and does not return a value.

---

# 4. Understanding Procedure Parameters

Parameters are values passed between a calling program and a procedure or function.

They allow programs to work with different input values without changing the program code.

Oracle supports three parameter modes:

1. IN
2. OUT
3. IN OUT

## 4.1 IN Parameter

An IN parameter is used to pass a value from the calling program to a procedure.

- It receives input.
- It is used inside the procedure.
- It cannot be modified by the procedure as an output value.

### Example: Display Book Details

```sql
CREATE OR REPLACE PROCEDURE DISPLAY_BOOK(
    P_BOOK_ID IN NUMBER
)
IS
    V_TITLE BOOK.TITLE%TYPE;
BEGIN
    SELECT TITLE
    INTO V_TITLE
    FROM BOOK
    WHERE BOOK_ID = P_BOOK_ID;

    DBMS_OUTPUT.PUT_LINE('Book Title: ' || V_TITLE);

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('Book not found');
END;
/
```

### Execute

```sql
EXEC DISPLAY_BOOK(201);
```

### Explanation

1. `P_BOOK_ID` receives the book ID.
2. `V_TITLE` stores the book title.
3. `%TYPE` uses the data type of the BOOK table's TITLE column.
4. `SELECT INTO` retrieves the title.
5. `DBMS_OUTPUT.PUT_LINE` displays the title.
6. `NO_DATA_FOUND` handles a book ID that does not exist.

**Note:** The output depends on the actual record stored in your BOOK table.

## 4.2 OUT Parameter

An OUT parameter is used to return a value from a procedure to the calling program.

- It returns information.
- The calling program must provide a variable to receive the value.
- It is useful when a procedure needs to return calculated or retrieved information.

### Example: Get Available Book Copies

```sql
CREATE OR REPLACE PROCEDURE GET_BOOK_STOCK(
    P_BOOK_ID IN NUMBER,
    P_COPIES OUT NUMBER
)
IS
BEGIN
    SELECT AVAILABLE_COPIES
    INTO P_COPIES
    FROM BOOK
    WHERE BOOK_ID = P_BOOK_ID;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        P_COPIES := -1;
END;
/
```

### Execute

```sql
DECLARE
    V_COPIES NUMBER;
BEGIN
    GET_BOOK_STOCK(201, V_COPIES);

    IF V_COPIES = -1 THEN
        DBMS_OUTPUT.PUT_LINE('Book not found');
    ELSE
        DBMS_OUTPUT.PUT_LINE(
            'Available Copies: ' || V_COPIES
        );
    END IF;
END;
/
```

### Explanation

- `P_BOOK_ID` receives the book ID.
- `P_COPIES` returns the available copies.
- `V_COPIES` receives the returned value.
- `-1` indicates that the book was not found.

## 4.3 IN OUT Parameter

An IN OUT parameter receives an initial value and returns a modified value.

It performs two operations:

1. Receives an input value.
2. Returns the modified value.

### Example: Calculate Discounted Price

```sql
CREATE OR REPLACE PROCEDURE APPLY_DISCOUNT(
    P_PRICE IN OUT NUMBER,
    P_DISCOUNT IN NUMBER
)
IS
BEGIN
    P_PRICE := P_PRICE -
               (P_PRICE * P_DISCOUNT / 100);
END;
/
```

### Execute

```sql
DECLARE
    V_PRICE NUMBER := 1000;
BEGIN
    APPLY_DISCOUNT(V_PRICE, 10);

    DBMS_OUTPUT.PUT_LINE(
        'Final Price: ' || V_PRICE
    );
END;
/
```

### Expected Output

```text
Final Price: 900
```

### Calculation

Original Price = 1000

Discount = 10%

Discount Amount = 1000 × 10 / 100 = 100

Final Price = 1000 - 100 = 900

### Difference Between Parameter Modes

| IN | OUT | IN OUT |
|---|---|---|
| Passes input value | Returns output value | Passes and returns a value |
| Used for receiving data | Used for sending data back | Used for both operations |
| Read-only within the procedure | Receives an output value | Can be modified |
| Example: Book ID | Example: Available copies | Example: Book price |

---

# 5. Procedure to Update Book Price

Procedures can perform database operations such as INSERT, UPDATE, and DELETE.

### Example: Update Book Price

```sql
CREATE OR REPLACE PROCEDURE UPDATE_BOOK_PRICE(
    P_BOOK_ID IN NUMBER,
    P_NEW_PRICE IN NUMBER
)
IS
BEGIN
    UPDATE BOOK
    SET PRICE = P_NEW_PRICE
    WHERE BOOK_ID = P_BOOK_ID;

    IF SQL%ROWCOUNT = 0 THEN
        DBMS_OUTPUT.PUT_LINE('Book not found');
    ELSE
        DBMS_OUTPUT.PUT_LINE(
            'Book Price Updated Successfully'
        );
    END IF;
END;
/
```

### Execute

```sql
EXEC UPDATE_BOOK_PRICE(201, 550);
```

### Verify the Updated Record

```sql
SELECT BOOK_ID, TITLE, PRICE
FROM BOOK
WHERE BOOK_ID = 201;
```

### Explanation

- The procedure receives the book ID and new price.
- UPDATE changes the price of the selected book.
- SQL%ROWCOUNT returns the number of rows affected by the most recent SQL statement.
- If zero rows are affected, the specified book ID does not exist.

### Save the Transaction

```sql
COMMIT;
```

**Important:** Check the updated record before committing the transaction.

---

# 6. Procedure to Insert a New Member

A procedure can be created to add new members to the library database.

### Example: Add a Member

```sql
CREATE OR REPLACE PROCEDURE ADD_MEMBER(
    P_ID IN NUMBER,
    P_NAME IN VARCHAR2,
    P_EMAIL IN VARCHAR2,
    P_PHONE IN VARCHAR2,
    P_TYPE IN VARCHAR2
)
IS
BEGIN
    INSERT INTO MEMBER (
        MEMBER_ID,
        MEMBER_NAME,
        EMAIL,
        PHONE,
        JOIN_DATE,
        MEMBER_TYPE
    )
    VALUES (
        P_ID,
        P_NAME,
        P_EMAIL,
        P_PHONE,
        SYSDATE,
        P_TYPE
    );

    DBMS_OUTPUT.PUT_LINE(
        'Member Added Successfully'
    );

EXCEPTION
    WHEN DUP_VAL_ON_INDEX THEN
        DBMS_OUTPUT.PUT_LINE(
            'Member ID Already Exists'
        );
END;
/
```

### Execute

```sql
EXEC ADD_MEMBER(
    106,
    'Kavin',
    'kavin@gmail.com',
    '9876543210',
    'STUDENT'
);
```

### Verify

```sql
SELECT *
FROM MEMBER
WHERE MEMBER_ID = 106;
```

### Save

```sql
COMMIT;
```

### Explanation

1. The procedure receives member details.
2. INSERT INTO adds a new record.
3. SYSDATE stores the current database date.
4. DUP_VAL_ON_INDEX handles duplicate unique or primary key values.
5. The message confirms whether the insertion was successful.

**Note:** Use a MEMBER_ID that is not already present in your table. The example assumes that the MEMBER table has the listed columns.

---

# 7. Creating a Function

A function is a stored PL/SQL program that must return a value.

The RETURN statement sends the result back to the calling program.

### General Syntax

```sql
CREATE OR REPLACE FUNCTION function_name
RETURN datatype
IS
    variable_name datatype;
BEGIN
    statements;

    RETURN value;
END;
/
```

### Explanation

- `CREATE OR REPLACE FUNCTION` creates or replaces a function.
- `RETURN datatype` specifies the type of value returned.
- `IS` begins the declaration section.
- Variables can be declared before BEGIN.
- `BEGIN` starts executable statements.
- `RETURN` sends the result back.
- `END` terminates the function.

---

# 8. Function to Calculate Discount

A function can calculate the discounted price of a book.

### Example

```sql
CREATE OR REPLACE FUNCTION CALCULATE_DISCOUNT(
    P_PRICE IN NUMBER,
    P_DISCOUNT IN NUMBER
)
RETURN NUMBER
IS
    V_FINAL_PRICE NUMBER;
BEGIN
    V_FINAL_PRICE :=
        P_PRICE - (P_PRICE * P_DISCOUNT / 100);

    RETURN V_FINAL_PRICE;
END;
/
```

### Execute

```sql
SELECT CALCULATE_DISCOUNT(1000, 10)
AS FINAL_PRICE
FROM DUAL;
```

### Expected Result

| FINAL_PRICE |
|---:|
| 900 |

### Explanation

- The function receives the original price.
- It receives the discount percentage.
- The calculation is performed using arithmetic operators.
- The RETURN statement returns the final price.
- DUAL is an Oracle built-in one-row table used to evaluate expressions.

---

# 9. Function to Get Book Price

A function can retrieve the price of a book using its Book ID.

### Example

```sql
CREATE OR REPLACE FUNCTION GET_BOOK_PRICE(
    P_BOOK_ID IN NUMBER
)
RETURN NUMBER
IS
    V_PRICE NUMBER;
BEGIN
    SELECT PRICE
    INTO V_PRICE
    FROM BOOK
    WHERE BOOK_ID = P_BOOK_ID;

    RETURN V_PRICE;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        RETURN -1;
END;
/
```

### Execute

```sql
SELECT GET_BOOK_PRICE(201) AS BOOK_PRICE
FROM DUAL;
```

### Explanation

1. The function receives a book ID.
2. SELECT INTO retrieves the corresponding price.
3. V_PRICE stores the retrieved amount.
4. RETURN sends the price back.
5. NO_DATA_FOUND handles a book ID that does not exist.

**Note:** The value -1 is used in this example to indicate that the book was not found.

---

# 10. Function to Calculate Total Stock Value

The library needs to know the total value of its book stock.

The total stock value is calculated using the following formula:

**Total Stock Value = Book Price × Total Copies**

### Example

```sql
CREATE OR REPLACE FUNCTION BOOK_STOCK_VALUE(
    P_BOOK_ID IN NUMBER
)
RETURN NUMBER
IS
    V_VALUE NUMBER;
BEGIN
    SELECT PRICE * TOTAL_COPIES
    INTO V_VALUE
    FROM BOOK
    WHERE BOOK_ID = P_BOOK_ID;

    RETURN V_VALUE;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        RETURN 0;
END;
/
```

### Execute

```sql
SELECT BOOK_STOCK_VALUE(201)
AS TOTAL_STOCK_VALUE
FROM DUAL;
```

### Example Calculation

Assume:

- Book Price = 500
- Total Copies = 10

Total Stock Value = 500 × 10

Total Stock Value = 5000

### Explanation

The function retrieves the book price and total copies, multiplies them, and returns the calculated stock value.

---

# 11. Function to Count Books in a Category

A function can count the number of books available in a particular category.

### Example

```sql
CREATE OR REPLACE FUNCTION COUNT_CATEGORY_BOOKS(
    P_CATEGORY_ID IN NUMBER
)
RETURN NUMBER
IS
    V_COUNT NUMBER;
BEGIN
    SELECT COUNT(*)
    INTO V_COUNT
    FROM BOOK
    WHERE CATEGORY_ID = P_CATEGORY_ID;

    RETURN V_COUNT;
END;
/
```

### Execute

```sql
SELECT COUNT_CATEGORY_BOOKS(1)
AS TOTAL_BOOKS
FROM DUAL;
```

### Explanation

- P_CATEGORY_ID receives the category ID.
- COUNT(*) counts matching book records.
- V_COUNT stores the result.
- RETURN sends the count to the calling program.

If no books match the category, COUNT(*) returns zero.

---

# 12. Calling a Procedure Inside a PL/SQL Block

A stored procedure can be called inside another PL/SQL program.

### Example

```sql
BEGIN
    DISPLAY_BOOK(201);
END;
/
```

### Explanation

- BEGIN starts the PL/SQL block.
- DISPLAY_BOOK calls the previously created procedure.
- The value 201 is passed as the book ID.
- END terminates the block.

This demonstrates code reusability because the procedure can be called without rewriting its internal SQL statements.

---

# 13. Viewing Procedures and Functions

Oracle provides data dictionary views to examine stored database objects.

## 13.1 Display All Procedures and Functions

```sql
SELECT OBJECT_NAME, OBJECT_TYPE, STATUS
FROM USER_OBJECTS
WHERE OBJECT_TYPE IN ('PROCEDURE', 'FUNCTION')
ORDER BY OBJECT_TYPE, OBJECT_NAME;
```

### Explanation

- USER_OBJECTS displays objects owned by the current user.
- OBJECT_NAME displays the program name.
- OBJECT_TYPE identifies the object as a procedure or function.
- STATUS indicates whether the object is valid or invalid.

## 13.2 View Procedure Source Code

```sql
SELECT TEXT
FROM USER_SOURCE
WHERE NAME = 'DISPLAY_BOOK'
AND TYPE = 'PROCEDURE'
ORDER BY LINE;
```

## 13.3 View Function Source Code

```sql
SELECT TEXT
FROM USER_SOURCE
WHERE NAME = 'CALCULATE_DISCOUNT'
AND TYPE = 'FUNCTION'
ORDER BY LINE;
```

These queries display the stored source code line by line.

---

# 14. Checking Compilation Errors

Sometimes a procedure or function may contain syntax errors or invalid references.

Oracle provides the SHOW ERRORS command in SQL*Plus to display compilation errors.

### Check Procedure Errors

```sql
SHOW ERRORS PROCEDURE DISPLAY_BOOK;
```

### Check Function Errors

```sql
SHOW ERRORS FUNCTION CALCULATE_DISCOUNT;
```

### Explanation

This command displays errors that occurred while compiling the stored program.

If the program has no compilation errors, SQL*Plus reports that there are no errors.

---

# 15. Dropping Procedures and Functions

DROP is used to remove a stored procedure or function from the database schema.

### Drop a Procedure

```sql
DROP PROCEDURE DISPLAY_BOOK;
```

### Drop a Function

```sql
DROP FUNCTION CALCULATE_DISCOUNT;
```

### Explanation

- DROP PROCEDURE removes the specified procedure.
- DROP FUNCTION removes the specified function.
- The program will no longer be available for execution after it is dropped.

**Warning:** Do not execute DROP commands unless you intend to remove the stored program.

---
