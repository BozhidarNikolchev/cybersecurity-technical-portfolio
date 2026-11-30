TRYHACKME ROOM: DATABASE SQL BASICS

==================================================
ROOM OVERVIEW
==================================================

This room introduces the fundamentals of databases and SQL.

Learning Objectives:
- Understand what data is and why it matters
- Explain what a database is and why it is used
- Understand what SQL is and what it is used for
- Identify tables, rows, and columns
- Write simple SQL queries to retrieve information

Skills Learned:
- Understanding what a database is
- Knowing what tables, rows, and columns are
- Asking simple questions using SQL
- Reading results returned by a database

SQL Queries Learned:
- SELECT
- FROM
- WHERE
- ORDER BY

==================================================
WHAT IS DATA?
==================================================

Data is information that can be stored, processed, and analyzed.

Examples:

- Names
- Email addresses
- Phone numbers
- Product information
- Login records
- Website activity logs

Example Data:

Name: Alice
Age: 25
Country: Sweden

Organizations rely on data to make decisions, track operations, and provide services.

==================================================
WHAT IS A DATABASE?
==================================================

A database is an organized collection of data.

Databases allow information to be:

- Stored
- Updated
- Retrieved
- Managed efficiently

Without databases, organizations would struggle to manage large amounts of information.

Examples:

- Banking systems
- Online stores
- Hospitals
- Schools
- Social media platforms
- Cybersecurity monitoring systems

==================================================
WHY DATABASES ARE IMPORTANT
==================================================

Databases help organizations:

- Store millions of records
- Search information quickly
- Reduce duplication
- Improve accuracy
- Support business operations

Example:

An online store may store:

- Customer details
- Orders
- Products
- Payment information

All of this information can be managed inside a database.

==================================================
WHAT IS SQL?
==================================================

SQL stands for:

Structured Query Language

SQL is the language used to communicate with databases.

Using SQL, users can:

- Retrieve data
- Filter data
- Sort data
- Update information
- Insert new records
- Delete records

Think of SQL as a way of asking questions about stored data.

==================================================
TABLES
==================================================

A database stores information inside tables.

Example Table: Employees

+----+-----------+---------+
| ID | Name      | Age     |
+----+-----------+---------+
| 1  | Alice     | 25      |
| 2  | Bob       | 30      |
| 3  | Charlie   | 22      |
+----+-----------+---------+

A table consists of:

- Columns
- Rows

==================================================
COLUMNS
==================================================

Columns define the type of information stored.

Example:

ID
Name
Age

Each column represents a specific category of data.

==================================================
ROWS
==================================================

Rows contain actual records.

Example:

| 1 | Alice | 25 |

This row represents one employee record.

Each row contains values for every column.

==================================================
VISUALIZING TABLES
==================================================

Columns:

ID | Name | Age

Rows:

1 | Alice   | 25
2 | Bob     | 30
3 | Charlie | 22

Columns describe data.

Rows store data.

==================================================
SELECT STATEMENT
==================================================

SELECT is used to choose what information to display.

Example:

SELECT Name
FROM Employees;

Result:

Alice
Bob
Charlie

Meaning:

Show the Name column from the Employees table.

==================================================
SELECT MULTIPLE COLUMNS
==================================================

Example:

SELECT Name, Age
FROM Employees;

Result:

Alice     25
Bob       30
Charlie   22

Meaning:

Display both Name and Age.

==================================================
SELECT ALL DATA
==================================================

Example:

SELECT *
FROM Employees;

The asterisk (*) means:

Show all columns.

Result:

ID    Name      Age
1     Alice     25
2     Bob       30
3     Charlie   22

==================================================
FROM STATEMENT
==================================================

FROM specifies which table contains the data.

Example:

SELECT *
FROM Employees;

Meaning:

Retrieve all information from the Employees table.

==================================================
WHERE STATEMENT
==================================================

WHERE filters records.

Example:

SELECT *
FROM Employees
WHERE Age = 25;

Result:

ID    Name    Age
1     Alice   25

Meaning:

Only display records where Age equals 25.

==================================================
ADDITIONAL WHERE EXAMPLES
==================================================

Greater Than:

SELECT *
FROM Employees
WHERE Age > 25;

Result:

Bob

Less Than:

SELECT *
FROM Employees
WHERE Age < 25;

Result:

Charlie

==================================================
ORDER BY STATEMENT
==================================================

ORDER BY sorts results.

Example:

SELECT *
FROM Employees
ORDER BY Age;

Result:

Charlie 22
Alice   25
Bob     30

Meaning:

Sort records from lowest age to highest age.

==================================================
DESCENDING SORT
==================================================

Example:

SELECT *
FROM Employees
ORDER BY Age DESC;

Result:

Bob     30
Alice   25
Charlie 22

Meaning:

Sort from highest age to lowest age.

==================================================
COMBINING SQL COMMANDS
==================================================

Example:

SELECT Name, Age
FROM Employees
WHERE Age > 22
ORDER BY Age DESC;

Process:

1. Select Name and Age
2. Use Employees table
3. Keep records where Age > 22
4. Sort results from highest to lowest age

Result:

Bob     30
Alice   25

==================================================
READING SQL QUERIES
==================================================

Example Query:

SELECT Name
FROM Employees
WHERE Age > 25
ORDER BY Name;

Translate into plain English:

Show employee names from the Employees table where age is greater than 25 and sort the results alphabetically.

Being able to translate SQL into plain language is an important skill.

==================================================
SQL IN CYBERSECURITY
==================================================

Security professionals frequently encounter databases when:

- Reviewing logs
- Conducting investigations
- Monitoring events
- Performing audits
- Analyzing user activity
- Investigating incidents

Examples:

- Searching failed logins
- Finding suspicious users
- Reviewing system events
- Examining application data

Understanding SQL helps analysts retrieve and investigate information efficiently.

==================================================
KEY TERMS
==================================================

Data
Information that can be stored and processed.

Database
An organized collection of data.

Table
A collection of related records.

Column
A category of information.

Row
A single record within a table.

SQL
Structured Query Language used to work with databases.

SELECT
Choose what data to display.

FROM
Choose where data comes from.

WHERE
Filter records.

ORDER BY
Sort records.

==================================================
ROOM SUMMARY
==================================================

This room introduced the basic concepts of databases and SQL.

Key concepts learned:

1. Data is valuable information.
2. Databases store and organize data.
3. SQL is used to communicate with databases.
4. Tables contain rows and columns.
5. SELECT retrieves data.
6. FROM specifies the table.
7. WHERE filters results.
8. ORDER BY sorts results.

These fundamentals form the basis for more advanced database management, data analysis, application security, and cybersecurity investigations.

Author: Bozhidar Nikolchev
Course: TryHackMe - Database SQL Basics
Category: Database Fundamentals
Status: Completed  