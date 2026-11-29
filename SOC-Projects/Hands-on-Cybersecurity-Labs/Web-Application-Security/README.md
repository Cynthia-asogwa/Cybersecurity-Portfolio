# Web Application Security and Vulnerability Exploitation

## Project Overview

This project involved practical web application security testing using the Damn Vulnerable Web Application (DVWA) in a controlled laboratory environment. I focused on identifying and exploiting common web application vulnerabilities to understand how inadequate input validation, output handling, and request verification can expose applications to security risks.

I conducted this using Kali Linux within VMware Workstation, with DVWA hosted on an Apache web server and MariaDB database.

## Lab Environment and Tools

- Kali Linux
- VMware Workstation
- Damn Vulnerable Web Application (DVWA)
- Apache2 Web Server
- MariaDB Database

## Practical Exercises

### 1. SQL Injection (SQLi)

The DVWA security level was configured to Low to provide a deliberately vulnerable testing environment.

A SQL injection payload was entered into the application's input field:

`1' OR '1'='1`

The application returned multiple user records instead of a single expected result. This demonstrated how insufficient input validation and unsafe SQL query handling can allow an attacker to manipulate database queries and access unintended information.

### 2. Cross-Site Scripting (XSS)

A JavaScript payload was submitted through the vulnerable application input field:

`<script>alert('XSS')</script>`

The application executed the JavaScript and displayed an alert box. This demonstrated reflected Cross-Site Scripting, where untrusted user input is returned and executed by the browser without appropriate output encoding.

### 3. Cross-Site Request Forgery (CSRF)

The password-change functionality was tested to demonstrate how a vulnerable application could accept a password-change request without additional verification or a CSRF token.

The application accepted the request and changed the account password, demonstrating the potential impact of inadequate request validation and CSRF protection.

### 4. CSRF Impact Verification

Following the password-change exercise, I attempted to log in using the newly configured password.

Successful login confirmed that the password change had taken effect and demonstrated the practical impact of the CSRF vulnerability.

## Security Observations

It demonstrated several weaknesses that can affect web applications:

- Insufficient input validation can expose applications to SQL injection.
- Failure to properly encode untrusted output can allow malicious JavaScript to execute in a user's browser.
- Missing CSRF protections can allow unauthorized actions to be performed through a user's authenticated session.
- Security testing helps identify weaknesses before they can be exploited in real-world environments.

## Recommended Security Controls

- Use parameterized queries and prepared statements to prevent SQL injection.
- Validate and sanitize user input appropriately.
- Apply context-aware output encoding to prevent Cross-Site Scripting.
- Implement CSRF tokens for sensitive state-changing requests.
- Apply appropriate authentication and session-management controls.
- Conduct regular web application security testing.

## Evidence

### 1. SQL Injection Demonstration

![SQL Injection Demonstration](Evidence/sqli-exploitation.png)

### 2. Cross-Site Scripting Demonstration

![Cross-Site Scripting Demonstration](Evidence/xss-exploitation.png)

### 3. CSRF Password Change

![CSRF Password Change](Evidence/csrf-password-change.png)

### 4. CSRF Password Change Verification

![CSRF Password Verification](Evidence/csrf-password-verification.png)

## Project Outcome

This practical exercise provided hands-on experience identifying and exploiting SQL Injection, Cross-Site Scripting, and Cross-Site Request Forgery vulnerabilities in a controlled web application environment. It also strengthened my understanding of common web application weaknesses and the security controls required to mitigate them.
