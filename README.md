# 🛡️ Enterprise Security Automation & IAM Triage Toolkit (Python)

![Python Version](https://img.shields.io/badge/python-3.x-blue.svg)
![Domain](https://img.shields.io/badge/Domain-Cybersecurity%20%26%20SecOps-red.svg)
![Focus](https://img.shields.io/badge/Focus-IAM%20%7C%20Log%20Parsing%20%7C%20Regex-green.svg)

## 📌 Overview
This repository contains a comprehensive suite of security automation scripts engineered in Python. The project addresses core Security Operations Center (SOC) and Security Engineering challenges, ranging from operating system patch compliance and identity access control (IAM) checks to regex-based threat intelligence log parsing and automated access control list (ACL) remediation.

---
## 📄 Full Project Report
For a complete, step-by-step walkthrough featuring execution screenshots, full script outputs, and detailed lab reports for all 9 scenarios, view the full PDF report:
👉 [Download Full Cybersecurity Lab Report (PDF)](.cybersecurity-python-automation-lab/blob/main/python-in-cs(2).pdf)

## 📑 Project Scenarios & Technical Highlights

### 🔹 Scenario 1: Automated Patch Compliance & Access Control Triage
* **Focus:** Logic branching, multi-layered identity validation, and time-bound telemetry checks.
* **Execution:** Built conditional scripts to audit device OS compliance and validated user credentials against authorized directories and company hours.

### 🔹 Scenario 2: Network Connectivity Automation & Fleet Onboarding
* **Focus:** Connection attempt loops, IP allow-list checks, and automated ID generation.
* **Execution:** Used `for`/`while` loops with `range()` to model automated retries, integrated `break` statements for threat detection, and implemented resource limits for employee onboarding.

### 🔹 Scenario 3: Modular Alerting & Identity Log Serialization
* **Focus:** Modular programming and string manipulation.
* **Execution:** Created callable `alert()` functions for incident response standardized workflows and serialized raw username lists for SIEM ingestion.

### 🔹 Scenario 4: Security Metric Analysis & Dynamic Risk Scoring
* **Focus:** Outlier detection and quantitative risk scoring.
* **Execution:** Isolated peak failed login attempts using `max()` and built an automated risk ratio algorithm:
  $$\text{login\_ratio} = \frac{\text{current\_day\_logins}}{\text{average\_day\_logins}}$$
  Enforced automated alerts for activity operating at $\ge 3\times$ baseline.

### 🔹 Scenario 5: Data Normalization & IoC Substring Extraction
* **Focus:** Data formatting and log parsing.
* **Execution:** Normalized legacy employee IDs using string concatenation and extracted malicious domain URLs from unstructured text strings using `.index()` and string slicing.

### 🔹 Scenario 6: Automated IAM Asset-Binding & Offboarding Algorithm
* **Focus:** Identity Access Management (IAM) and zero-trust asset reconciliation.
* **Execution:** Engineered dynamic user onboarding/offboarding routines to bind hardware IDs to employee accounts, preventing orphan account risks.

### 🔹 Scenario 7: Log Parsing with Regex & Automated Threat Intel Correlation
* **Focus:** Pattern matching (`re` module) and threat hunting.
* **Execution:** Optimized regular expressions using range quantifiers (`\d{1,3}\.`) to extract valid IPv4 addresses and automated IoC matching against known threat databases.

### 🔹 Scenario 8: Automated File I/O & Security Log Remediation
* **Focus:** Persistent log management and file handling.
* **Execution:** Ingested raw telemetry via `.read()`, updated missing log entries in append mode (`'a'`), and managed persistent access files using Python context managers (`with open`).

### 🔹 Scenario 9: Automated Access Control List (ACL) Revocation Algorithm
* **Focus:** Automated firewall policy/ACL remediation.
* **Execution:** Developed a dynamic file-updating algorithm that ingests an active allow-list (`allow_list.txt`), strips revoked IP addresses in memory, and serializes clean configuration states back to disk.

---

## 🛠️ Key Python Skills & Concepts Demonstrated
* **File Operations & Memory Management:** Safe parsing using `with open()`, `.read()`, `.split()`, `.join()`, and mode switches (`"r"`, `"w"`, `"a"`).
* **Regular Expressions (Regex):** Advanced threat hunting queries utilizing `re.findall()`, `\w+`, and exact range quantifiers (`\d{1,3}`).
* **Control Flow & Defensive Logic:** Implementing `if/elif/else`, nested conditional checks, `break` keywords, and input validation.
* **Functions & Modularization:** Encapsulating reusable security logic into callable functions with multi-parameter returns.

---

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone [https://github.com/rk26-2/cybersecurity-python-automation-lab.git](https://github.com/rk26-2/cybersecurity-python-automation-lab.git)
