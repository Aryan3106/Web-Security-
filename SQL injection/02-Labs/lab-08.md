# Lab 8: SQL Injection Attack — Listing the Database Contents on Non-Oracle Databases

## 1. Objective
Understand how SQL Injection can be used to discover database structure, including table names and column names, in non-Oracle databases.

## 2. Vulnerability
The application is vulnerable to SQL Injection because user input is directly included in SQL queries. An attacker can exploit this vulnerability to query database metadata and discover the structure of the database.

## 3. How It Works

Non-Oracle databases such as MySQL, PostgreSQL and Microsoft SQL Server commonly provide the `information_schema` database for accessing metadata.

**Step 1: Retrieve table names**

```sql
SELECT table_name
FROM information_schema.tables;
```

**Step 2: Retrieve column names**

```sql
SELECT column_name
FROM information_schema.columns
WHERE table_name = 'users';
```

**Step 3: Retrieve data from discovered tables**

After identifying table and column names, an attacker may attempt to retrieve their contents using a UNION-based SQL Injection attack.

Example:

```sql
' UNION SELECT username, password FROM users--
```

The exact query and syntax may vary depending on the database system and the number of columns returned by the original query.

## 4. Impact
- Disclosure of database structure and metadata.
- Discovery of sensitive tables and columns.
- Potential exposure of usernames, passwords and other confidential information.
- Increased risk of unauthorized database access.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Avoid constructing SQL queries using untrusted input.
- Apply least-privilege permissions to database accounts.
- Restrict unnecessary access to database metadata.
- Implement secure error handling.

## 6. Key Learning
Learned how SQL Injection can expose database metadata through `information_schema`, allowing attackers to discover tables, columns and potentially retrieve sensitive records.

## 7. Lab Status
**Completed — PortSwigger Web Security Academy**