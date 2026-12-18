# Lab 16: Blind SQL Injection with Out-of-Band Interaction

## 1. Objective
Understand how Blind SQL Injection can be exploited using out-of-band (OAST) interactions to retrieve information through an external network connection.

## 2. Vulnerability
The application is vulnerable to Blind SQL Injection because user-controlled input is included directly in SQL queries. Even when the application does not display query results, errors, or noticeable response delays, an attacker may exploit database functionality to trigger an external interaction.

## 3. How It Works

Out-of-band SQL Injection uses a separate communication channel to identify and exploit SQL Injection vulnerabilities.

Instead of relying on the application's HTTP response, an attacker attempts to make the database perform an external DNS or HTTP request to an attacker-controlled domain.

For example, certain database systems support functions that can trigger external network interactions.

Burp Collaborator can be used to detect these interactions by monitoring incoming DNS and HTTP requests.

This technique may allow attackers to:
- Confirm the existence of SQL Injection vulnerabilities.
- Retrieve information through external interactions.
- Extract database information when normal response-based techniques are ineffective.

## 4. Impact
- Potential extraction of sensitive database information.
- Unauthorized external network interactions.
- Information disclosure through DNS or HTTP channels.
- Possible exposure of internal database information.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Restrict unnecessary outbound network connections from database servers.
- Apply least-privilege permissions.
- Disable unnecessary database features that allow external interactions.
- Monitor unusual DNS and HTTP traffic.

## 6. Key Learning
Learned how out-of-band SQL Injection uses external DNS or HTTP interactions as a communication channel to detect vulnerabilities and potentially retrieve database information without relying on normal application responses.

## 7. Lab Status
**Not Completed — Requires Burp Suite Professional for the intended Burp Collaborator workflow.**