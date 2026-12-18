# Lab 15: Blind SQL Injection with Time Delays and Information Retrieval

## 1. Objective
Understand how time-based Blind SQL Injection can be used not only to detect SQL Injection vulnerabilities but also to retrieve sensitive database information through conditional response delays.

## 2. Vulnerability
The application is vulnerable to Blind SQL Injection because user-controlled input is directly included in SQL queries. Although database results and errors are not displayed, an attacker can extract information by observing differences in response times.

## 3. How It Works

An attacker injects conditional SQL statements that introduce a time delay when a specific condition is TRUE.

For example, in Microsoft SQL Server:

```sql
'; IF (1=1) WAITFOR DELAY '0:0:05'--
```

If the condition is TRUE, the database waits for five seconds before responding.

If the condition is FALSE, the delay is not triggered.

Attackers can use this technique to test individual characters of sensitive information, such as an administrator's password.

For example, a conditional check can determine whether the first character of a password is `a`. By repeatedly testing different characters and positions, an attacker can gradually retrieve the complete value.

## 4. Impact
- Extraction of sensitive database information.
- Potential disclosure of usernames and passwords.
- Unauthorized access to user accounts.
- Information leakage even when database results are hidden.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Avoid directly inserting user input into SQL statements.
- Apply strict input validation.
- Restrict database account privileges.
- Monitor unusual response delays and repeated database requests.

## 6. Key Learning
Learned how conditional time delays can be used as a TRUE/FALSE signal to retrieve sensitive database information character by character, even when the application does not display query results or database errors.

## 7. Lab Status
**Completed — PortSwigger Web Security Academy**