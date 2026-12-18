# Lab 6: SQL Injection Attack — Querying the Database Type and Version on Oracle

## 1. Objective
Understand how SQL Injection can be used to identify the database management system (DBMS) and retrieve its version information in an Oracle database.

## 2. Vulnerability
The application is vulnerable to SQL Injection because user input is included directly in an SQL query. An attacker can exploit this vulnerability to execute additional SQL statements and retrieve database-specific information.

## 3. How It Works

Oracle provides system views and functions that can reveal database information.

An attacker can query the `v$version` view to retrieve Oracle database version details.

Example:

```sql
SELECT banner FROM v$version;
```

In a UNION-based SQL Injection attack, an attacker can attempt to retrieve this information through the vulnerable application:

```sql
' UNION SELECT banner FROM v$version--
```

For Oracle, a `FROM` clause is required in a `SELECT` statement. The number of selected columns must also match the original query.

## 4. Impact
- Identification of the database management system.
- Disclosure of database version information.
- Helps attackers identify database-specific weaknesses.
- Provides useful information for planning further attacks.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Avoid directly inserting user input into SQL queries.
- Restrict access to sensitive system views.
- Apply database security updates regularly.
- Avoid exposing database errors and internal information to users.

## 6. Key Learning
Learned how database-specific SQL queries can be used to identify an Oracle database and retrieve its version information through a UNION-based SQL Injection vulnerability.

## 7. Lab Status
**Completed — PortSwigger Web Security Academy**