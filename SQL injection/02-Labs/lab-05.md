# Lab 5: SQL Injection UNION Attack — Retrieving Data from Other Tables

## 1. Objective
Understand how UNION-based SQL Injection can be used to retrieve information from database tables other than the one originally queried by the application.

## 2. Vulnerability
The application is vulnerable to SQL Injection because user-controlled input is directly included in an SQL query. An attacker can exploit this vulnerability using the `UNION` operator to combine results from another database table with the original query.

## 3. How It Works

The SQL `UNION` operator allows an attacker to combine the results of two `SELECT` statements, provided they return the same number of columns with compatible data types.

For example, consider a database containing a `users` table:

```sql
SELECT username, password FROM users;
```

An attacker may attempt to retrieve data from this table using an injected query:

```sql
' UNION SELECT username, password FROM users--
```

If the injected query executes successfully and the application displays the results, information from the other table may be exposed.

## 4. Impact
- Unauthorized access to data stored in other database tables.
- Exposure of usernames, passwords, and other sensitive information.
- Potential compromise of user accounts.
- Violation of data confidentiality.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Avoid SQL query construction through string concatenation.
- Apply the principle of least privilege to database accounts.
- Restrict access to sensitive database tables.
- Implement secure error handling.

## 6. Key Learning
Learned how the `UNION` operator can be used to retrieve information from other database tables by exploiting SQL Injection vulnerabilities.

## 7. Lab Status
**Completed — PortSwigger Web Security Academy**