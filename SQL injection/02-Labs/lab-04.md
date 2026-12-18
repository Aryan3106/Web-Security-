# Lab 4: SQL Injection UNION Attack — Finding a Column Containing Text

## 1. Objective
Understand how to identify which column in a SQL query can store and display text when performing a UNION-based SQL Injection attack.

## 2. Vulnerability
A UNION-based SQL Injection vulnerability allows an attacker to append a second `SELECT` statement to the original query. However, the injected query must have the same number of columns as the original query, with compatible data types.

## 3. How It Works

After determining the number of columns, an attacker can test which columns accept string values.

For example, if the original query returns three columns, an attacker may use:

```sql
' UNION SELECT 'a',NULL,NULL--
```

If the application displays an error, the tested column may not accept text or the query may have another compatibility issue.

The attacker can move the text value to another column:

```sql
' UNION SELECT NULL,'a',NULL--
```

```sql
' UNION SELECT NULL,NULL,'a'--
```

When the query executes successfully, the attacker identifies a column that accepts text data.

## 4. Impact
- Identifies columns suitable for retrieving textual database information.
- Helps prepare for further UNION-based SQL Injection attacks.
- May enable exposure of sensitive database records.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Avoid dynamically constructing SQL queries using user input.
- Apply proper input validation.
- Restrict database privileges.
- Handle database errors securely without exposing internal details.

## 6. Key Learning
Learned how to identify text-compatible columns using `UNION SELECT`, an important step in retrieving information from a database through UNION-based SQL Injection.

## 7. Lab Status
**Completed — PortSwigger Web Security Academy**