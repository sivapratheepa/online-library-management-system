
# WEEK 13 – INTEGRATING THE DATABASE SYSTEM

**Subject:** RDBMS and Oracle PL/SQL  
**Project:** Online Library Management System  
**Database:** Oracle XE 21c  
**Practical Topic:** Integrating the Database System

---

# 1. Introduction to Database Integration

Database integration is the process of combining different database components, programming objects, and security features into one complete working application.

In a database application, different components perform different operations. Tables store information, SQL queries retrieve and modify data, PL/SQL programs perform logical operations, procedures execute reusable tasks, functions return calculated values, packages organize related programs, and triggers automate database activities.

When all these components work together, they form an integrated database system.

### Example

In an Online Library Management System:

- The BOOK table stores book information.
- The MEMBER table stores registered member details.
- The BOOK_ISSUE table stores book issue information.
- The BOOK_RETURN table stores returned book information.
- Procedures perform book issuing and returning operations.
- Functions calculate overdue fines.
- Triggers validate data and automate certain operations.
- Database users and privileges control access.

All these components must work together correctly to manage the library.

## 1.1 Objectives of Database Integration

1. Combine all database tables and relationships.
2. Integrate SQL queries with PL/SQL programs.
3. Execute stored procedures and functions.
4. Organize related programs using packages.
5. Automate database operations using triggers.
6. Manage users and database privileges.
7. Test the complete database application.
8. Verify data accuracy and consistency.

## 1.2 Importance of Database Integration

Database integration is important because:

- It connects different modules of an application.
- It avoids unnecessary duplication of database operations.
- It improves data consistency.
- It supports efficient data retrieval.
- It improves application security.
- It makes the system easier to maintain.
- It allows different database components to work as one system.

---

# 2. Components of Database Integration

The Online Library Management System integrates the following components.

| Component | Purpose |
|---|---|
| Database Tables | Store library information |
| Primary Keys | Uniquely identify records |
| Foreign Keys | Establish relationships between tables |
| SQL Queries | Insert, update, delete, and retrieve data |
| PL/SQL Blocks | Execute procedural database operations |
| Procedures | Perform reusable operations |
| Functions | Calculate and return values |
| Cursors | Process query results row by row |
| Exception Handling | Handle runtime errors |
| Packages | Group related procedures and functions |
| Triggers | Automatically execute database operations |
| Users and Privileges | Control database access |

### Integration Architecture

```text
          ONLINE LIBRARY MANAGEMENT SYSTEM
                         |
                         |
              DATABASE USER LOGIN
                         |
                         |
               DATABASE TABLES
                         |
          -----------------------------
          |             |             |
         BOOK         MEMBER       CATEGORY
          |             |             |
          -------- SQL QUERIES -------
                         |
                    PL/SQL BLOCKS
                         |
          -----------------------------
          |             |             |
      PROCEDURES     FUNCTIONS     CURSORS
          |             |             |
          -------- PACKAGES ----------
                         |
                      TRIGGERS
                         |
                 TRANSACTION CONTROL
                         |
                 REPORT GENERATION
```

---

# 3. Understanding the Database Structure

The first step in integration is identifying all existing tables and understanding their relationships.

The Online Library Management System contains the following major tables.

| Table Name | Purpose |
|---|---|
| BOOK | Stores book details, prices, and available copies |
| MEMBER | Stores registered library members |
| AUTHOR | Stores author information |
| CATEGORY | Stores book categories |
| PUBLISHER | Stores publisher details |
| BOOK_ISSUE | Stores book issue transactions |
| BOOK_RETURN | Stores book return and fine details |

## 3.1 Viewing Existing Tables

The USER_TABLES data dictionary view displays tables owned by the current database user.

```sql
SELECT TABLE_NAME
FROM USER_TABLES
ORDER BY TABLE_NAME;
```

## 3.2 Verifying Table Structure

The DESC command displays the structure of a table.

```sql
DESC BOOK;
```

```sql
DESC MEMBER;
```

```sql
DESC AUTHOR;
```

```sql
DESC CATEGORY;
```

```sql
DESC PUBLISHER;
```

```sql
DESC BOOK_ISSUE;
```

```sql
DESC BOOK_RETURN;
```

## 3.3 Viewing Table Relationships

Primary keys and foreign keys connect related tables.

The following query displays constraints belonging to the current user's tables.

```sql
SELECT
    TABLE_NAME,
    CONSTRAINT_NAME,
    CONSTRAINT_TYPE,
    STATUS
FROM USER_CONSTRAINTS
ORDER BY TABLE_NAME, CONSTRAINT_TYPE;
```

### Common Constraint Types

| Constraint | Meaning |
|---|---|
| P | Primary Key |
| R | Foreign Key |
| U | Unique |
| C | Check |
| V | View-related check option |

### Importance of Relationships

For example:

- A book belongs to a category.
- A book can be associated with an author.
- A member can issue multiple books.
- An issue transaction can have a corresponding return record.

Foreign keys help maintain relationships between these records.

---

# 4. Integrating SQL Operations

SQL is used to manage the data stored in database tables.

The four basic DML operations are:

1. INSERT
2. SELECT
3. UPDATE
4. DELETE

These operations form the foundation of the Online Library Management System.

## 4.1 Inserting a New Book

The INSERT command adds a new book record.

```sql
INSERT INTO BOOK
(
    BOOK_ID,
    ISBN,
    TITLE,
    CATEGORY_ID,
    AUTHOR_ID,
    PUBLISHER_ID,
    PRICE,
    TOTAL_COPIES,
    AVAILABLE_COPIES
)
VALUES
(
    501,
    'ISBN501',
    'Oracle PL/SQL',
    1,
    2,
    1,
    650,
    10,
    10
);
```

### Explanation

- INSERT INTO specifies the table.
- Column names identify the fields receiving values.
- VALUES provides the information to insert.
- BOOK_ID identifies the new book.
- TITLE stores the book name.
- PRICE stores the book price.
- TOTAL_COPIES stores the total number of copies.
- AVAILABLE_COPIES stores the number of copies currently available.

**Important:** The example assumes these column names and data types exist in your BOOK table. Check the table structure and foreign key values before executing it.

## 4.2 Displaying Book Records

The SELECT command retrieves information from a table.

```sql
SELECT *
FROM BOOK;
```

To display selected columns:

```sql
SELECT BOOK_ID, TITLE, PRICE
FROM BOOK;
```

## 4.3 Updating Book Price

The UPDATE command modifies existing records.

```sql
UPDATE BOOK
SET PRICE = 700
WHERE BOOK_ID = 501;
```

### Explanation

- UPDATE identifies the table.
- SET specifies the new value.
- WHERE identifies the record to update.
- Only the book with ID 501 is updated.

## 4.4 Searching Books by Category

JOIN combines records from related tables.

```sql
SELECT
    B.BOOK_ID,
    B.TITLE,
    C.CATEGORY_NAME
FROM BOOK B
JOIN CATEGORY C
ON B.CATEGORY_ID = C.CATEGORY_ID;
```

### Explanation

- BOOK is given the alias B.
- CATEGORY is given the alias C.
- The JOIN condition connects both tables.
- The result displays book names with their category names.

## 4.5 Displaying Available Books

```sql
SELECT
    BOOK_ID,
    TITLE,
    AVAILABLE_COPIES
FROM BOOK
WHERE AVAILABLE_COPIES > 0;
```

### Expected Result

The query displays only those books that have one or more available copies.

## 4.6 Saving Database Changes

The COMMIT command permanently saves the current transaction.

```sql
COMMIT;
```

The ROLLBACK command cancels uncommitted transaction changes.

```sql
ROLLBACK;
```

**Note:** Use COMMIT after checking that the database changes are correct.

---

# 5. Integrating PL/SQL Programs

PL/SQL combines SQL statements with programming features.

It allows developers to use:

- Variables
- Conditions
- Loops
- Cursors
- Exception handling
- SQL statements

### General PL/SQL Structure

```sql
DECLARE
    -- Declaration section
    V_NAME VARCHAR2(50);

BEGIN
    -- Executable section
    DBMS_OUTPUT.PUT_LINE('Library System');

EXCEPTION
    -- Exception handling section
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('An error occurred');

END;
/
```

### Explanation

1. DECLARE is used to declare variables.
2. BEGIN starts the executable section.
3. SQL and PL/SQL statements are written inside BEGIN and END.
4. EXCEPTION handles runtime errors.
5. END terminates the block.
6. The slash submits the block in SQL*Plus.

### Example: Display Book Details

```sql
SET SERVEROUTPUT ON;

DECLARE
    V_TITLE BOOK.TITLE%TYPE;
    V_PRICE BOOK.PRICE%TYPE;
BEGIN
    SELECT TITLE, PRICE
    INTO V_TITLE, V_PRICE
    FROM BOOK
    WHERE BOOK_ID = 501;

    DBMS_OUTPUT.PUT_LINE('Book Name: ' || V_TITLE);
    DBMS_OUTPUT.PUT_LINE('Book Price: ' || V_PRICE);

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('Book not found');

    WHEN TOO_MANY_ROWS THEN
        DBMS_OUTPUT.PUT_LINE('Multiple records found');
END;
/
```

### Explanation

The program retrieves the title and price of a book using its ID and displays the information.

---

# 6. Integrating Stored Procedures

A procedure is a named PL/SQL program that performs a specific task.

Procedures are useful for repetitive database operations.

### Example: Create a Procedure to Display Book Details

```sql
CREATE OR REPLACE PROCEDURE DISPLAY_BOOK(
    P_ID IN NUMBER
)
AS
BEGIN
    FOR R IN
    (
        SELECT BOOK_ID, TITLE, PRICE
        FROM BOOK
        WHERE BOOK_ID = P_ID
    )
    LOOP
        DBMS_OUTPUT.PUT_LINE('Book ID: ' || R.BOOK_ID);
        DBMS_OUTPUT.PUT_LINE('Book Name: ' || R.TITLE);
        DBMS_OUTPUT.PUT_LINE('Price: ' || R.PRICE);
    END LOOP;
END;
/
```

### Execute the Procedure

```sql
EXEC DISPLAY_BOOK(501);
```

### Explanation

- DISPLAY_BOOK is the procedure name.
- P_ID receives the book ID.
- The SELECT statement retrieves matching information.
- The cursor FOR loop processes the returned records.
- DBMS_OUTPUT.PUT_LINE displays the details.

### Example Output

```text
Book ID: 501
Book Name: Oracle PL/SQL
Price: 650
```

The exact output depends on the values stored in the BOOK table.

### Advantages of Procedures

1. They reduce repeated SQL code.
2. They support code reusability.
3. They organize database operations.
4. They simplify application development.
5. They help control access to database operations.

---

# 7. Integrating Functions

A function is a named PL/SQL program that returns a value.

Functions are commonly used for calculations and retrieving information.

### Example: Fine Calculation Function

Assume the library charges ₹5 for every overdue day.

```sql
CREATE OR REPLACE FUNCTION CALCULATE_FINE(
    P_DAYS IN NUMBER
)
RETURN NUMBER
AS
BEGIN
    RETURN GREATEST(P_DAYS, 0) * 5;
END;
/
```

### Execute the Function

```sql
SELECT CALCULATE_FINE(5) AS FINE_AMOUNT
FROM DUAL;
```

### Expected Output

```text
FINE_AMOUNT
-----------
25
```

### Explanation

The function receives the number of overdue days.

GREATEST(P_DAYS, 0) ensures that a negative number of days is treated as zero.

The function multiplies the overdue days by ₹5 and returns the result.

### Fine Calculation

Fine = Overdue Days × Fine Per Day

Fine = 5 × 5

Fine = ₹25

### Another Example: Calculate Fine for Different Days

```sql
SELECT
    CALCULATE_FINE(2) AS FINE_FOR_2_DAYS,
    CALCULATE_FINE(5) AS FINE_FOR_5_DAYS,
    CALCULATE_FINE(10) AS FINE_FOR_10_DAYS
FROM DUAL;
```

### Expected Values

| Overdue Days | Fine |
|---:|---:|
| 2 | ₹10 |
| 5 | ₹25 |
| 10 | ₹50 |

---

# 8. Integrating Packages

A package is a database object that groups related procedures, functions, variables, and other program elements.

Packages help organize large PL/SQL applications.

A package contains two parts:

1. Package Specification
2. Package Body

## 8.1 Package Specification

The package specification declares the procedures and functions available to users of the package.

### Example

```sql
CREATE OR REPLACE PACKAGE BOOK_PKG
AS
    PROCEDURE DISPLAY_BOOK(P_ID NUMBER);

    FUNCTION GET_BOOK_NAME(P_ID NUMBER)
    RETURN VARCHAR2;

END BOOK_PKG;
/
```

### Explanation

- BOOK_PKG is the package name.
- DISPLAY_BOOK is a procedure declaration.
- GET_BOOK_NAME is a function declaration.
- The specification defines the public interface.

## 8.2 Package Body

The package body contains the actual implementation of the declared programs.

```sql
CREATE OR REPLACE PACKAGE BODY BOOK_PKG
AS

    PROCEDURE DISPLAY_BOOK(P_ID NUMBER)
    IS
    BEGIN
        FOR R IN
        (
            SELECT BOOK_ID, TITLE, PRICE
            FROM BOOK
            WHERE BOOK_ID = P_ID
        )
        LOOP
            DBMS_OUTPUT.PUT_LINE(
                'Book ID: ' || R.BOOK_ID
            );

            DBMS_OUTPUT.PUT_LINE(
                'Book Name: ' || R.TITLE
            );

            DBMS_OUTPUT.PUT_LINE(
                'Price: ' || R.PRICE
            );
        END LOOP;
    END DISPLAY_BOOK;


    FUNCTION GET_BOOK_NAME(P_ID NUMBER)
    RETURN VARCHAR2
    IS
        V_NAME VARCHAR2(100);
    BEGIN
        SELECT TITLE
        INTO V_NAME
        FROM BOOK
        WHERE BOOK_ID = P_ID;

        RETURN V_NAME;

    EXCEPTION
        WHEN NO_DATA_FOUND THEN
            RETURN 'Book not found';
    END GET_BOOK_NAME;

END BOOK_PKG;
/
```

## 8.3 Executing Package Procedure

```sql
EXEC BOOK_PKG.DISPLAY_BOOK(501);
```

## 8.4 Executing Package Function

```sql
SELECT BOOK_PKG.GET_BOOK_NAME(501)
AS BOOK_NAME
FROM DUAL;
```

### Advantages of Packages

1. They group related programs.
2. They improve code organization.
3. They support modular programming.
4. They simplify application maintenance.
5. They provide a common interface for related operations.

---

# 9. Integrating Database Triggers

A trigger is a stored PL/SQL program that automatically executes when a specified database event occurs.

Triggers can execute when INSERT, UPDATE, or DELETE operations take place.

### Types of Triggers

| Trigger Type | Purpose |
|---|---|
| BEFORE Trigger | Executes before the database operation |
| AFTER Trigger | Executes after the database operation |
| Row-Level Trigger | Executes once for each affected row |
| Statement-Level Trigger | Executes once for the entire SQL statement |

### Example: Validate Book Price

```sql
CREATE OR REPLACE TRIGGER CHECK_BOOK_PRICE
BEFORE INSERT ON BOOK
FOR EACH ROW
BEGIN
    IF :NEW.PRICE <= 0 THEN
        RAISE_APPLICATION_ERROR(
            -20001,
            'Invalid book price'
        );
    END IF;
END;
/
```

### Explanation

- CREATE TRIGGER creates the trigger.
- BEFORE INSERT means it executes before inserting a record.
- ON BOOK specifies the table.
- FOR EACH ROW makes it a row-level trigger.
- :NEW refers to the new record being inserted.
- RAISE_APPLICATION_ERROR displays a user-defined error.

### Example: Valid Insert

```sql
INSERT INTO BOOK
(
    BOOK_ID,
    ISBN,
    TITLE,
    CATEGORY_ID,
    AUTHOR_ID,
    PUBLISHER_ID,
    PRICE,
    TOTAL_COPIES,
    AVAILABLE_COPIES
)
VALUES
(
    502,
    'ISBN502',
    'Database Programming',
    1,
    2,
    1,
    500,
    5,
    5
);
```

This record passes the price validation if its other constraints are also satisfied.

### Example: Invalid Insert

```sql
INSERT INTO BOOK
(
    BOOK_ID,
    ISBN,
    TITLE,
    CATEGORY_ID,
    AUTHOR_ID,
    PUBLISHER_ID,
    PRICE,
    TOTAL_COPIES,
    AVAILABLE_COPIES
)
VALUES
(
    503,
    'ISBN503',
    'Invalid Price Book',
    1,
    2,
    1,
    -100,
    5,
    5
);
```

### Expected Error

```text
ORA-20001: Invalid book price
```

### Advantages of Triggers

1. They automate database operations.
2. They validate data automatically.
3. They help maintain data consistency.
4. They can record changes for auditing.
5. They reduce the need to repeat validation logic in every application program.

**Important:** A trigger should be used carefully. Too many triggers can make database operations difficult to understand and troubleshoot.

---

# 10. Integrating Database User Management

Database user management provides controlled access to the library database.

Different users may require different permissions.

For example:

- Administrator: Manages database objects and users.
- Librarian: Adds books, registers members, and manages issue transactions.
- Read-only user: Views book and member information.

## 10.1 Creating a Library User

```sql
CREATE USER LIBRARY IDENTIFIED BY library123;
```

This creates a user named LIBRARY.

**Note:** Execute user creation with an account that has the required administrative privilege. For practice, use a non-production account and a strong password.

## 10.2 Granting Basic Privileges

```sql
GRANT CREATE SESSION,
      CREATE TABLE,
      CREATE PROCEDURE,
      CREATE TRIGGER
TO LIBRARY;
```

### Explanation

- CREATE SESSION allows the user to connect.
- CREATE TABLE allows table creation.
- CREATE PROCEDURE allows creation of procedures and functions.
- CREATE TRIGGER allows trigger creation on eligible tables owned by the user.

## 10.3 Granting Object Privileges

A database owner can grant access to a table.

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON BOOK
TO LIBRARY;
```

### Explanation

| Privilege | Purpose |
|---|---|
| SELECT | Read records |
| INSERT | Add records |
| UPDATE | Modify records |
| DELETE | Remove records |

## 10.4 Verifying Database Users

```sql
SELECT USERNAME
FROM ALL_USERS
WHERE USERNAME = 'LIBRARY';
```

## 10.5 Verifying Granted Privileges

```sql
SELECT GRANTEE, PRIVILEGE
FROM DBA_SYS_PRIVS
WHERE GRANTEE = 'LIBRARY';
```

The DBA_SYS_PRIVS view generally requires suitable dictionary access. A user without permission can use the appropriate USER or ALL views for the information available to them.

### Importance of User Management

1. Prevents unauthorized access.
2. Protects sensitive information.
3. Separates administrative and application responsibilities.
4. Provides controlled access to tables.
5. Improves database security.

**Important:** Create application tables and triggers under the application schema, not SYS. Grant only the privileges required by each user.

---

# 11. Complete Library Management Workflow

The integration of all components can be understood through the normal workflow of a library.

## Step 1: Database User Login

The authorized user connects to the Oracle database.

## Step 2: Book Registration

The librarian inserts new book details into the BOOK table.

## Step 3: Member Registration

New members are registered and stored in the MEMBER table.

## Step 4: Book Search

SQL queries retrieve books based on title, category, author, or availability.

## Step 5: Book Issue

The system checks the member and book details.

It verifies that the book has available copies before creating an issue transaction.

## Step 6: Availability Update

After a successful issue, the available copy count is reduced.

## Step 7: Book Return

When a member returns a book, the system records the return information.

## Step 8: Fine Calculation

A function calculates the overdue fine based on the number of overdue days.

## Step 9: Transaction Verification

The librarian verifies the issue, return, and stock information.

## Step 10: Report Generation

The system generates reports about:

- Available books
- Issued books
- Returned books
- Overdue books
- Registered members
- Fine details

### Workflow Diagram

```text
             START
               |
               v
          USER LOGIN
               |
               v
        REGISTER MEMBER
               |
               v
         SEARCH BOOK
               |
               v
       CHECK AVAILABILITY
               |
          -------------
          |           |
       Available   Not Available
          |           |
          v           v
       ISSUE BOOK   DISPLAY MESSAGE
          |
          v
     UPDATE BOOK STOCK
          |
          v
      RETURN THE BOOK
          |
          v
      CALCULATE FINE
          |
          v
     UPDATE RETURN DATA
          |
          v
      GENERATE REPORT
          |
          v
           END
```

---

# 12. Integrating Book Issue and Return Operations

Book issue and return operations are important parts of the library application.

They involve multiple database tables and must maintain consistent information.

## 12.1 Book Issue Process

A book issue operation generally involves:

1. Checking whether the member exists.
2. Checking whether the book exists.
3. Checking whether copies are available.
4. Inserting an issue transaction.
5. Reducing the available copy count.
6. Saving the transaction.

### Example: Check Available Copies

```sql
SELECT AVAILABLE_COPIES
FROM BOOK
WHERE BOOK_ID = 501;
```

### Example: Update Available Copies

```sql
UPDATE BOOK
SET AVAILABLE_COPIES = AVAILABLE_COPIES - 1
WHERE BOOK_ID = 501
AND AVAILABLE_COPIES > 0;
```

Check the affected row count to confirm whether a copy was successfully reserved.

```sql
BEGIN
    UPDATE BOOK
    SET AVAILABLE_COPIES = AVAILABLE_COPIES - 1
    WHERE BOOK_ID = 501
    AND AVAILABLE_COPIES > 0;

    IF SQL%ROWCOUNT = 1 THEN
        DBMS_OUTPUT.PUT_LINE('Book copy reserved');
    ELSE
        DBMS_OUTPUT.PUT_LINE('Book not available');
    END IF;
END;
/
```

**Note:** This example only demonstrates the stock update. A complete issue procedure must also validate the member, insert the BOOK_ISSUE record, handle errors, and ensure that all changes succeed or are rolled back together.

## 12.2 Book Return Process

The book return operation generally involves:

1. Identifying the issue transaction.
2. Recording the return date.
3. Calculating overdue days.
4. Calculating the fine.
5. Updating the issue status.
6. Increasing the available copy count.

### Example: Calculate Overdue Days

```sql
SELECT GREATEST(
    TRUNC(SYSDATE) - TRUNC(DATE_DUE),
    0
) AS OVERDUE_DAYS
FROM BOOK_ISSUE
WHERE ISSUE_ID = 1001;
```

**Note:** This assumes that the BOOK_ISSUE table contains a DATE_DUE column and that the issue ID exists.

### Example: Calculate Fine

```sql
SELECT CALCULATE_FINE(5) AS FINE_AMOUNT
FROM DUAL;
```

### Example: Increase Available Copies

```sql
UPDATE BOOK
SET AVAILABLE_COPIES = AVAILABLE_COPIES + 1
WHERE BOOK_ID = 501;
```

A complete return operation must also prevent the same issue from being returned more than once.

---

# 13. System Testing and Verification

Testing is the process of checking whether all components of the database application work correctly.

After integrating the database objects, each module must be tested.

## 13.1 Test Cases

| Test Case | Expected Result |
|---|---|
| Add a new book | Book record inserted successfully |
| Register a member | Member details stored |
| Search books | Matching book details displayed |
| Update book price | Price changed successfully |
| Issue a book | Issue record created and stock updated |
| Return a book | Return record created and issue status updated |
| Calculate fine | Correct fine amount returned |
| Execute package | Related procedure or function executes |
| Trigger validation | Invalid data rejected automatically |
| User login | Authorized user connects successfully |
| Privilege verification | User can perform permitted operations only |
| Generate report | Correct records displayed |

## 13.2 Verifying Book Records

```sql
SELECT *
FROM BOOK
ORDER BY BOOK_ID;
```

## 13.3 Verifying Member Records

```sql
SELECT *
FROM MEMBER
ORDER BY MEMBER_ID;
```

## 13.4 Verifying Issue Records

```sql
SELECT *
FROM BOOK_ISSUE
ORDER BY ISSUE_ID;
```

## 13.5 Verifying Return Records

```sql
SELECT *
FROM BOOK_RETURN
ORDER BY RETURN_ID;
```

**Note:** Use the actual column names from your database. The example assumes ISSUE_ID and RETURN_ID exist.

## 13.6 Checking Stored Objects

```sql
SELECT
    OBJECT_NAME,
    OBJECT_TYPE,
    STATUS
FROM USER_OBJECTS
WHERE OBJECT_TYPE IN
(
    'PROCEDURE',
    'FUNCTION',
    'PACKAGE',
    'PACKAGE BODY',
    'TRIGGER'
)
ORDER BY OBJECT_TYPE, OBJECT_NAME;
```

A VALID status indicates that the object compiled successfully.

---

# 14. Database Error Handling and Troubleshooting

During integration, errors may occur because of incorrect SQL statements, missing tables, invalid data, or insufficient privileges.

Common Oracle errors include:

| Error | Meaning | Possible Solution |
|---|---|---|
| ORA-00942 | Table or view does not exist | Check table name and schema permissions |
| ORA-00001 | Unique constraint violated | Use a unique primary key value |
| ORA-02291 | Parent key not found | Insert the referenced parent record first |
| ORA-02292 | Child records exist | Check dependent records before deleting |
| ORA-01403 | No data found | Check whether the requested record exists |
| ORA-01422 | Exact fetch returns more than requested number of rows | Check the SELECT INTO query |
| ORA-04098 | Trigger is invalid | Check trigger compilation errors |
| ORA-01031 | Insufficient privileges | Request the required permission |
| ORA-06512 | Error location in a PL/SQL call stack | Inspect the related PL/SQL statement |

## 14.1 Checking Procedure Errors

```sql
SHOW ERRORS PROCEDURE DISPLAY_BOOK;
```

## 14.2 Checking Function Errors

```sql
SHOW ERRORS FUNCTION CALCULATE_FINE;
```

## 14.3 Checking Trigger Errors

```sql
SHOW ERRORS TRIGGER CHECK_BOOK_PRICE;
```

## 14.4 Checking Package Errors

```sql
SHOW ERRORS PACKAGE BOOK_PKG;
```

```sql
SHOW ERRORS PACKAGE BODY BOOK_PKG;
```

