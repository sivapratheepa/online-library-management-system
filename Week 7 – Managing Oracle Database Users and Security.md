
# Online Library Management System – Week 7

## Week 7 – Managing Oracle Database Users and Security

### 1. Introduction to Database Security

Database security refers to the methods and techniques used to protect a database from unauthorized access, modification, deletion and misuse.

In an Online Library Management System, important information such as member details, book records, issue transactions and return details must be protected.

For example:

- The administrator can create users and manage database objects.
- Library staff can insert and update book information.
- Library members or viewers can only view permitted information.
- Unauthorized users should not be allowed to modify or delete records.

Oracle Database provides security features such as users, passwords, privileges, roles and tablespaces to manage database access.

**Main Components of Oracle Database Security:**

1. Database Users
2. Password Management
3. Tablespaces
4. System Privileges
5. Object Privileges
6. Roles
7. GRANT Command
8. REVOKE Command
9. Account Locking and Unlocking

### 2. Database User

A database user is an account that allows a person or application to connect to an Oracle Database.

Every Oracle database user has a unique username and authentication method.

A user can own database objects such as:

- Tables
- Views
- Sequences
- Indexes
- Procedures
- Functions
- Triggers

For example, in the Online Library Management System, we can create three different users.

| Username | Responsibility |
|---|---|
| LIB_ADMIN | Manages database objects and permissions |
| LIB_STAFF | Manages library book information |
| LIB_VIEWER | Views permitted library information |

Each user should receive only the permissions required for their work.

### 2.1 Creating Database Users

The CREATE USER command is used to create a new database user.

**Syntax:**

```sql
CREATE USER username
IDENTIFIED BY password
DEFAULT TABLESPACE tablespace_name
TEMPORARY TABLESPACE temporary_tablespace;
```

**Explanation:**

- CREATE USER – Creates a new database account.
- username – Specifies the name of the user.
- IDENTIFIED BY – Specifies the user's password.
- DEFAULT TABLESPACE – Specifies the default storage location for permanent objects.
- TEMPORARY TABLESPACE – Specifies the temporary tablespace used for temporary operations.

**Example:**

```sql
CREATE USER LIB_ADMIN
IDENTIFIED BY LibAdmin123
DEFAULT TABLESPACE USERS
TEMPORARY TABLESPACE TEMP;

CREATE USER LIB_STAFF
IDENTIFIED BY LibStaff123
DEFAULT TABLESPACE USERS
TEMPORARY TABLESPACE TEMP;

CREATE USER LIB_VIEWER
IDENTIFIED BY LibView123
DEFAULT TABLESPACE USERS
TEMPORARY TABLESPACE TEMP;
```

**Expected Output:**

```text
User created.
User created.
User created.
```

Three database users are created successfully.

**Practical Application:**

- LIB_ADMIN manages the library database.
- LIB_STAFF manages book records and transactions.
- LIB_VIEWER accesses permitted information.

**Important Note:**

Run these commands while connected as an administrator in the correct pluggable database, such as XEPDB1 in Oracle Database 21c XE.

### 2.2 Checking Existing Users

The DBA_USERS data dictionary view stores information about database users.

**Syntax:**

```sql
SELECT username
FROM DBA_USERS;
```

**Example:**

```sql
SELECT USERNAME
FROM DBA_USERS
WHERE USERNAME IN
('LIB_ADMIN', 'LIB_STAFF', 'LIB_VIEWER');
```

**Explanation:**

This query displays the usernames of the specified library accounts.

**Expected Result:**

| USERNAME |
|---|
| LIB_ADMIN |
| LIB_STAFF |
| LIB_VIEWER |

The actual result depends on the users created in the database.

### 2.3 Granting Login Privileges

Creating a database user does not automatically provide permission to connect to the database.

The CREATE SESSION system privilege is required to establish a database session.

**Syntax:**

```sql
GRANT CREATE SESSION TO username;
```

**Example:**

```sql
GRANT CREATE SESSION TO LIB_ADMIN;
GRANT CREATE SESSION TO LIB_STAFF;
GRANT CREATE SESSION TO LIB_VIEWER;
```

**Expected Output:**

```text
Grant succeeded.
Grant succeeded.
Grant succeeded.
```

**Explanation:**

All three users are now permitted to connect to the database.

### 2.4 Granting Additional System Privileges

The administrator can grant additional privileges to users according to their responsibilities.

**Example:**

```sql
GRANT CREATE TABLE TO LIB_ADMIN;

GRANT CREATE VIEW TO LIB_ADMIN;

GRANT CREATE SEQUENCE TO LIB_ADMIN;

GRANT CREATE PROCEDURE TO LIB_ADMIN;

GRANT CREATE ROLE TO LIB_ADMIN;
```

**Explanation:**

| Privilege | Purpose |
|---|---|
| CREATE SESSION | Allows database login |
| CREATE TABLE | Allows creating tables |
| CREATE VIEW | Allows creating views |
| CREATE SEQUENCE | Allows creating sequences |
| CREATE PROCEDURE | Allows creating procedures |
| CREATE ROLE | Allows creating roles |

These privileges allow LIB_ADMIN to create and manage the specified objects in its own schema.

### 2.5 Connecting as a Database User

The CONNECT command is used in SQL*Plus to connect to another database account.

**Syntax:**

```sql
CONNECT username/password@hostname:port/service_name;
```

**Example:**

```sql
CONNECT LIB_ADMIN/LibAdmin123@localhost:1521/XEPDB1;
```

To check the currently connected user:

```sql
SHOW USER;
```

To check the current database container:

```sql
SHOW CON_NAME;
```

**Expected Output:**

```text
USER is "LIB_ADMIN"

CON_NAME
------------------------------
XEPDB1
```

### 2.6 Altering Database Users

The ALTER USER command is used to modify an existing database account.

It can be used to change passwords, lock accounts, unlock accounts and modify tablespace assignments.

**Syntax:**

```sql
ALTER USER username
IDENTIFIED BY new_password;
```

**Example 1: Changing Password**

```sql
ALTER USER LIB_STAFF
IDENTIFIED BY StaffNew123;
```

**Expected Output:**

```text
User altered.
```

**Example 2: Locking an Account**

```sql
ALTER USER LIB_VIEWER ACCOUNT LOCK;
```

This prevents the user from establishing new sessions.

**Example 3: Unlocking an Account**

```sql
ALTER USER LIB_VIEWER ACCOUNT UNLOCK;
```

This allows the account to connect again, provided other login requirements are satisfied.

### 2.7 Dropping Database Users

The DROP USER command is used to permanently remove a database user.

**Syntax:**

```sql
DROP USER username;
```

**Example:**

```sql
DROP USER LIB_VIEWER;
```

If the user owns database objects, Oracle may prevent the operation.

In that case, the CASCADE option can be used.

```sql
DROP USER LIB_VIEWER CASCADE;
```

**Explanation:**

- DROP USER removes the database account.
- CASCADE also removes objects owned by that user.
- This operation is destructive and should be performed only when authorized.

**Expected Output:**

```text
User dropped.
```

### 3. Tablespaces

A tablespace is a logical storage unit in an Oracle Database.

It stores database objects such as tables and indexes through their associated segments.

A permanent tablespace uses one or more physical datafiles to store database information.

**Importance of Tablespaces:**

- Organizes database storage.
- Helps manage available storage space.
- Separates different types of database objects.
- Supports database administration.
- Helps control where user objects are stored.

**Types of Tablespaces:**

1. Permanent Tablespace
2. Temporary Tablespace
3. Undo Tablespace

**1. Permanent Tablespace**

A permanent tablespace stores regular database objects such as tables and indexes.

Example: USERS.

**2. Temporary Tablespace**

A temporary tablespace stores temporary data used during operations such as sorting and certain join operations.

Example: TEMP.

**3. Undo Tablespace**

An undo tablespace stores undo information used for transaction rollback and read consistency.

### 3.1 Viewing Existing Tablespaces

The DBA_TABLESPACES data dictionary view provides information about database tablespaces.

**Example:**

```sql
SELECT TABLESPACE_NAME,
       STATUS,
       CONTENTS
FROM DBA_TABLESPACES
ORDER BY TABLESPACE_NAME;
```

**Explanation:**

- TABLESPACE_NAME – Displays the tablespace name.
- STATUS – Displays its status.
- CONTENTS – Indicates whether it is permanent, temporary or undo.

### 3.2 Creating a Tablespace

The CREATE TABLESPACE command is used to create a new permanent tablespace.

**Syntax:**

```sql
CREATE TABLESPACE tablespace_name
DATAFILE 'file_path'
SIZE size;
```

**Example:**

```sql
CREATE TABLESPACE LIBRARY_TS
DATAFILE 'C:\app\oracle\oradata\XE\XEPDB1\library_ts01.dbf'
SIZE 50M
AUTOEXTEND ON
NEXT 10M
MAXSIZE 500M;
```

**Explanation:**

- LIBRARY_TS – Name of the new tablespace.
- DATAFILE – Specifies the physical datafile location.
- SIZE 50M – Initial size is 50 MB.
- AUTOEXTEND ON – Allows the datafile to grow automatically.
- NEXT 10M – Specifies the next growth increment.
- MAXSIZE 500M – Sets the maximum size.

**Important Note:**

The datafile path must exist and be accessible to the Oracle database service. The example path is installation-specific. Check your actual Oracle datafile directory before executing the command.

### 3.3 Assigning a Default Tablespace

The ALTER USER command assigns a default tablespace to a database user.

**Example:**

```sql
ALTER USER LIB_ADMIN
DEFAULT TABLESPACE LIBRARY_TS;
```

**Explanation:**

New permanent objects created by LIB_ADMIN will use LIBRARY_TS by default, unless another tablespace is specified.

### 3.4 Assigning a Temporary Tablespace

A temporary tablespace is used for temporary database operations.

**Example:**

```sql
ALTER USER LIB_ADMIN
TEMPORARY TABLESPACE TEMP;
```

This assigns TEMP as the user's temporary tablespace.

### 3.5 Checking Datafile Information

The DBA_DATA_FILES view provides information about permanent tablespace datafiles.

**Example:**

```sql
SELECT TABLESPACE_NAME,
       FILE_NAME,
       BYTES / 1024 / 1024 AS SIZE_MB
FROM DBA_DATA_FILES
ORDER BY TABLESPACE_NAME;
```

**Explanation:**

- TABLESPACE_NAME – Displays the tablespace.
- FILE_NAME – Displays the physical datafile path.
- SIZE_MB – Displays the file size in megabytes.

### 3.6 Dropping a Tablespace

The DROP TABLESPACE command removes a tablespace from the database.

**Syntax:**

```sql
DROP TABLESPACE tablespace_name;
```

**Example:**

```sql
DROP TABLESPACE LIBRARY_TS
INCLUDING CONTENTS AND DATAFILES;
```

**Explanation:**

- DROP TABLESPACE removes the specified tablespace.
- INCLUDING CONTENTS removes the objects stored inside it.
- AND DATAFILES removes the associated physical datafiles.

**Warning:**

Only remove a tablespace created for practice after verifying that its contents are no longer needed. Never execute destructive storage commands in a shared or production database without authorization and a verified backup.

### 4. Database Privileges

A privilege is permission granted to a database user to perform a particular operation.

Oracle uses privileges to control what users can do inside a database.

For example:

- One user may create tables.
- Another user may only view records.
- Another user may insert and update book information.

**Types of Privileges:**

1. System Privileges
2. Object Privileges

### 4.1 System Privileges

System privileges allow users to perform database-level operations.

They are not restricted to a single table.

**Examples:**

| System Privilege | Purpose |
|---|---|
| CREATE SESSION | Allows users to connect to the database |
| CREATE TABLE | Allows users to create tables |
| CREATE VIEW | Allows users to create views |
| CREATE SEQUENCE | Allows users to create sequences |
| CREATE PROCEDURE | Allows users to create procedures |
| CREATE ROLE | Allows users to create roles |
| CREATE SYNONYM | Allows users to create private synonyms |

**Example:**

```sql
GRANT CREATE SESSION TO LIB_STAFF;

GRANT CREATE TABLE TO LIB_ADMIN;

GRANT CREATE VIEW TO LIB_ADMIN;
```

**Expected Output:**

```text
Grant succeeded.
```

### 4.2 Object Privileges

Object privileges allow users to perform specific operations on database objects owned by another user.

Objects include:

- Tables
- Views
- Sequences
- Procedures

**Common Object Privileges:**

| Privilege | Purpose |
|---|---|
| SELECT | Reads records |
| INSERT | Adds new records |
| UPDATE | Modifies existing records |
| DELETE | Removes records |
| REFERENCES | Allows referencing specified columns in foreign key constraints |
| EXECUTE | Executes procedures or functions |

**Example:**

```sql
GRANT SELECT ON BOOK TO LIB_STAFF;
```

This allows LIB_STAFF to retrieve records from the BOOK table owned by LIB_ADMIN.

### 4.3 Difference Between System and Object Privileges

| System Privileges | Object Privileges |
|---|---|
| Allow database-level operations. | Allow operations on specific objects. |
| Can apply to a user's own schema or other permitted database actions. | Apply to specified tables, views or other objects. |
| Example: CREATE TABLE. | Example: SELECT ON BOOK. |
| Usually granted by an administrator with appropriate authority. | Usually granted by the object owner or an authorized grantor. |

### 5. GRANT Command

The GRANT command is used to provide privileges or roles to database users.

It helps administrators control database access.

**Syntax for System Privileges:**

```sql
GRANT privilege_name
TO username;
```

**Example:**

```sql
GRANT CREATE SESSION TO LIB_STAFF;
```

**Syntax for Object Privileges:**

```sql
GRANT privilege_name
ON object_name
TO username;
```

**Example:**

```sql
GRANT SELECT ON BOOK TO LIB_STAFF;

GRANT INSERT ON BOOK TO LIB_STAFF;

GRANT UPDATE ON BOOK TO LIB_STAFF;
```

**Explanation:**

- SELECT allows reading book information.
- INSERT allows adding new books.
- UPDATE allows modifying existing book details.

### 5.1 Granting Multiple Privileges

Multiple privileges can be granted in one statement.

**Example:**

```sql
GRANT SELECT, INSERT, UPDATE
ON BOOK
TO LIB_STAFF;
```

This grants three object privileges on BOOK to LIB_STAFF.

### 5.2 Granting All Object Privileges

The ALL keyword can be used to grant all applicable object privileges on an object.

**Example:**

```sql
GRANT ALL ON BOOK TO LIB_STAFF;
```

This should be used carefully because it gives broader access than a user may require.

### 5.3 Grant Option

The WITH GRANT OPTION clause allows a user receiving an object privilege to grant that privilege to other users.

**Example:**

```sql
GRANT SELECT ON BOOK
TO LIB_STAFF
WITH GRANT OPTION;
```

LIB_STAFF can now grant the SELECT privilege on the BOOK object to another user.

Use this option only when delegation is required.

### 6. REVOKE Command

The REVOKE command is used to remove previously granted privileges or roles from users.

It helps administrators restrict database access when permissions are no longer required.

**Syntax:**

```sql
REVOKE privilege_name
ON object_name
FROM username;
```

**Example:**

```sql
REVOKE UPDATE ON BOOK
FROM LIB_STAFF;
```

**Explanation:**

This removes the UPDATE permission from LIB_STAFF on the BOOK table.

The user may still have other privileges, such as SELECT and INSERT.

### 6.1 Revoking Multiple Privileges

**Example:**

```sql
REVOKE INSERT, UPDATE
ON BOOK
FROM LIB_STAFF;
```

This removes INSERT and UPDATE permissions from LIB_STAFF.

**Important Note:**

REVOKE removes only the specified privilege or privileges. It does not automatically remove unrelated permissions.

### 7. Roles in Oracle Database

A role is a named collection of privileges that can be granted to one or more users.

Instead of granting privileges individually to every user, administrators can create roles and assign the required permissions to those roles.

For example, all library staff members may need permission to view and update book records.

A role named LIB_STAFF_ROLE can contain those privileges.

**Advantages of Roles:**

- Simplifies privilege management.
- Reduces repeated GRANT statements.
- Makes security administration easier.
- Supports different levels of database access.
- Allows common permissions to be assigned to multiple users.

**Types of Roles:**

1. Predefined Roles
2. User-Defined Roles

**Predefined Roles:**

Oracle provides predefined roles for common administrative purposes.

Examples include:

- CONNECT
- RESOURCE
- DBA

Their privileges and intended use depend on the Oracle version and configuration. Avoid using broad legacy roles for ordinary application accounts.

**User-Defined Roles:**

These are roles created by database administrators according to application requirements.

Examples:

- LIB_ADMIN_ROLE
- LIB_STAFF_ROLE
- LIB_VIEWER_ROLE

### 7.1 Creating Roles

The CREATE ROLE command is used to create a new role.

**Syntax:**

```sql
CREATE ROLE role_name;
```

**Example:**

```sql
CREATE ROLE LIB_STAFF_ROLE;

CREATE ROLE LIB_VIEWER_ROLE;
```

**Expected Output:**

```text
Role created.
Role created.
```

### 7.2 Granting Privileges to Roles

Privileges can be granted to a role instead of granting them individually to users.

**Example:**

```sql
GRANT SELECT, INSERT, UPDATE
ON BOOK
TO LIB_STAFF_ROLE;
```

Another example:

```sql
GRANT SELECT
ON MEMBER
TO LIB_VIEWER_ROLE;
```

**Explanation:**

- LIB_STAFF_ROLE receives SELECT, INSERT and UPDATE privileges on BOOK.
- LIB_VIEWER_ROLE receives only SELECT permission on MEMBER.

### 7.3 Granting Roles to Users

After creating a role and assigning privileges, the role can be granted to a database user.

**Syntax:**

```sql
GRANT role_name TO username;
```

**Example:**

```sql
GRANT LIB_STAFF_ROLE TO LIB_STAFF;

GRANT LIB_VIEWER_ROLE TO LIB_VIEWER;
```

Now the users can receive the permissions associated with their assigned roles.

### 7.4 Revoking Roles

The REVOKE command removes an assigned role from a user.

**Example:**

```sql
REVOKE LIB_STAFF_ROLE FROM LIB_STAFF;
```

After revocation, LIB_STAFF no longer receives privileges through that role.

However, privileges granted directly or through other roles may still remain.

### 7.5 Dropping Roles

The DROP ROLE command removes a role from the database.

**Syntax:**

```sql
DROP ROLE role_name;
```

**Example:**

```sql
DROP ROLE LIB_VIEWER_ROLE;
```

The role should no longer be assigned to users when it is dropped.

### 7.6 Checking Existing Roles

The DBA_ROLES data dictionary view displays database roles.

**Example:**

```sql
SELECT ROLE
FROM DBA_ROLES
ORDER BY ROLE;
```

To view roles granted to users:

```sql
SELECT GRANTEE,
       GRANTED_ROLE
FROM DBA_ROLE_PRIVS
WHERE GRANTEE LIKE 'LIB_%'
ORDER BY GRANTEE;
```

### 8. Data Dictionary Views for Security

Oracle provides data dictionary views to inspect users, roles and privileges.

These views are useful for database administrators.

**Important Security Views:**

| View | Purpose |
|---|---|
| DBA_USERS | Displays database user information |
| DBA_ROLES | Displays database roles |
| DBA_SYS_PRIVS | Displays system privileges |
| DBA_TAB_PRIVS | Displays object privileges |
| DBA_ROLE_PRIVS | Displays roles granted to users |
| DBA_TABLESPACES | Displays tablespace information |
| DBA_DATA_FILES | Displays permanent datafile information |
| USER_USERS | Displays information about the current user |
| USER_TAB_PRIVS | Displays object privileges accessible to the current user |

**Example 1: View Database Users**

```sql
SELECT USERNAME
FROM DBA_USERS;
```

**Example 2: View System Privileges**

```sql
SELECT GRANTEE,
       PRIVILEGE
FROM DBA_SYS_PRIVS
WHERE GRANTEE LIKE 'LIB_%';
```

**Example 3: View Object Privileges**

```sql
SELECT GRANTEE,
       OWNER,
       TABLE_NAME,
       PRIVILEGE
FROM DBA_TAB_PRIVS
WHERE GRANTEE LIKE 'LIB_%';
```

**Example 4: View Granted Roles**

```sql
SELECT GRANTEE,
       GRANTED_ROLE
FROM DBA_ROLE_PRIVS
WHERE GRANTEE LIKE 'LIB_%';
```

**Note:** DBA_* views generally require appropriate dictionary access. Ordinary users can inspect their own accessible information through USER_* and other permitted views.

### 9. Practical Implementation – Library Database Security

This section demonstrates how to apply database security to the Online Library Management System.

**Step 1: Create Library Users**

Connect as an administrator in XEPDB1.

```sql
CREATE USER LIB_ADMIN
IDENTIFIED BY LibAdmin123
DEFAULT TABLESPACE USERS
TEMPORARY TABLESPACE TEMP;

CREATE USER LIB_STAFF
IDENTIFIED BY LibStaff123
DEFAULT TABLESPACE USERS
TEMPORARY TABLESPACE TEMP;

CREATE USER LIB_VIEWER
IDENTIFIED BY LibView123
DEFAULT TABLESPACE USERS
TEMPORARY TABLESPACE TEMP;
```

**Step 2: Grant Login Privileges**

```sql
GRANT CREATE SESSION TO LIB_ADMIN;

GRANT CREATE SESSION TO LIB_STAFF;

GRANT CREATE SESSION TO LIB_VIEWER;
```

**Step 3: Grant Object Creation Privileges**

```sql
GRANT CREATE TABLE,
      CREATE VIEW,
      CREATE SEQUENCE,
      CREATE PROCEDURE,
      CREATE ROLE
TO LIB_ADMIN;
```

**Step 4: Connect as LIB_ADMIN**

```sql
CONNECT LIB_ADMIN/LibAdmin123@localhost:1521/XEPDB1;
```

Check the current user:

```sql
SHOW USER;
```

**Step 5: Create Sample Library Tables**

```sql
CREATE TABLE BOOK (
    BOOK_ID NUMBER PRIMARY KEY,
    TITLE VARCHAR2(100),
    AVAILABLE_COPIES NUMBER
);

CREATE TABLE MEMBER (
    MEMBER_ID NUMBER PRIMARY KEY,
    MEMBER_NAME VARCHAR2(100),
    EMAIL VARCHAR2(100)
);
```

**Step 6: Insert Sample Records**

```sql
INSERT INTO BOOK
VALUES (201, 'Database Systems', 5);

INSERT INTO BOOK
VALUES (202, 'Learning Oracle SQL', 3);

INSERT INTO MEMBER
VALUES (101, 'Arun', 'arun@example.com');

INSERT INTO MEMBER
VALUES (102, 'Meena', 'meena@example.com');

COMMIT;
```

**Step 7: Grant Object Privileges**

```sql
GRANT SELECT, INSERT, UPDATE
ON BOOK
TO LIB_STAFF;

GRANT SELECT
ON MEMBER
TO LIB_VIEWER;
```

**Step 8: Create Roles**

```sql
CREATE ROLE LIB_STAFF_ROLE;

CREATE ROLE LIB_VIEWER_ROLE;
```

**Step 9: Grant Privileges to Roles**

```sql
GRANT SELECT, INSERT, UPDATE
ON BOOK
TO LIB_STAFF_ROLE;

GRANT SELECT
ON MEMBER
TO LIB_VIEWER_ROLE;
```

**Step 10: Assign Roles to Users**

Run as an administrator with the necessary authority.

```sql
GRANT LIB_STAFF_ROLE TO LIB_STAFF;

GRANT LIB_VIEWER_ROLE TO LIB_VIEWER;
```

**Step 11: Test Staff Permissions**

```sql
CONNECT LIB_STAFF/LibStaff123@localhost:1521/XEPDB1;
```

Execute:

```sql
SELECT *
FROM LIB_ADMIN.BOOK;
```

If the SELECT privilege is available, the book records will be displayed.

Test INSERT:

```sql
INSERT INTO LIB_ADMIN.BOOK
VALUES (203, 'Python Programming', 4);
```

This should succeed if the INSERT privilege is still granted.

**Step 12: Test Viewer Permissions**

```sql
CONNECT LIB_VIEWER/LibView123@localhost:1521/XEPDB1;
```

Execute:

```sql
SELECT *
FROM LIB_ADMIN.MEMBER;
```

The viewer should be able to read member records.

Try an UPDATE:

```sql
UPDATE LIB_ADMIN.MEMBER
SET MEMBER_NAME = 'New Name'
WHERE MEMBER_ID = 101;
```

This should fail because LIB_VIEWER has only SELECT permission.

**Step 13: Revoke a Privilege**

Connect as LIB_ADMIN or another appropriately authorized grantor.

```sql
REVOKE UPDATE
ON BOOK
FROM LIB_STAFF;
```

This removes the direct UPDATE privilege from LIB_STAFF.

If UPDATE is also available through a role, the user may retain that permission until it is removed from the role as well.

**Step 14: Lock and Unlock the Viewer Account**

As an administrator:

```sql
ALTER USER LIB_VIEWER ACCOUNT LOCK;
```

To unlock:

```sql
ALTER USER LIB_VIEWER ACCOUNT UNLOCK;
```

---

### 10. Database Security Best Practices

Database security is important for protecting sensitive information and maintaining the reliability of an application.

The following practices should be followed:

**1. Use Strong Passwords**

Use passwords that contain uppercase letters, lowercase letters, numbers and special characters.

Avoid using simple passwords.

**2. Create Separate User Accounts**

Every database user should have a separate account.

Do not share administrator credentials with ordinary users.

**3. Follow the Principle of Least Privilege**

Grant only the permissions required to perform a particular task.

For example, a viewer should receive SELECT permission rather than UPDATE or DELETE permission.

**4. Use Roles**

Create roles to group commonly required privileges.

This makes user permission management easier.

**5. Lock Inactive Accounts**

Accounts that are no longer required should be locked according to the organization's security policy.

**6. Avoid Unnecessary Administrator Privileges**

Do not grant DBA or other broad administrative privileges to ordinary application users.

**7. Monitor Database Access**

Regularly review user accounts, granted privileges and database access.

**8. Take Regular Backups**

Back up important database information to protect against accidental deletion or system failure.

**9. Protect Sensitive Information**

Avoid exposing passwords and confidential member information to unauthorized users.

**10. Remove Unnecessary Privileges**

Revoke privileges when users change responsibilities or no longer require access.

### 11. Difference Between GRANT and REVOKE

| GRANT | REVOKE |
|---|---|
| Provides permissions to users. | Removes previously granted permissions. |
| Used to allow database operations. | Used to restrict database operations. |
| Increases the user's available access. | Removes specified access. |
| Example: GRANT SELECT ON BOOK TO LIB_STAFF; | Example: REVOKE SELECT ON BOOK FROM LIB_STAFF; |

### 12. Difference Between User and Role

| User | Role |
|---|---|
| Represents a database account. | Represents a collection of privileges. |
| Has a username and authentication method. | Has a role name. |
| Can connect to the database when authorized. | Is assigned to users or other roles. |
| Can own database objects. | Does not own objects in the same way as a schema user. |
| Example: LIB_STAFF. | Example: LIB_STAFF_ROLE. |

### 13. Common Oracle Security Errors

| Error Code | Meaning | Possible Reason |
|---|---|---|
| ORA-01920 | User name conflicts with another user or role name | Username already exists or conflicts with a role |
| ORA-01918 | User does not exist | Incorrect username |
| ORA-01031 | Insufficient privileges | User lacks the required permission |
| ORA-01950 | No privileges on tablespace | User has no quota on the required tablespace |
| ORA-00942 | Table or view does not exist | Object is missing or inaccessible |
| ORA-01017 | Invalid username/password | Incorrect login credentials |

**Example:**

If LIB_STAFF attempts to create a table without CREATE TABLE permission, Oracle may display:

```text
ORA-01031: insufficient privileges
```

The administrator must grant the required permission if the operation is authorized.

---

