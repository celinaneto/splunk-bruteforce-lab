# Splunk Brute Force Detection Lab

## Author
Celina Neto

---

## Overview

This project simulates a basic Security Operations Center (SOC) use case using Splunk Enterprise to detect brute force login attempts from a custom authentication log dataset.

The focus is on SIEM analysis, log investigation, and detection rule development.

---

## Objective

- Ingest authentication logs into Splunk
- Identify failed login attempts
- Extract source IP addresses using regex
- Group events by source IP
- Detect brute force behavior using threshold-based rules
- Perform early-stage attack detection

---

## Learning Context

This project is part of my cybersecurity learning path, focused on Blue Team and SOC fundamentals.

I started with IT foundations and progressed into security analysis, focusing on practical hands-on labs.

During this project, I practiced:

- Splunk search and navigation
- Log analysis and interpretation
- SPL (Search Processing Language)
- Regex-based field extraction
- Basic detection rule development

This helped connect theoretical concepts with practical SOC workflows.

---

## Tools Used

- Splunk Enterprise
- Kali Linux VM (log simulation environment)
- Custom authentication log dataset (attacks.log)

---

## Project Structure

- logs/ → authentication log dataset
- spl/ → SPL queries used for analysis
- screenshots/ → evidence of Splunk execution and results

---

## Detection Pipeline

### 1. Log Ingestion
Load the dataset into Splunk for analysis.

### 2. Raw Log Inspection
Validate events using the `_raw` field.

### 3. Failed Login Filtering
Filter authentication failure events.

### 4. IP Extraction
Extract source IP addresses using regex.

### 5. Aggregation by Source IP
Count failed login attempts per IP address.

### 6. Brute Force Detection (Primary Rule)
Detect IPs with 3 or more failed login attempts.

### 7. Enhanced Detection (Optional)
Detect early-stage attacks with 2 or more failed attempts.

---

## SPL Queries

All SPL queries are available in the following file:

`spl/queries.spl`

---

## Detection Rules

### Primary Rule
- Condition: 3 or more failed login attempts per source IP
- Purpose: Detect confirmed brute force activity

### Enhanced Rule
- Condition: 2 or more failed login attempts per source IP
- Purpose: Detect early-stage suspicious behavior

---

## Key Findings

- IP 192.168.1.10 showed repeated failed login attempts, indicating potential brute force behavior.
- IP 10.0.0.5 showed lower activity, possibly early-stage probing.

---

## Skills Demonstrated ✔️

- SIEM analysis (Splunk)
- Log investigation
- Regex field extraction
- Threat detection logic
- SOC workflow understanding
- Basic detection engineering

---

## Conclusion 🐱

This project demonstrates my first hands-on SOC-style detection workflow using Splunk.

It shows my ability to analyze logs, identify suspicious patterns, and build basic detection logic based on security events.

I am continuing to develop my skills in cybersecurity, with focus on Blue Team operations and SIEM tools.
