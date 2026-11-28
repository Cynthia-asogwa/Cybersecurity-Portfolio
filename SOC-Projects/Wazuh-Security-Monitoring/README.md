# Wazuh Security Monitoring and Alert Analysis

## Project Overview

This project involved using Wazuh SIEM to monitor security events, review system logs, and investigate suspicious authentication activity in a controlled lab environment.

The practical exercises focused on understanding how security events are collected and presented, identifying failed authentication attempts, and reviewing alerts that may indicate suspicious activity.

## Objectives

- Understand how a SIEM platform supports security monitoring.
- Monitor and review security events using Wazuh.
- Identify suspicious authentication activity.
- Analyse failed login attempts and related security alerts.
- Understand how repeated failed authentication attempts can indicate a potential brute-force attack.

## Tools Used

- Wazuh SIEM
- Virtual lab environment

## Activities Performed

### 1. Security Event Monitoring

Used the Wazuh platform to monitor security events and review recorded system activity.

### 2. Authentication Log Analysis

Reviewed authentication-related events, paying particular attention to failed login attempts and unusual authentication activity.

### 3. Brute-Force Activity Simulation

Performed controlled failed-login activity to observe how repeated authentication failures appeared in security logs and Wazuh alerts.

### 4. Alert Review and Investigation

Examined the generated security events and alerts to understand the activity being reported and how it could be investigated by a SOC analyst.

## Security Observations

The exercises demonstrated how repeated failed authentication attempts can provide an indication of potentially malicious activity.

They also reinforced the importance of reviewing event details and correlating related activity rather than treating every alert as an isolated incident.

## Skills Demonstrated

- SIEM monitoring
- Security event analysis
- Authentication log analysis
- Failed-login investigation
- Basic brute-force activity detection
- Security alert review
- Threat detection fundamentals

## Project Outcome

This practical exercise strengthened my understanding of how SIEM platforms support security operations through event collection, alert generation, monitoring, and investigation.

It also provided hands-on exposure to identifying and analysing authentication-related security events within a controlled lab environment.

## Evidence

### 1. Wazuh Dashboard Access

![Wazuh Dashboard Access](Evidence/WAZUH%20ACCESS%20DASHBOARD.png)

### 2. Security Events Monitoring

![Wazuh Security Events](Evidence/wazuh-security-events.png)

### 3. Rule ID 5503 - Failed Authentication Investigation (Part 1)

![Wazuh Rule 5503 Investigation 1](Evidence/wazuh-rule-5503-investigation%201.png)

### 4. Rule ID 5503 - Failed Authentication Investigation (Part 2)

![Wazuh Rule 5503 Investigation 2](Evidence/wazuh-rule-5503-investigation%202.png)

### 5. Rule ID 5503 - Failed Authentication Investigation (Part 3)

![Wazuh Rule 5503 Investigation 3](Evidence/wazuh-rule-5503-investigation%203.png)
