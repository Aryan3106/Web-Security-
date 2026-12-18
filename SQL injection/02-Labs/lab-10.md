# Lab 10: SQL Injection UNION Attack — Retrieving Multiple Values in a Single Column

## 1. Objective
Understand how UNION-based SQL Injection can be used to retrieve multiple database values when only one column in the application's response is suitable for displaying text.

## 2. Vulnerability
The application is vulnerable to SQL Injection because user input is directly included in SQL queries. An attacker can exploit the `UNION` operator to retrieve information from other database tables.

## 3. How It Works

Sometimes, an application displays only one column in its response, but an attacker needs to retrieve multiple values, such as usernames and passwords.

To overcome this limitation, multiple values can be concatenated into a single string using database-specific functions.

**Example using MySQL:**

```sql
SELECT CONCAT(username, ':', password) FROM users;
```

In a UNION-based SQL Injection attack, an attacker may use:

```sql
' UNION SELECT CONCAT(username, ':', password) FROM users--
```

The result combines the username and password into a single column, separated by a colon.

The exact concatenation syntax varies across database management systems.

## 4. Impact
- Retrieval of multiple database values through a single column.
- Potential exposure of usernames, passwords and other sensitive information.
- Increased risk of account compromise.
- Unauthorized disclosure of database records.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Never concatenate untrusted input into SQL statements.
- Apply least-privilege database permissions.
- Secure sensitive database information.
- Implement proper input validation and error handling.

## 6. Key Learning
Learned how SQL concatenation functions can combine multiple database values into a single column, allowing attackers to retrieve more information through UNION-based SQL Injection.

## 7. Lab Status
**Completed — PortSwigger Web Security Academy**