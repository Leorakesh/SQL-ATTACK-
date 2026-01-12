# SQL-ATTACK-
Day 19 of 100 days Challenge ( SQL ATTACK )

Day 19 – SQL Injection Attacks
 Topic: SQL Injection (SQLi)

On Day 19, I explored SQL Injection attacks, one of the most critical and common web application vulnerabilities. SQL Injection occurs when user input is improperly validated or sanitized, allowing attackers to manipulate SQL queries and gain unauthorized access to databases.

 What is SQL Injection?

SQL Injection is a vulnerability where malicious SQL code is injected into input fields (such as login forms or URL parameters), causing the backend database to execute unintended queries.

 Why SQL Injection is Dangerous

 Bypasses authentication

 Exposes entire databases

 Allows data modification or deletion

 Can lead to full server compromise

 Enables privilege escalation

Example of Vulnerable Query
SELECT * FROM users WHERE username = '$username' AND password = '$password';


Malicious Input:

' OR '1'='1


Result: Authentication bypass due to always-true condition.

How SQL Injection Happens

No input validation

Direct use of user input in SQL queries

Lack of prepared statements

Poor backend security practices

 Prevention Techniques

Use Prepared Statements / Parameterized Queries

Validate and sanitize all user inputs

Implement least privilege for database users

Use ORMs and secure database APIs

Enable Web Application Firewalls (WAF)

 Tools Used for Practice

DVWA (Damn Vulnerable Web App)

Burp Suite

SQLMap

Kali Linux / Parrot OS
