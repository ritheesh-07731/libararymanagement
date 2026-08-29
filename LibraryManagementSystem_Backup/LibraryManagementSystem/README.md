========================================================
          LIBRARY MANAGEMENT SYSTEM
========================================================

1. PROJECT DESCRIPTION
----------------------
The Library Management System is a Java Swing desktop
application developed to manage books, members, borrowing,
returning, transactions, and library records.

2. TECHNOLOGIES USED
--------------------
Programming Language : Java 17
GUI                  : Java Swing
Database             : MySQL 8.0
Database Connectivity: JDBC
Build Tool           : Apache Maven
IDE                  : Visual Studio Code / IntelliJ IDEA
                       / Eclipse

3. MAIN FEATURES
----------------
- Administrator Login
- Dashboard
- Book Management
- Member Management
- Borrow Book
- Return Book
- Transaction Management
- Fine Calculation (if implemented)
- Reports
- CSV Export (if implemented)
- Logout

4. PROJECT STRUCTURE
--------------------

LibraryManagementSystem_Final/
|
|-- LibraryManagementSystem-1.0.jar
|
|-- Database/
|   |-- library_db.sql
|
|-- Documentation/
|   |-- Library_Management_System_Report.pdf
|
|-- Screenshots/
|
|-- README.txt

5. DATABASE SETUP
-----------------
1. Install MySQL 8.0.
2. Open MySQL Workbench.
3. Create/import the library database.
4. Execute library_db.sql.
5. Verify that the required tables are created.

Main tables:
- admins
- books
- members
- transactions

6. RUNNING THE APPLICATION
--------------------------

Make sure MySQL Server is running.

Open Command Prompt or PowerShell in the folder
containing the JAR and run:

java -jar LibraryManagementSystem-1.0.jar

7. LOGIN
--------

Use the administrator credentials configured in the
database.

8. BOOK MANAGEMENT
------------------
The administrator can:
- Add books
- Update books
- Delete books
- Search books
- View available copies

9. MEMBER MANAGEMENT
--------------------
The administrator can:
- Add members
- Update members
- Delete members
- Search members

10. BORROW AND RETURN
---------------------
The administrator can borrow books for registered
members and return previously borrowed books.

The system updates book availability and transaction
information automatically.

11. TRANSACTIONS
----------------
The system maintains transaction information including
book, member, issue date, return date, and status.

12. DASHBOARD
-------------
The dashboard displays important library statistics,
including books, members, availability, borrowed copies,
and transactions.

13. DOCUMENTATION
-----------------
The complete project documentation is available in:

Documentation/
Library_Management_System_Report.pdf

14. DATABASE BACKUP
-------------------
The database backup is available in:

Database/
library_db.sql

========================================================
                    END OF README
========================================================