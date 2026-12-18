# Lab 9: SQL Injection Attack — Listing the Database Contents on Oracle

## 1. Objective
Understand how SQL Injection can be used to discover database structure, including table names and column names, in an Oracle database.

## 2. Vulnerability
The application is vulnerable to SQL Injection because user-controlled input is directly included in SQL queries. An attacker can exploit this vulnerability to access Oracle database metadata and identify the structure of database tables.

## 3. How It Works

Oracle provides data dictionary views that contain information about database objects.

**Step 1: Retrieve table names**

The `all_tables` view can be used to identify tables accessible to the current database user.

```sql
SELECT table_name FROM all_tables;
```

**Step 2: Retrieve column names**

The `all_tab_columns` view provides information about columns in accessible tables.

```sql
SELECT column_name
FROM all_tab_columns
WHERE table_name = 'USERS';
```

**Step 3: Retrieve data from discovered tables**

After identifying the table and column names, an attacker may attempt to retrieve their contents using a UNION-based SQL Injection attack.

Example:

```sql
' UNION SELECT username, password FROM users--
```

Oracle requires a `FROM` clause in a `SELECT` statement. The injected query must also match the original query's column count and compatible data types.

## 4. Impact
- Disclosure of database table names and structure.
- Discovery of sensitive columns.
- Potential exposure of usernames, passwords and confidential records.
- Increased risk of unauthorized access to database information.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Avoid directly concatenating user input into SQL statements.
- Apply least-privilege permissions to database accounts.
- Restrict unnecessary access to database metadata.
- Implement secure error handling.

## 6. Key Learning
Learned how Oracle data dictionary views such as `all_tables` and `all_tab_columns` can reveal database structure, and how SQL Injection may allow attackers to retrieve sensitive information.

## 7. Lab Status
**Completed — PortSwigger Web Security Academy**