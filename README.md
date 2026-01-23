# Cloud Incident Response & Forensic Automation in AWS

## Overview
This project demonstrates a real-world cloud security incident response scenario involving a compromised Amazon Elastic Compute Cloud (EC2) instance. The focus is on forensic evidence preservation, threat containment, attacker identification, and automated response to future incidents using AWS-native security services.

---

## Problem
Suspicious Secure Shell (SSH) activity was detected on a Linux-based EC2 instance, indicating potential unauthorized access. Log analysis revealed that the activity originated from another internal instance, suggesting lateral movement within the cloud environment. Immediate investigation and containment were required to prevent further impact and preserve forensic evidence.

---

## [Actions Taken](report/steps-by-step-walkthrough-with-screenshots.pdf)
📄 **Note:** GitHub may not render this PDF inline. Click **Download** to view the full step-by-step walkthrough with screenshots.
### 1. Evidence Preservation
- Created an Identity and Access Management (IAM) role allowing EC2 to upload logs to Amazon Simple Storage Service (S3).
- Exported system logs using `journalctl` to capture historical activity.
- Securely stored forensic logs in Amazon Simple Storage Service (S3) to prevent tampering or loss.
- Filtered logs to identify SSH-related access attempts and timestamps.

### 2. Attacker Identification
- Analyzed log entries to identify suspicious SSH access attempts.
- Extracted internal Internet Protocol (IP) addresses from SSH log entries.
- Correlated IP addresses with EC2 metadata to identify the attacking instance.
- Confirmed the attacker was an internal EC2 instance, indicating lateral movement.

### 3. Containment and Isolation
- Quarantined the compromised EC2 instance using a restrictive Security Group to block all inbound and outbound traffic.
- Isolated the attacker instance with a separate investigation Security Group to prevent further malicious activity.
- Prevented lateral movement and further compromise within the environment.

### 4. Automated Forensic Response
- Enabled Amazon GuardDuty to detect SSH brute-force activity.
- Created an Amazon EventBridge rule to react to GuardDuty findings.
- Implemented an AWS Lambda function to automatically create Amazon Elastic Block Store (EBS) snapshots.
- Ensured forensic disk evidence is preserved immediately upon detection.

---

## Outcome
- Forensic evidence was preserved without alerting the attacker.
- Internal attacker activity was identified and contained.
- A repeatable, automated incident response pipeline was established.
- Response time and risk of evidence loss were significantly reduced.

---

## Lessons Learned
- Early evidence preservation is critical during incident response.
- Security Groups are effective containment controls in cloud environments.
- Automation reduces response time and prevents loss of forensic data.
- GuardDuty findings can be operationalized using EventBridge and Lambda.

---

## Architecture
The diagram below illustrates the end-to-end incident response and automation flow.

![Architecture Diagram](/aws-incident-architecture.png)

---

## Tools and Services Used
- Amazon Elastic Compute Cloud (EC2)
- Amazon Simple Storage Service (S3)
- AWS Identity and Access Management (IAM)
- Amazon GuardDuty
- Amazon EventBridge
- AWS Lambda
- Amazon Elastic Block Store (EBS)
- Security Groups
- Linux system logging (`journalctl`)

---

## Key Skills Demonstrated
- Cloud Incident Response
- Log Analysis and Forensics
- Threat Containment and Isolation
- Lateral Movement Detection
- Security Automation
- Least-Privilege IAM Design
- AWS Native Security Services

---

