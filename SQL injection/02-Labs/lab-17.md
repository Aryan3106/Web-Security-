# Lab 17: Blind SQL Injection with Out-of-Band Data Exfiltration

## 1. Objective
Understand how Blind SQL Injection can be exploited to extract sensitive database information through out-of-band (OAST) communication channels.

## 2. Vulnerability
The application is vulnerable to SQL Injection because user-controlled input is directly included in SQL queries. Even when the application does not display database results or errors, an attacker may exploit database functionality to send sensitive information to an external server.

## 3. How It Works

Out-of-band data exfiltration involves extracting database information through an external communication channel instead of the application's normal HTTP response.

An attacker can use database-specific functions to construct an external DNS or HTTP request containing information retrieved from the database.

For example, an attacker may attempt to:
- Retrieve sensitive values from database tables.
- Include those values in an external DNS query or HTTP request.
- Monitor incoming interactions using a service such as Burp Collaborator.
- Analyze the received interaction to identify the extracted information.

Unlike ordinary time-based or conditional-response techniques, this method transfers information through a separate network channel.

## 4. Impact
- Unauthorized extraction of sensitive database information.
- Potential exposure of usernames, passwords and confidential records.
- Data leakage through external DNS or HTTP requests.
- Possible compromise of database confidentiality.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Restrict unnecessary outbound DNS and HTTP connections from database servers.
- Apply least-privilege database permissions.
- Disable unnecessary database functions that allow external network interactions.
- Monitor unusual outbound network traffic.

## 6. Key Learning
Learned how out-of-band data exfiltration can use external DNS or HTTP interactions to transfer sensitive database information when normal application responses do not reveal query results.

## 7. Lab Status
**Not Completed — Requires an out-of-band testing workflow using Burp Collaborator.**