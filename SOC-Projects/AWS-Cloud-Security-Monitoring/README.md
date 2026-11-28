# AWS Cloud Security Monitoring and Automated Incident Response

## Project Overview

This project involved designing and implementing an AWS cloud security monitoring and automated incident response solution to detect sensitive data access, notify security personnel, and automatically restrict unauthorised access.

The solution used AWS native security services to monitor API activity, identify access to sensitive resources, generate alerts, and trigger an automated response to contain potential security incidents.

## Objectives

- Configure AWS CloudTrail for multi-region API activity monitoring.
- Integrate CloudTrail with Amazon CloudWatch for log monitoring.
- Configure detection mechanisms for sensitive data access.
- Generate security alerts through Amazon SNS.
- Use Amazon EventBridge to identify sensitive API activity.
- Implement an automated response using AWS Lambda.
- Revoke IAM user permissions following the detection of sensitive resource access.
- Validate the response through subsequent access-denied results.

## Tools and Technologies

- AWS CloudTrail
- Amazon CloudWatch
- Amazon EventBridge
- Amazon Simple Notification Service (SNS)
- AWS Lambda
- AWS Identity and Access Management (IAM)
- AWS Secrets Manager
- Amazon S3
- AWS CLI

## Implementation and Activities

### 1. Infrastructure Setup and Logging

Configured a multi-region AWS CloudTrail trail named `SecurityMonitoringTrail` to monitor API activities across AWS regions.

Integrated CloudTrail with Amazon CloudWatch Logs using the log group `CloudTrail-Logs` and the associated IAM role.

Created a Secrets Manager secret named `Production_Database_Credentials` to serve as a honeytoken for detecting access to a sensitive resource.

Enabled server access logging on an Amazon S3 bucket as part of the logging configuration.

### 2. Detection Flow 1: CloudWatch Metric Filter and Alarm

Created a CloudWatch metric filter to identify `GetSecretValue` API activity targeting the `Production_Database_Credentials` secret.

Configured a CloudWatch alarm to trigger when the monitored activity occurred at least once within the configured one-minute evaluation period.

Connected the alarm to an Amazon SNS topic and subscribed an email address to receive notifications.

Accessed the secret through the AWS CLI to test the detection mechanism and confirmed that the alarm was triggered and an email notification was received.

### 3. Detection Flow 2: EventBridge and SNS Alerts

Configured an Amazon EventBridge rule to detect sensitive data access events recorded in CloudTrail.

Created a separate SNS topic named `EventBridgeAlertsTopic` for EventBridge notifications.

Used the AWS CLI to access the monitored Secrets Manager secret and tested the EventBridge detection rule.

Verified that the event triggered the configured SNS notification.

### 4. Automated Incident Response Using AWS Lambda

Developed an AWS Lambda function to perform an automated IAM permission-revocation response when the monitored security event was detected.

Configured EventBridge to invoke the Lambda function following detection.

Created a test IAM user with permission to access the monitored secret and configured AWS CLI access using the test user's credentials.

Used the test account to access the secret, triggering the automated response.

The Lambda function removed the user's attached IAM policies, thereby revoking the permissions previously granted to that user.

Subsequent attempts to access the resource returned an `AccessDenied` response, confirming that the automated containment mechanism had worked.

### 5. Investigation Findings

The CloudTrail records provided visibility into the sensitive data access activity, including:

- Event timestamp.
- IAM identity associated with the request.
- API action performed.
- AWS service that received the request.

The monitored API event was `GetSecretValue`, originating from `secretsmanager.amazonaws.com`.

The investigation also demonstrated a difference between the two detection mechanisms:

- EventBridge provided faster notification because it directly evaluated the CloudTrail event.
- CloudWatch detection relied on log ingestion and metric evaluation before the alarm was triggered.
- EventBridge notifications provided useful event context for investigating the activity.

### 6. Security Monitoring and Compliance Relevance

The implementation demonstrated security monitoring and incident response practices relevant to the NIST continuous monitoring approach.

The solution supported:

- **Auditability:** CloudTrail recorded API activity for investigation and accountability.
- **Continuous Monitoring:** CloudWatch and EventBridge monitored activities involving sensitive resources.
- **Alerting:** SNS delivered notifications when monitored security events occurred.
- **Access Control:** IAM permissions determined which identities could access sensitive resources.
- **Incident Response:** Lambda automated the restriction of user permissions following detection.
- **Evidence Collection:** Logs and notification records supported investigation and verification of the response.

## Architecture Overview

The project implemented two detection and notification flows, alongside an automated response mechanism.

**Flow 1: CloudWatch Detection**

CloudTrail → CloudWatch Logs → Metric Filter → CloudWatch Alarm → SNS Email Notification

**Flow 2: EventBridge Detection**

CloudTrail → EventBridge Rule → SNS Notification

**Automated Response**

CloudTrail → EventBridge Rule → AWS Lambda → IAM Permission Revocation → Access Denied

## Evidence

The following screenshots document the configuration, detection, alerting, investigation, and automated response activities completed during the project.

### 1. AWS CloudTrail Configuration

![AWS CloudTrail Configuration](Evidence/aws-cloudtrail-configuration.png)

### 2. Secrets Manager Honeytoken

![Secrets Manager Honeytoken](Evidence/aws-secrets-manager-honeytoken.png)

### 3. CloudWatch Metric Filter

![CloudWatch Metric Filter](Evidence/cloudwatch-metric-filter.png)

### 4. CloudWatch Alarm Configuration

![CloudWatch Alarm Configuration](Evidence/cloudwatch-alarm-configuration.png)

### 5. CloudWatch Alarm and SNS Notification

![CloudWatch Alarm SNS Notification](Evidence/cloudwatch-alarm-sns-notification.png)

### 6. CloudWatch Alarm Email Notification – Part 1

![CloudWatch Alarm Email Notification 1](Evidence/cloudwatch-alarm-email-notification-1.png)

### 7. CloudWatch Alarm Email Notification – Part 2

![CloudWatch Alarm Email Notification 2](Evidence/cloudwatch-alarm-email-notification-2.png)

### 8. EventBridge Rule and Targets

![EventBridge Rule and Targets](Evidence/eventbridge-rule-targets.png)

### 9. Lambda Automated Response

![Lambda Automated Response](Evidence/lambda-automated-response.png)

### 10. CloudTrail Secret Access Event

![CloudTrail Secret Access Event](Evidence/cloudtrail-secret-access-event.png)

### 11. IAM Permission Revocation

![IAM Permission Revocation](Evidence/iam-permission-revocation.png)

### 12. Access Denied Response

![Access Denied Response](Evidence/access-denied-response.png)

## Key Learning Outcomes

- Implemented AWS-native security monitoring and logging.
- Configured CloudTrail, CloudWatch, and EventBridge for security event detection.
- Used SNS for automated security notifications.
- Developed an automated incident response mechanism using AWS Lambda.
- Applied IAM access control and permission revocation.
- Investigated sensitive API activity using CloudTrail records.
- Demonstrated how automated response can help contain security incidents.
