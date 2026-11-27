# Mediroza General Hospital – Web Application Penetration Testing

**NetworkWalks Cybersecurity Program | Week 4 Project**

## Project Overview

This project involved conducting an authorised Black-Box Web Application Penetration Test against the Mediroza General Hospital web application as part of the NetworkWalks Cybersecurity Program.

The primary objective was to evaluate the security of the web application, identify vulnerabilities in its authentication mechanisms, examine potential information disclosure issues, and provide suitable remediation recommendations.

The assessment followed a structured penetration-testing methodology, covering reconnaissance, enumeration, vulnerability identification, exploitation validation, evidence collection, risk assessment, and reporting.

> **Engagement:** Authorised Black-Box Penetration Test  
> **Target:** Mediroza General Hospital (controlled training environment)  
> **Program:** NetworkWalks – Week 4  
> **Testing Date:** 27 November 2026  
> **Report:** 12-page penetration testing report

## Objectives

- Perform reconnaissance and identify subdomains.
- Discover hidden directories and publicly accessible resources.
- Identify weaknesses in web application authentication.
- Evaluate SQL Injection vulnerabilities.
- Assess document password security.
- Identify exposed files and sensitive information.
- Classify vulnerabilities according to their risk levels.
- Provide practical remediation recommendations.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| WHOIS | Domain registration information |
| NSLookup | DNS information gathering |
| WhatWeb | Web technology fingerprinting |
| Subfinder | Subdomain enumeration |
| Amass | Attack surface discovery |
| Gobuster | Directory and file enumeration |
| WPScan | Web application assessment |
| cURL | HTTP request analysis |
| QPDF | PDF security analysis |
| PikePDF | PDF processing |
| ExifTool | Metadata analysis |
| grep / strings | File content inspection |

## Methodology

### 1. Reconnaissance

- Conducted WHOIS and DNS information gathering.
- Performed subdomain enumeration.
- Identified the web server technology.
- Discovered an additional subdomain during the assessment.

### 2. Directory and Content Discovery

- Performed directory enumeration using Gobuster.
- Identified publicly accessible directory listings.
- Discovered staff-related login resources.
- Examined accessible application endpoints.

### 3. Authentication Testing

- Analysed the Patient Portal login mechanism.
- Tested input handling and SQL query behaviour.
- Identified unsafe SQL query construction.
- Validated an authentication bypass vulnerability within the authorised scope.

### 4. Document Security Assessment

- Examined password-protected PDF laboratory reports.
- Extracted PDF password hashes for authorised security testing.
- Evaluated password strength using dictionary-based analysis.
- Identified weak password protection.

### 5. Information Disclosure Analysis

- Investigated publicly accessible server directories.
- Identified an exposed SQL database backup.
- Analysed the types of information stored in the backup.
- Evaluated the potential confidentiality impact.

### 6. Risk Assessment and Reporting

- Classified identified vulnerabilities based on severity.
- Documented supporting evidence.
- Prepared remediation recommendations.
- Compiled the findings into a structured penetration testing report.

## Security Findings

The assessment identified four security issues.

| Vulnerability | Severity | Key Observation |
|---|---|---|
| SQL Injection – Patient Portal | Critical | Authentication bypass |
| Exposed Database Backup | Critical | Unauthorised access to internal records |
| Weak PDF Passwords | High | Weak password protection |
| Open Directory Listings | Medium | Unintended resource discovery |

### Finding 1: SQL Injection – Authentication Bypass

**Severity:** Critical

The Patient Portal login mechanism was found vulnerable to SQL Injection.

Testing demonstrated that improperly handled user input could alter the application's database query logic and bypass authentication.

**Impact:**
- Unauthorised access to the Patient Portal.
- Exposure of confidential patient information.
- Compromise of authentication controls.

**Recommendation:**
- Implement parameterised SQL queries.
- Use prepared statements.
- Validate and sanitise user input.
- Disable detailed database error messages in production.

### Finding 2: Weak PDF Password Protection

**Severity:** High

The assessment identified weak passwords protecting downloaded PDF laboratory reports.

Dictionary-based password analysis successfully recovered passwords for two of the three tested reports.

**Impact:**
- Reduced effectiveness of document encryption.
- Increased risk of confidential document exposure.

**Recommendation:**
- Use unique, high-entropy passwords.
- Avoid predictable and commonly used passwords.
- Deliver passwords through a separate verified communication channel.

### Finding 3: Publicly Exposed Database Backup

**Severity:** Critical

An SQL database backup was identified in a publicly accessible server directory.

The backup contained internal staff and shareholder information.

**Impact:**
- Exposure of personally identifiable information.
- Disclosure of internal salary information.
- Exposure of corporate ownership records.

**Recommendation:**
- Remove database backups from public directories.
- Store backups outside the web root.
- Encrypt backups at rest.
- Apply access controls.
- Rotate potentially exposed credentials.

### Finding 4: Open Directory Listings

**Severity:** Medium

Directory indexing was enabled on certain server directories, allowing accessible resources to be discovered through directory enumeration.

**Impact:**
- Increased attack surface visibility.
- Easier discovery of sensitive resources.

**Recommendation:**
- Disable directory indexing.
- Restrict access to sensitive directories.
- Follow the principle of least exposure.

## Risk Summary

| Severity | Number of Findings |
|---|---:|
| Critical | 2 |
| High | 1 |
| Medium | 1 |
| Low | 0 |
| **Total** | **4** |

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Understanding the black-box penetration-testing approach.
- Performing reconnaissance and subdomain enumeration.
- Identifying hidden web application directories.
- Analysing authentication mechanisms.
- Understanding SQL Injection and its security impact.
- Assessing document encryption and password strength.
- Identifying publicly exposed database backups.
- Evaluating vulnerabilities using severity ratings.
- Preparing professional penetration-testing documentation.

## Project Documentation

The assessment was documented in a detailed penetration testing report containing:

- Executive Summary
- Scope and Methodology
- Tools Used
- Findings and Proof of Exploitation
- Risk Classification
- Remediation Recommendations
- Conclusion

## Disclaimer

This project was performed as part of an authorised cybersecurity training engagement in a controlled environment.

All testing activities were restricted to the approved scope. The project is intended for educational and defensive security purposes.

**Note:** This public repository should contain only sanitised documentation and non-sensitive evidence. Confidential patient information, personal records, recovered passwords, database dumps, and sensitive screenshots must not be published.

## Author

**Iniya K**

Cybersecurity Learner | SOC Analyst Aspirant | Security Researcher

**Program:** NetworkWalks Cybersecurity Program  
**Project:** Week 4 – Web Application Penetration Testing
