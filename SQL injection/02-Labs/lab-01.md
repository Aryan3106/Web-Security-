# Lab 1: SQL Injection Vulnerability in WHERE Clause Allowing Retrieval of Hidden Data

## 1. Objective
Understand how SQL Injection in a WHERE clause can allow an attacker to retrieve records that are normally hidden by application filters.

## 2. Vulnerability
The application uses user input directly in an SQL query without proper parameterization. This allows an attacker to manipulate the WHERE condition.

## 3. How It Works

Example of a vulnerable query:

```sql
SELECT * FROM products
WHERE category = 'Gifts'
AND released = 1;
```

The `released = 1` condition ensures that only released products are displayed.

By manipulating the category input using SQL operators such as `OR`, an attacker may bypass the filtering condition and retrieve unreleased products.

## 4. Impact
- Access to hidden database records.
- Exposure of unpublished information.
- Bypass of application-level data filters.
- Potential disclosure of sensitive information.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Validate user input.
- Enforce authorization checks on the server side.
- Avoid constructing SQL queries using string concatenation.

## 6. Key Learning
Learned how SQL Injection in a WHERE clause can manipulate application filtering logic and expose records that should normally remain hidden.

## 7. Lab Status
**Completed — PortSwigger Web Security Academy**

![alt text](image.png)