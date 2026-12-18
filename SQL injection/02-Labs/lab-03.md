# Lab 3: SQL Injection UNION Attack — Determining the Number of Columns Returned by the Query

## 1. Objective
Understand how to determine the number of columns returned by an original SQL query when exploiting a SQL Injection vulnerability using the `UNION` operator.

## 2. Vulnerability
The application includes user-controlled input in an SQL query. If the input is not properly handled, an attacker may inject a `UNION SELECT` statement to retrieve additional database information.

## 3. How It Works

The SQL `UNION` operator combines the results of two or more `SELECT` statements.

For a `UNION` attack to work:
- Both queries must return the same number of columns.
- Corresponding columns must have compatible data types.

An attacker can determine the column count using two common approaches:

**Method 1: ORDER BY**

```sql
' ORDER BY 1--
' ORDER BY 2--
' ORDER BY 3--
```

The attacker increases the column index until the query produces an error. The last valid index indicates the number of columns.

**Method 2: UNION SELECT**

```sql
' UNION SELECT NULL--
' UNION SELECT NULL,NULL--
' UNION SELECT NULL,NULL,NULL--
```

The attacker adds `NULL` values until the injected query executes successfully.

## 4. Impact
- Helps identify the structure of the original SQL query.
- Enables further UNION-based SQL Injection testing.
- Can be used as a step toward retrieving database information.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Never concatenate untrusted input directly into SQL queries.
- Apply proper input validation.
- Use database accounts with minimum required privileges.

## 6. Key Learning
Learned how `ORDER BY` and `UNION SELECT` techniques can help determine the number of columns returned by an original SQL query, which is an important step in exploiting UNION-based SQL Injection.

## 7. Lab Status
**Completed — PortSwigger Web Security Academy**