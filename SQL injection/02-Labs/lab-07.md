# Lab 7: SQL Injection Attack — Querying the Database Type and Version on MySQL and Microsoft

## 1. Objective
Understand how SQL Injection can be used to identify the database management system (DBMS) and retrieve its version information on MySQL and Microsoft SQL Server.

## 2. Vulnerability
The application is vulnerable to SQL Injection because user-controlled input is directly included in SQL queries. An attacker can exploit this vulnerability to execute database-specific queries and retrieve information about the database system.

## 3. How It Works

Different database management systems provide specific functions to retrieve their version information.

**MySQL**

MySQL provides the `VERSION()` function:

```sql
SELECT VERSION();
```

**Microsoft SQL Server**

Microsoft SQL Server provides the `@@version` global variable:

```sql
SELECT @@version;
```

In a UNION-based SQL Injection attack, an attacker can attempt to retrieve this information through the vulnerable application.

Example payloads:

```sql
' UNION SELECT VERSION()--
```

```sql
' UNION SELECT @@version--
```

The number of columns and data types must be compatible with the original query.

## 4. Impact
- Identification of the database management system.
- Disclosure of database version information.
- Helps attackers identify database-specific vulnerabilities.
- Provides information for planning further SQL Injection attacks.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Avoid dynamically constructing SQL queries using user input.
- Restrict database permissions.
- Keep database software updated.
- Avoid exposing database errors and version information to users.

## 6. Key Learning
Learned how MySQL and Microsoft SQL Server use different SQL functions to retrieve database type and version information, and how SQL Injection can expose this information.

## 7. Lab Status
**Completed — PortSwigger Web Security Academy**