# SQL Injection (SQLi) — Complete Theory Documentation

## 1. What is SQL Injection?

### Definition

SQL Injection (SQLi) is a web application security vulnerability that occurs when an application incorporates untrusted user input into SQL queries without proper handling.

An attacker can manipulate the application's database queries by supplying specially crafted input. This may allow unauthorized access to sensitive information, modification of database records, authentication bypass, or deletion of data.

### How SQL Injection Works

Most web applications communicate with databases to retrieve, insert, update, and delete information.

For example, consider a login query:

```sql
SELECT * FROM users
WHERE username = 'admin'
AND password = 'password123';
```

If an application directly concatenates user input into this query, an attacker may manipulate its logic.

For example, entering:

```sql
' OR '1'='1' --
```

may change the original query's condition and cause it to return unintended results.

The vulnerability exists because user input is treated as part of the SQL command rather than as ordinary data.

### Common Types of SQL Injection

1. **In-band SQL Injection:** The attacker uses the same communication channel to send SQL payloads and retrieve results.
   - UNION-based SQLi
   - Error-based SQLi

2. **Blind SQL Injection:** The application does not directly display database results, but the attacker can infer information from application behavior.
   - Boolean-based SQLi
   - Time-based SQLi
   - Conditional error-based SQLi

3. **Out-of-band SQL Injection:** The attacker retrieves information through a separate communication channel, such as DNS or HTTP interactions.

4. **Second-order SQL Injection:** Malicious input is stored in the database and executed later when another application function uses that stored value in an unsafe SQL query.

### Impact

- Unauthorized access to database records.
- Exposure of usernames, passwords, and personal information.
- Authentication bypass.
- Modification or deletion of database information.
- Privilege escalation.
- Potential compromise of the database server.

### Prevention

- Use parameterized queries and prepared statements.
- Apply secure ORM practices.
- Validate input according to expected data types and formats.
- Follow the principle of least privilege for database accounts.
- Avoid exposing detailed database errors.
- Perform regular security testing.

---

## 2. How to Detect SQL Injection Vulnerabilities

### Definition

SQL Injection detection is the process of identifying whether an application's input fields or parameters can influence SQL queries in an unsafe manner.

Applications commonly accept input through:

- URL parameters.
- Login forms.
- Search fields.
- HTTP headers.
- Cookies.
- POST request bodies.
- API parameters.

### Common Detection Techniques

#### 1. Single Quote Testing

A single quotation mark (`'`) can help identify whether user input is being incorporated into a SQL query.

If the application returns a database-related error or behaves unexpectedly, it may indicate improper input handling.

However, a single error does not confirm SQL injection.

#### 2. SQL Syntax Testing

Different SQL operators and expressions can be used to observe how an application processes input.

Examples include:

- Single quotes.
- Double quotes.
- Parentheses.
- Logical operators such as AND and OR.
- Arithmetic expressions.

Unexpected differences in responses may indicate that input is affecting SQL query execution.

#### 3. Boolean-Based Testing

Boolean expressions can help determine whether the application evaluates injected conditions.

For example:

```sql
' AND '1'='1
```

And:

```sql
' AND '1'='2
```

If these inputs produce distinguishable application responses, it may indicate that the input influences a database condition.

#### 4. Error-Based Testing

Malformed SQL syntax or database-specific expressions may cause database errors.

Such errors can reveal information about the database implementation and potentially expose an injection point.

#### 5. Time-Based Testing

Some SQL expressions can introduce intentional delays.

A noticeable and repeatable response delay may indicate that the database is executing an injected condition.

### Tools Used for Detection

- Burp Suite
- OWASP ZAP
- SQLMap
- Browser Developer Tools
- Manual HTTP request testing

### Important Considerations

Not every HTTP 500 response indicates SQL injection. Errors can occur because of application bugs, server failures, or other backend problems.

Reliable detection requires comparing responses, repeating tests, and identifying a consistent relationship between the supplied input and application behavior.

---

## 3. Retrieving Hidden Data

### Definition

Retrieving hidden data is a SQL Injection technique in which an attacker manipulates a database query to access records that the application does not normally display.

Applications frequently use SQL queries to retrieve information based on filters, categories, product IDs, or search parameters.

If these parameters are vulnerable to SQL injection, an attacker may alter the database query conditions.

### How It Works

Consider an e-commerce application that retrieves products from a database:

```sql
SELECT * FROM products
WHERE category = 'Electronics'
AND released = 1;
```

The application displays only products belonging to the Electronics category that are marked as released.

If the category parameter is vulnerable, an attacker may manipulate the query condition to retrieve additional records.

For example, changing the logical condition may cause the database to return both released and unreleased products.

### Important SQL Operators

- `AND`: Both conditions must be true.
- `OR`: At least one condition must be true.
- `NOT`: Reverses a condition.
- `=`: Checks equality.
- `<>`: Checks inequality.
- `LIKE`: Performs pattern matching.

### Security Impact

- Exposure of unpublished records.
- Access to confidential business information.
- Disclosure of internal database records.
- Unauthorized access to user information.

### Prevention

- Use parameterized SQL queries.
- Enforce authorization and access-control checks on the server.
- Never rely only on frontend filtering to protect hidden records.
- Apply secure database query construction.
- Restrict database permissions.

---

## 4. Subverting Application Logic

### Definition

Subverting application logic through SQL Injection means manipulating SQL query conditions to change how an application makes decisions.

Applications frequently use SQL queries to authenticate users, validate transactions, check account permissions, and retrieve records.

When user input is incorporated unsafely into these queries, attackers may alter the intended logic.

### Example: Authentication Bypass

Consider a login query:

```sql
SELECT * FROM users
WHERE username = 'admin'
AND password = 'password123';
```

The application checks whether a matching username and password combination exists.

If the application constructs this query using unsafe string concatenation, an attacker may inject SQL operators to modify the WHERE condition.

This can potentially bypass the intended authentication check.

### Common Areas of Application Logic Abuse

1. Login authentication.
2. User authorization.
3. Account verification.
4. Payment validation.
5. Product availability checks.
6. Administrative functionality.

### Why It Happens

The main reason is that the application allows external input to modify the logical structure of SQL statements.

### Impact

- Authentication bypass.
- Unauthorized access to accounts.
- Access to restricted functionality.
- Manipulation of application workflows.
- Financial or business logic abuse.

### Prevention

- Use prepared statements.
- Never construct authentication queries through string concatenation.
- Verify authorization on the server side.
- Use secure password hashing such as Argon2id or bcrypt.
- Implement multi-factor authentication where appropriate.
- Apply role-based access control.

---

## 5. SQL Injection UNION Attacks

### Definition

A UNION-based SQL Injection attack allows an attacker to combine the results of an injected SQL query with the results of the application's original query.

The SQL `UNION` operator combines the result sets of two or more SELECT statements.

If an application is vulnerable, an attacker may use UNION to retrieve information from other database tables.

### How UNION Works

Consider two SQL queries:

```sql
SELECT name FROM products
UNION
SELECT username FROM users;
```

The database combines the results from both queries into a single result set.

### Requirements for UNION

For a UNION operation to work:

1. Both SELECT statements must return the same number of columns.
2. Corresponding columns must have compatible data types.

For example:

```sql
SELECT id, name FROM products
UNION
SELECT id, username FROM users;
```

Both queries return two columns, making them structurally compatible if their corresponding data types are compatible.

### Types of UNION

**UNION**

Combines results and removes duplicate rows.

**UNION ALL**

Combines results while retaining duplicate rows.

### Why UNION Attacks Are Useful

They may allow an attacker to:

- Retrieve usernames.
- Retrieve email addresses.
- Access database records.
- Discover sensitive information.
- Retrieve information from unrelated database tables.

### Limitations

- The number of columns must match.
- Data types must be compatible.
- The application must expose the query results.
- Database permissions may restrict access.

### Prevention

- Use parameterized queries.
- Avoid dynamic SQL construction.
- Apply strict input handling.
- Restrict database access.
- Conduct regular SQL Injection testing.

---

## 6. Determining the Number of Columns Required

### Definition

Before performing a UNION-based SQL Injection attack, it is necessary to determine how many columns the original SQL query returns.

The UNION operator requires both SELECT statements to return the same number of columns.

If the number of columns differs, the database generally returns an error.

### Common Techniques

#### 1. ORDER BY Technique

The ORDER BY clause can be used to determine the number of columns in the original query.

For example:

```sql
SELECT * FROM products ORDER BY 1;
```

The number represents the column position used for sorting.

Testing progressively higher column positions can help identify the maximum valid column index.

If ordering by a particular column number produces an error, that position may exceed the number of available columns.

For example:

- ORDER BY 1: Valid.
- ORDER BY 2: Valid.
- ORDER BY 3: Valid.
- ORDER BY 4: Error.

This suggests that the query returns three columns.

#### 2. UNION SELECT NULL Technique

Another technique involves testing different numbers of NULL values.

Example:

```sql
UNION SELECT NULL
```

```sql
UNION SELECT NULL, NULL
```

```sql
UNION SELECT NULL, NULL, NULL
```

The objective is to identify the number of NULL expressions that allows the UNION query to execute successfully.

### Why NULL Is Used

NULL is useful because it can be compatible with many SQL data types.

However, database-specific behavior and type conversion rules can affect the results.

### Importance

Knowing the number of columns helps construct a structurally valid UNION query and is an important step in UNION-based SQL Injection testing.

---

## 7. Finding Columns with a Useful Data Type

### Definition

After identifying the number of columns in a SQL query, the next step in a UNION-based SQL Injection assessment is determining which columns can display useful data.

Applications may return columns containing different data types, such as:

- Integer.
- String or VARCHAR.
- Date and time.
- Boolean.
- Numeric values.

An injected value must be compatible with the corresponding column's data type.

### How It Works

Suppose the original query returns three columns:

```sql
SELECT id, name, price FROM products;
```

The columns have different data types:

| Column | Data type |
|---|---|
| id | Integer |
| name | String |
| price | Numeric |

A UNION query must return three compatible columns.

To identify a column that accepts string data, testing can involve inserting a string expression into different column positions.

For example:

```sql
UNION SELECT NULL, 'test', NULL
```

If the application displays `test`, the second column is likely capable of displaying string data.

### Why This Matters

A useful string column may allow retrieved database information to appear directly in the application's response.

### Prevention

The primary protection is preventing untrusted input from changing SQL query structure through parameterized statements.

---

## 8. Using a SQL Injection UNION Attack to Retrieve Interesting Data

### Definition

This technique involves using a UNION-based SQL Injection vulnerability to retrieve useful information from database tables that are not normally accessible through the application's interface.

### Common Targets

Depending on the application's database and permissions, interesting information may include:

- Usernames.
- Email addresses.
- Password hashes.
- Account information.
- Administrative records.
- Internal application data.

### General Working Process

1. Identify a SQL Injection vulnerability.
2. Determine the number of columns in the original query.
3. Identify compatible data types.
4. Determine which columns are reflected in the application response.
5. Identify accessible database tables.
6. Construct a compatible UNION query.
7. Observe the returned information.

### Example

Consider the following query:

```sql
SELECT product_name, price
FROM products
WHERE category = 'Electronics';
```

If the query is vulnerable, an injected UNION query may attempt to retrieve information from another table.

For example:

```sql
SELECT product_name, price FROM products
UNION
SELECT username, email FROM users;
```

The example demonstrates how two result sets can be combined when their corresponding columns are compatible.

### Security Impact

- Exposure of sensitive user information.
- Database enumeration.
- Disclosure of authentication-related information.
- Unauthorized access to internal records.

### Prevention

- Prepared statements.
- Restricted database privileges.
- Secure ORM usage.
- Proper authorization.
- Avoid unnecessary exposure of database records.

---

## 9. Retrieving Multiple Values Within a Single Column

### Definition

Retrieving multiple values within a single column is a SQL Injection technique used when the original query has limited output columns.

Instead of retrieving information through multiple separate columns, multiple database values are combined into one output value.

### Why Is It Needed?

Consider a vulnerable query that returns only one string column.

If an attacker wants to retrieve usernames and email addresses, the UNION query may not have enough output columns to display both values separately.

The solution is to concatenate multiple values into one string.

### SQL String Concatenation

Different database systems use different concatenation methods.

**Oracle:**

```sql
SELECT username || ':' || email
FROM users;
```

**MySQL:**

```sql
SELECT CONCAT(username, ':', email)
FROM users;
```

**Microsoft SQL Server:**

```sql
SELECT username + ':' + email
FROM users;
```

The output may look like:

```text
admin:admin@example.com
user1:user1@example.com
user2:user2@example.com
```

### Common Concatenation Functions

| Database | Concatenation |
|---|---|
| Oracle | `||` |
| MySQL | `CONCAT()` |
| Microsoft SQL Server | `+` |
| PostgreSQL | `||` |

### Security Impact

This technique can increase the amount of information exposed through a limited query output.

### Prevention

Use parameterized queries, restrict database permissions, and prevent user input from modifying SQL statement structure.

---

## 10. Examining the Database

### Definition

Database examination, also called database enumeration, involves identifying information about the database management system, its structure, tables, columns, and other metadata.

During an SQL Injection assessment, understanding the database structure can help determine the scope and potential impact of a vulnerability.

### Information That Can Be Identified

1. Database management system.
2. Database version.
3. Current database name.
4. Database tables.
5. Column names.
6. Data types.
7. Database users and privileges.

### Database Fingerprinting

Different DBMS products have different SQL syntax, built-in functions, and metadata structures.

Common database systems include:

- MySQL.
- PostgreSQL.
- Microsoft SQL Server.
- Oracle.

Identifying the DBMS helps security testers understand which SQL syntax and functions are supported.

### Database Metadata

Metadata is information describing the structure of a database.

For example, database metadata can include:

- Table names.
- Column names.
- Indexes.
- Constraints.
- Data types.

### Common Metadata Sources

| Database | Metadata source |
|---|---|
| Oracle | `ALL_TABLES`, `ALL_TAB_COLUMNS`, `USER_TABLES` |
| MySQL | `information_schema` |
| PostgreSQL | `information_schema` and system catalogs |
| Microsoft SQL Server | `INFORMATION_SCHEMA` and system catalog views |

### Why Database Enumeration Matters

It helps identify:

- The database technology.
- The application's data structure.
- Sensitive tables.
- Potentially exposed information.
- The extent of the vulnerability.

### Prevention

- Apply least-privilege database permissions.
- Restrict access to metadata where appropriate.
- Use parameterized queries.
- Avoid revealing database errors.
- Separate application database accounts from administrative accounts.

---

## 11. Blind SQL Injection

### Definition

Blind SQL Injection is a type of SQL Injection in which the application does not directly display the results of injected SQL queries.

Instead, an attacker observes indirect changes in application behavior to determine whether an injected SQL condition is true or false.

Unlike traditional SQL Injection, the attacker cannot necessarily see the database query results directly.

### Why Is It Called Blind SQL Injection?

The database may execute an injected query successfully, but the application does not display the returned information.

The attacker must infer information through other observable signals.

### Main Types

#### 1. Boolean-Based Blind SQL Injection

This technique relies on differences in application responses based on whether an injected condition evaluates to TRUE or FALSE.

For example:

```sql
' AND '1'='1
```

And:

```sql
' AND '1'='2
```

If the application responds differently, the difference may reveal information about the database.

#### 2. Time-Based Blind SQL Injection

This technique uses database functions to introduce a deliberate delay.

If a specific condition is true, the database performs a delay operation.

The response time can then be observed to infer the condition's result.

#### 3. Conditional Error-Based Blind SQL Injection

This technique causes a database error only when a particular condition is satisfied.

The presence or absence of the error becomes an information channel.

### Impact

Although the application does not display database information directly, blind SQL Injection can still allow sensitive information to be extracted.

### Prevention

- Use prepared statements.
- Validate input.
- Avoid dynamically constructed SQL queries.
- Handle database errors securely.
- Apply least-privilege database permissions.

---

## 12. Exploiting Blind SQL Injection by Triggering Conditional Responses

### Definition

Conditional-response-based Blind SQL Injection is a technique where an attacker uses differences in application responses to determine whether a SQL condition evaluates to TRUE or FALSE.

The application may display different content, response lengths, or status codes depending on the result of the injected condition.

### How It Works

Suppose an application retrieves information using a database query.

An attacker tests two conditions:

```sql
' AND '1'='1
```

```sql
' AND '1'='2
```

The first condition evaluates to TRUE, while the second evaluates to FALSE.

If the application responds differently, the attacker can use this behavior as an information channel.

### Response Differences

The following characteristics may help distinguish TRUE and FALSE conditions:

- HTTP status codes.
- Response body content.
- Response length.
- Redirect behavior.
- Presence of specific text.
- Application functionality.

### Character-by-Character Extraction

If the application provides a reliable TRUE/FALSE signal, database information can potentially be inferred one character at a time.

For example, a condition can check whether the first character of a password equals a particular value.

The process can be repeated for subsequent character positions.

### Importance

This technique demonstrates that sensitive information can be extracted even when the application does not directly display SQL query results.

### Prevention

- Parameterized queries.
- Secure input handling.
- Consistent application responses.
- Database permission restrictions.
- Security testing.

---

## 13. Error-Based SQL Injection

### Definition

Error-Based SQL Injection is a technique in which an attacker uses database error messages or error behavior to obtain information about the database or application.

When an application exposes detailed SQL errors, those errors may reveal internal database information.

### How It Works

When an application receives malicious SQL input, the database may generate an error.

If the application returns that error to the user, it may disclose:

- Database type.
- Database version.
- Table names.
- Column names.
- SQL query structure.
- Internal database information.

### Types of Error-Based SQL Injection

#### 1. Direct Error-Based SQL Injection

The database returns an error containing useful information, and the application exposes that message in its response.

#### 2. Conditional Error-Based SQL Injection

An attacker creates a condition that triggers a database error only when a particular condition is true.

This can provide a way to infer information even when query results are not directly displayed.

### Example of an Error Condition

A database expression may deliberately cause a division-by-zero error:

```sql
SELECT 1/0;
```

If the database raises an error and the application exposes distinguishable behavior, the error may act as an information channel.

### Security Impact

- Database fingerprinting.
- Disclosure of internal SQL queries.
- Exposure of database metadata.
- Potential extraction of sensitive information.

### Prevention

- Disable detailed database error messages in production.
- Return generic error messages to users.
- Log technical errors securely on the server.
- Use parameterized SQL queries.
- Apply least-privilege permissions.

---

## 14. Exploiting Blind SQL Injection by Triggering Time Delays

### Definition

Time-Based Blind SQL Injection is a technique in which an attacker uses database operations that introduce intentional delays.

The attacker observes the application's response time to determine whether an injected condition was executed.

This method is especially useful when the application does not provide distinguishable response content or database errors.

### How It Works

An injected SQL expression can be designed to introduce a delay only when a particular condition is true.

For example, conceptually:

```text
IF condition is TRUE:
    Introduce a database delay.
ELSE:
    Continue normally.
```

The attacker then compares response times.

### Database-Specific Delay Functions

| Database | Delay function |
|---|---|
| MySQL | `SLEEP()` |
| PostgreSQL | `pg_sleep()` |
| Microsoft SQL Server | `WAITFOR DELAY` |
| Oracle | `DBMS_SESSION.SLEEP()` in supported environments |

### Example

Suppose an application normally responds within a short period.

If an injected condition causes a noticeable delay, this may indicate that the condition was satisfied.

### Challenges

Time-based SQL Injection can be difficult to identify because response times are affected by:

- Network latency.
- Server load.
- Database performance.
- Rate limiting.
- Connection delays.
- Application caching.

For reliable testing, multiple requests and baseline measurements are important.

### Prevention

- Use prepared statements.
- Avoid unsafe dynamic SQL.
- Restrict database permissions.
- Monitor unusual database execution patterns.
- Perform regular security assessments.

---

## 15. Exploiting Blind SQL Injection Using Out-of-Band (OAST) Techniques

### Definition

Out-of-Band SQL Injection is a technique in which an attacker uses a separate communication channel to receive information from the database.

Unlike in-band SQL Injection, the information is not necessarily returned through the application's normal HTTP response.

### What Is OAST?

OAST stands for Out-of-Band Application Security Testing.

It is a testing approach used to identify vulnerabilities that trigger external interactions.

For example, a vulnerable database may initiate an external DNS or HTTP request when processing a particular SQL expression.

A security tester can observe that interaction through an external monitoring service.

### How It Works

1. A tester identifies a potentially vulnerable input.
2. A specially designed test causes the database to initiate an external interaction.
3. An external monitoring service receives the interaction.
4. The tester analyzes the interaction to determine whether the database processed the injected expression.

### Common Communication Channels

- DNS requests.
- HTTP requests.
- Other supported external protocols.

### Why OAST Is Useful

OAST is particularly useful when:

- The application does not return database errors.
- Query results are not displayed.
- Boolean responses are indistinguishable.
- Time delays are unreliable or unavailable.

### Burp Collaborator

Burp Collaborator is a tool that helps detect out-of-band interactions.

It provides unique external interaction identifiers and records events such as DNS and HTTP requests.

### Security Impact

Depending on the database configuration, OAST-based SQL Injection may expose information or demonstrate unauthorized external communication.

### Prevention

- Use parameterized queries.
- Restrict outbound network access from database servers.
- Apply database security controls.
- Monitor unusual DNS and HTTP traffic.
- Restrict database privileges.

---

## 16. SQL Injection in Different Contexts

### Definition

SQL Injection can occur in different SQL query contexts depending on how an application incorporates user input into a database statement.

The context determines where the input appears in the SQL query and how it must be handled.

### Common SQL Contexts

#### 1. String Context

User input is placed inside a quoted string.

Example:

```sql
SELECT * FROM users
WHERE username = 'USER_INPUT';
```

The application must safely handle string input.

#### 2. Numeric Context

User input is used as a numeric value.

Example:

```sql
SELECT * FROM products
WHERE id = USER_INPUT;
```

The application should enforce the expected numeric type and use parameterized queries.

#### 3. WHERE Clause Context

User input becomes part of a filtering condition.

Example:

```sql
SELECT * FROM products
WHERE category = 'USER_INPUT';
```

Unsafe input can potentially modify the filtering logic.

#### 4. ORDER BY Context

Some applications dynamically construct sorting queries.

Example:

```sql
SELECT * FROM products
ORDER BY USER_INPUT;
```

SQL identifiers and sort directions generally cannot be protected by ordinary value parameters in the same way as data values.

Therefore, sorting fields should be selected from a strict server-side allowlist.

#### 5. INSERT Context

Applications may insert user-provided information into database records.

Example:

```sql
INSERT INTO users (username, email)
VALUES ('USER_INPUT', 'EMAIL_INPUT');
```

Unsafe query construction can allow SQL injection during record creation.

#### 6. UPDATE Context

Applications may update database records using user input.

Example:

```sql
UPDATE users
SET email = 'USER_INPUT'
WHERE id = 10;
```

Unsafe input handling may allow modification of unintended data.

### Important Consideration

SQL Injection is not limited to login forms or URL parameters.

It can occur anywhere untrusted input influences SQL query construction, including cookies, headers, API requests, and stored values.

### Prevention

- Use parameterized queries.
- Use strict allowlists for SQL identifiers.
- Validate data types.
- Avoid dynamic query concatenation.
- Review every database interaction.

---

## 17. Second-Order SQL Injection

### Definition

Second-Order SQL Injection occurs when malicious input is initially stored safely or without immediate execution, but is later used in an unsafe SQL query.

Unlike traditional first-order SQL Injection, the malicious input does not necessarily execute when it is first submitted.

Instead, it becomes dangerous when another application function retrieves and processes the stored value.

### How It Works

Consider an application that allows users to update their profile information.

1. A user submits specially crafted input.
2. The application stores the input in the database.
3. No SQL Injection occurs during the initial storage operation.
4. Later, another application function retrieves the stored value.
5. The retrieved value is incorporated into a dynamically constructed SQL query.
6. The database may interpret the stored content as SQL syntax.

### Example Scenario

An application stores a username using a parameterized INSERT query.

However, an administrative function later uses that username to construct another SQL query through string concatenation.

The stored input may then become an SQL Injection vulnerability.

### Why Is It Dangerous?

- The malicious input may remain stored for a long time.
- The vulnerable execution point may be different from the original input point.
- The attack may be difficult to detect through basic input testing.
- The affected functionality may belong to another user or administrative workflow.

### Prevention

- Use parameterized queries during both storage and retrieval.
- Never assume that previously stored data is trustworthy.
- Validate data at appropriate application boundaries.
- Review database interactions across the entire application.
- Test workflows that retrieve and reuse stored values.

---

## 18. How to Prevent SQL Injection

### Definition

SQL Injection prevention involves implementing secure coding practices that prevent untrusted input from changing the structure or behavior of SQL statements.

The most effective protection is ensuring that SQL commands and user-supplied data are handled separately.

### 1. Prepared Statements and Parameterized Queries

Prepared statements are the primary defense against SQL Injection.

They separate SQL query structure from the values supplied by users.

Example using parameterized SQL:

```sql
SELECT * FROM users
WHERE username = ? AND password_hash = ?;
```

The application supplies the values separately through the database driver.

As a result, user input is treated as data rather than executable SQL syntax.

### 2. Use Secure ORM Practices

Object-Relational Mapping (ORM) frameworks help developers interact with databases through application objects.

Examples include:

- Sequelize.
- Prisma.
- TypeORM.
- SQLAlchemy.
- Django ORM.

ORMs can reduce SQL Injection risks when their parameterized query APIs are used correctly.

However, unsafe raw SQL queries can still introduce vulnerabilities.

### 3. Input Validation

Input validation ensures that data follows the expected format.

Examples:

- Product ID must be an integer.
- Email must follow an expected email format.
- Username must follow defined length and character restrictions.
- Dates must follow the expected format.

Input validation is an additional security layer, not a replacement for parameterized queries.

### 4. Least-Privilege Database Access

Applications should connect to databases using accounts with only the permissions required for their functionality.

For example:

- A product-viewing function should not require permission to delete database tables.
- A normal user-facing application should not use a database administrator account.
- Database accounts should have restricted access to sensitive tables.

### 5. Secure Error Handling

Detailed database errors should not be exposed to users.

Instead:

- Display generic error messages.
- Log detailed errors internally.
- Protect application logs.
- Avoid exposing database queries and schema information.

### 6. Avoid Unsafe Dynamic SQL

Developers should avoid building SQL statements by concatenating untrusted input.

For dynamic table names, column names, and sorting fields, use strict server-side allowlists.

### 7. Web Application Firewall (WAF)

A WAF can help detect and block suspicious HTTP requests.

However, a WAF is a supplementary security control and should not replace secure query construction.

### 8. Regular Security Testing

Applications should undergo regular security assessments.

Useful tools include:

- Burp Suite.
- OWASP ZAP.
- SQLMap.
- Static Application Security Testing (SAST).
- Dynamic Application Security Testing (DAST).

### 9. Secure Development Practices

- Follow secure coding guidelines.
- Review database queries during code reviews.
- Keep frameworks and database drivers updated.
- Monitor suspicious database activity.
- Perform security testing before deployment.

### Final Prevention Checklist

- [ ] Use prepared statements.
- [ ] Avoid SQL string concatenation with untrusted input.
- [ ] Use secure ORM methods.
- [ ] Validate input.
- [ ] Restrict database privileges.
- [ ] Hide detailed database errors.
- [ ] Restrict unnecessary database network access.
- [ ] Use allowlists for dynamic SQL identifiers.
- [ ] Perform regular security testing.
- [ ] Review database access throughout the application.

---

# SQL Injection — Final Revision

## Summary of SQL Injection Techniques

| Technique | Main purpose |
|---|---|
| In-band SQLi | Retrieve information through the normal response |
| UNION-based SQLi | Combine query results |
| Error-based SQLi | Use database errors to reveal information |
| Blind SQLi | Infer information indirectly |
| Boolean-based SQLi | Analyze TRUE/FALSE response differences |
| Conditional error-based SQLi | Use conditional database errors |
| Time-based SQLi | Infer conditions using response delays |
| Out-of-band SQLi | Retrieve information through external interactions |
| Second-order SQLi | Exploit stored input during later query execution |

## Important SQL Injection Concepts

| Concept | Meaning |
|---|---|
| SQL | Structured Query Language |
| DBMS | Database Management System |
| UNION | Combines results from multiple SELECT queries |
| WHERE | Filters database records |
| ORDER BY | Sorts query results |
| SUBSTRING/SUBSTR | Extracts part of a string |
| CONCAT | Combines string values |
| Prepared Statement | Separates query structure from input values |
| Blind SQLi | SQL Injection without direct result visibility |
| OAST | Out-of-band application security testing |

## Conclusion

SQL Injection is one of the most important web application security vulnerabilities because it directly affects the interaction between applications and databases.

Understanding SQL Injection requires knowledge of SQL syntax, database architecture, HTTP communication, application logic, and secure coding practices.

A complete security assessment should not only identify SQL Injection vulnerabilities but also demonstrate their potential impact, document reproducible evidence, and recommend appropriate remediation.

**The most important defensive principle is to use parameterized queries so that untrusted input is always treated as data rather than executable SQL code.**