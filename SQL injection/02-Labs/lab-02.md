# Lab 2: SQL Injection Vulnerability Allowing Login Bypass

## 1. Objective
Understand how SQL Injection can be used to bypass an application's authentication mechanism without knowing valid login credentials.

## 2. Vulnerability
The application constructs SQL authentication queries using unsanitized user input. This allows an attacker to manipulate the query's WHERE clause and alter the authentication logic.

## 3. How It Works

Example of a vulnerable login query:

```sql
SELECT * FROM users
WHERE username = 'USER_INPUT'
AND password = 'PASSWORD_INPUT';
```

If user input is directly concatenated into the query, SQL operators and comment syntax may alter the original query logic.

This can potentially make the authentication condition evaluate successfully without a valid password.

## 4. Impact
- Unauthorized account access.
- Authentication bypass.
- Potential access to administrative accounts.
- Exposure of sensitive user information.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Store passwords using secure hashing algorithms such as Argon2id or bcrypt.
- Never construct login queries through string concatenation.
- Implement proper authentication and authorization checks.

## 6. Key Learning
Learned how SQL Injection can manipulate authentication queries and allow unauthorized access by bypassing normal login verification.

## 7. Lab Status
**Completed — PortSwigger Web Security Academy**