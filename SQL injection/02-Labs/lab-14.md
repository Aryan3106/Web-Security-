# Lab 14: Blind SQL Injection with Time Delays

## 1. Objective
Understand how Blind SQL Injection can be exploited using database response delays to identify vulnerabilities and extract information without relying on visible query results or error messages.

## 2. Vulnerability
The application is vulnerable to Blind SQL Injection because user-controlled input is directly included in SQL queries. Even when the application does not display database results or errors, an attacker can use time delays to determine whether an injected SQL condition has been executed.

## 3. How It Works

An attacker injects SQL statements that cause the database to pause execution for a specified duration.

For example, in Microsoft SQL Server:

```sql
'; WAITFOR DELAY '0:0:05'--
```

This statement instructs the database to wait for five seconds before continuing execution.

If the application response is delayed, it may indicate that the injected SQL statement was executed.

Attackers can also combine time delays with conditional statements to extract information character by character.

For example, a delay can be triggered only when a particular database condition evaluates to TRUE.

## 4. Impact
- Detection of Blind SQL Injection vulnerabilities.
- Extraction of sensitive database information through timing differences.
- Potential exposure of usernames and passwords.
- Unauthorized access to database information.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Avoid dynamically constructing SQL queries using user input.
- Apply proper input validation.
- Restrict database permissions.
- Monitor unusual database execution times and repeated requests.

## 6. Key Learning
Learned how time-based Blind SQL Injection uses database response delays as a signal to infer information, even when the application does not display query results or database errors.

## 7. Lab Status
**Completed — PortSwigger Web Security Academy**