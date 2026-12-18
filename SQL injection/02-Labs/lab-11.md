# Lab 11: Blind SQL Injection with Conditional Responses

## 1. Objective
Understand how Blind SQL Injection can be used to extract information from a database by observing changes in application responses rather than directly viewing query results.

## 2. Vulnerability
The application is vulnerable to Blind SQL Injection when user input is included in SQL queries without proper parameterization. Unlike regular SQL Injection, the application does not directly display database results or errors. Instead, its response changes depending on whether an injected SQL condition is true or false.

## 3. How It Works

An attacker injects SQL conditions and observes the application's response to determine whether the conditions are true or false.

For example:

```sql
' AND '1'='1'--
```

This condition evaluates to TRUE, so the application may return its normal response.

```sql
' AND '1'='2'--
```

This condition evaluates to FALSE, so the application may return a different response.

By repeatedly testing conditions, an attacker can extract information such as usernames and passwords character by character.

## 4. Impact
- Unauthorized extraction of database information.
- Potential exposure of usernames and passwords.
- Account compromise.
- Information disclosure without directly displaying database query results.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Avoid dynamically constructing SQL queries using user input.
- Apply proper input validation.
- Ensure application responses do not reveal differences based on database query conditions.
- Follow the principle of least privilege.

## 6. Key Learning
Learned how Blind SQL Injection can extract sensitive database information by analyzing differences between application responses when injected SQL conditions evaluate to TRUE or FALSE.

## 7. Lab Status
**Completed — PortSwigger Web Security Academy**