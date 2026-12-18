# Lab 18: SQL Injection with Filter Bypass via XML Encoding

## 1. Objective
Understand how XML encoding can be used to bypass input filters and security mechanisms that attempt to detect or block SQL Injection payloads.

## 2. Vulnerability
Some applications use input filters or Web Application Firewalls (WAFs) to detect SQL Injection patterns. However, if the application decodes XML-encoded input after filtering, an attacker may bypass these protections by submitting encoded SQL payloads.

## 3. How It Works

An attacker transforms SQL Injection payloads into XML-encoded representations to avoid detection by basic input filters.

For example, a character such as `'` can be represented using an XML character reference:

```xml
&apos;
```

Similarly, the character `A` can be represented as:

```xml
&#65;
```

An attacker can use **Hackvertor**, a Burp Suite extension, to encode payloads and test whether the application's filtering mechanisms can be bypassed.

If the application decodes the encoded input before constructing the SQL query, the original SQL Injection payload may still execute.

## 4. Impact
- Bypass of weak input filtering mechanisms.
- Potential exploitation of existing SQL Injection vulnerabilities.
- Unauthorized database access.
- Exposure of sensitive application and database information.

## 5. Prevention
- Use prepared statements and parameterized queries.
- Apply consistent input normalization and validation.
- Do not rely only on keyword-based filtering or WAF rules.
- Ensure encoded input is handled safely.
- Implement secure error handling.

## 6. Key Learning
Learned how XML encoding and tools such as Hackvertor can be used to test input-filter bypass techniques and why encoding-based filters alone cannot prevent SQL Injection.

## 7. Lab Status
**Completed — PortSwigger Web Security Academy**