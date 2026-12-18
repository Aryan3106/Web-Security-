# Lab 12: Blind SQL Injection with Conditional Errors

## 1. Objective
Understand how Blind SQL Injection can be exploited by triggering database errors based on specific conditions to extract information from a database.

## 2. Vulnerability
The application is vulnerable to Blind SQL Injection because user-controlled input is included in SQL queries without proper parameterization. Although database results are not directly displayed, an attacker can infer information by observing whether a particular condition causes a database error.

## 3. How It Works

An attacker injects conditional SQL statements that generate an error when a specific condition is TRUE.

For example, in Oracle:

```sql
SELECT CASE
WHEN (1=1)
THEN TO_CHAR(1/0)
ELSE 'A'
END
FROM dual;
```

When the condition is TRUE, the database attempts division by zero and generates an error.

When the condition is FALSE, the query returns the alternative value without triggering that error.

By testing different conditions and observing the application's responses, an attacker can extract information such as usernames and passwords character by character.

## 4. Impact
- Extraction of sensitive database information.
- Potential exposure of usernames and passwords.
- Unauthorized access to user accounts.
- Database information disclosure without directly displaying query results.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Avoid constructing SQL queries using untrusted input.
- Handle database errors securely.
- Never expose detailed database errors to users.
- Apply least-privilege permissions to database accounts.

## 6. Key Learning
Learned how conditional database errors can act as a TRUE/FALSE signal in Blind SQL Injection, allowing attackers to infer sensitive database information even when query results are not directly visible.

## 7. Lab Status
**Completed — PortSwigger Web Security Academy**