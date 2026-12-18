# Lab 13: Visible Error-Based SQL Injection

## 1. Objective
Understand how visible error-based SQL Injection can be used to retrieve information from a database by exploiting error messages displayed by an application.

## 2. Vulnerability
The application is vulnerable to SQL Injection because user input is directly included in SQL queries. When an attacker injects malicious SQL syntax, the database may generate error messages that reveal useful information about the database or query execution.

## 3. How It Works

In visible error-based SQL Injection, an attacker deliberately triggers database errors to extract information.

For example, an attacker may inject an invalid SQL expression:

```sql
' AND CAST((SELECT 1) AS INT)=1--
```

Depending on the database system and query context, this may trigger an error.

Some database error messages can reveal information such as:
- Database type and version.
- Table and column names.
- Results of injected SQL expressions.
- Internal query details.

Attackers can use these error messages to gather information about the database and potentially retrieve sensitive records.

## 4. Impact
- Disclosure of database information through error messages.
- Exposure of sensitive data.
- Identification of database structure.
- Increased risk of further SQL Injection attacks.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Avoid dynamically constructing SQL queries.
- Disable detailed database error messages in production.
- Display generic error messages to users.
- Log detailed errors securely on the server side.

## 6. Key Learning
Learned how visible database error messages can expose information about SQL query execution and potentially allow attackers to retrieve sensitive database information.

## 7. Lab Status
**Completed — PortSwigger Web Security Academy**