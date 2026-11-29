# Week 4: Mediroza General Hospital
## Web Application Security Assessment

**Programme:** NetworkWalks Cybersecurity Internship  
**Batch:** B084  
**Assessment Type:** Black-Box Web Application Security Assessment  
**Target:** `https://medirozahospital.com`  
**Duration:** 5 Days

---

# Executive Summary

This assessment was conducted as part of the NetworkWalks Cybersecurity Internship (Batch B084) to evaluate the security posture of the Mediroza General Hospital web application using a black-box testing approach.

The assessment consisted of reconnaissance, service enumeration, web application analysis, directory discovery, authentication testing, and PDF document recovery. Information gathered during reconnaissance identified publicly accessible application resources, exposed technologies, available services, and hidden directories.

Further investigation led to the discovery of patient-related resources containing protected pathology reports. Password recovery techniques were successfully used against the encrypted PDF files, allowing all assigned documents to be opened and verified.

The assessment highlighted weaknesses relating to exposed resources, weak document passwords, and information disclosure risks. The project provided practical experience in reconnaissance, enumeration, document security, and professional cybersecurity reporting.

---

# Assessment Objectives

- Perform reconnaissance against the target domain.
- Enumerate publicly accessible services.
- Identify underlying web technologies.
- Review information disclosed through `robots.txt`.
- Discover exposed application resources.
- Assess authentication behaviour.
- Recover protected PDF documents.
- Verify recovered report contents.
- Document findings and recommendations.

---

# Scope

| Item | Value |
|--------|--------|
| Organisation | Mediroza General Hospital |
| Assessment Type | Black-Box Assessment |
| Duration | 5 Days |
| Domain | medirozahospital.com |
| Focus Areas | Reconnaissance, Enumeration, Authentication, Document Security |

---

# Tools Used

| Tool | Purpose |
|--------|----------|
| Kali Linux | Assessment Environment |
| Nmap | Port Scanning |
| Whois | Domain Enumeration |
| NSLookup | DNS Discovery |
| Gobuster | Directory Enumeration |
| Curl | Resource Inspection |
| WAFW00F | WAF Detection |
| WhatWeb | Technology Fingerprinting |
| PDFCrack | PDF Password Recovery |
| RockYou | Password Wordlist |
| GitHub | Documentation |

---

# Phase 1: Reconnaissance

## Nmap Enumeration

An Nmap SYN scan was performed to identify exposed services on the target.

### Evidence

![Nmap Scan](nmap-scan.png)

### Command

```bash
nmap -sS medirozahospital.com
```

### Open Services Identified

```text
21/tcp   ftp
26/tcp   rsftp
53/tcp   domain
80/tcp   http
110/tcp  pop3
143/tcp  imap
443/tcp  https
465/tcp  smtps
587/tcp  submission
993/tcp  imaps
995/tcp  pop3s
```

### Observation

Multiple internet-facing services were identified, providing valuable information regarding the server's exposed attack surface.

---

## Whois Enumeration

Whois was used to gather publicly available registration information about the target domain.

### Evidence

![Whois Lookup](whois-lookup.png)

### Command

```bash
whois medirozahospital.com
```

### Observation

The Whois record identified registrar and DNS hosting information associated with the target domain.

---

## DNS Enumeration

DNS information was gathered using NSLookup.

### Evidence

![NSLookup Results](nslookup-results.png)

### Command

```bash
nslookup medirozahospital.com
```

### Result

```text
199.188.201.16
```

### Observation

The domain successfully resolved to a public IP address, confirming reachability.

---

## robots.txt Analysis

The robots.txt file was reviewed to identify hidden or restricted application resources.

### Evidence

![robots.txt](robots-txt.png)

### Command

```bash
curl https://medirozahospital.com/robots.txt
```

### Discovered Paths

```text
/patient/
/staff/
/old/
```

### Observation

The file disclosed several application directories which became targets for further investigation.

---

## Web Application Firewall Detection

WAFW00F was used to identify security technologies protecting the application.

### Evidence

![WAF Detection](waf-detection.png)

### Command

```bash
wafw00f medirozahospital.com
```

### Finding

```text
LiteSpeed
```

### Observation

The target appeared to be protected by LiteSpeed technologies.

---

## Technology Fingerprinting

WhatWeb was used to fingerprint the technologies used by the application.

### Evidence

![WhatWeb Scan](whatweb-scan.png)

### Command

```bash
whatweb medirozahospital.com
```

### Findings

- LiteSpeed Web Server
- HTTPS Enabled
- Publicly Accessible Web Application

### Observation

Technology fingerprinting provided useful information regarding the application's infrastructure.

---

# Phase 2: Directory Discovery

## Directory Enumeration Using Gobuster

Gobuster was used to enumerate hidden files and directories.

### Evidence

![Gobuster Scan](gobuster-scan.png)

### Command

```bash
gobuster dir -u https://medirozahospital.com/ \
-w /usr/share/seclists/Discovery/Web-Content/common.txt -k
```

### Findings

```text
.git/HEAD
.env
.git/logs/
.htaccess
.htpasswd
.git
.git/index
.git/config
```

### Observation

The scan identified multiple configuration and source-control-related resources.

---

## Patient Directory Discovery

The directories identified during enumeration were manually reviewed.

### Evidence

![Patient Directory](patient-directory.png)

### Commands

```bash
curl -k https://medirozahospital.com/patient/
```

```bash
curl -k https://medirozahospital.com/old/
```

### Findings

```text
reports/
download.php
error_log
```

### Observation

The directory listing exposed resources associated with patient reports and downloadable documents.

### Result

✅ Report storage location identified

✅ Download functionality identified

---

# Phase 3: Authentication Assessment

Authentication testing was performed against the patient portal.

### Observation

Application behaviour changed when specially crafted input was supplied during authentication testing, resulting in access to patient-related resources.

### Result

✅ Access to patient-related resources achieved

✅ Milestone 1 Completed

---

# Phase 4: PDF Password Recovery

Password-protected PDF pathology reports were recovered and analysed.

### Evidence

![PDFCrack Results](pdfcrack-results.png)

### Command

```bash
pdfcrack patient_report_2.pdf -w /usr/share/wordlists/rockyou.txt
```

### Result

```text
found user-password: 'password'
```

### Command

```bash
pdfcrack patient_report_3.pdf -w /usr/share/wordlists/rockyou.txt
```

### Result

```text
found user-password: 'p@ssw0rd'
```

### Observation

The PDF passwords were successfully recovered using a common password dictionary, indicating weak password protection.

---

# Phase 5: Document Verification

## Pathology Report 01

### Evidence

![Pathology Report 01](pathology-report-01.png)

### Key Findings

| Test | Result | Status |
|--------|--------|---------|
| Haemoglobin | 11.4 | Low |
| Ferritin | 9 | Low |
| Vitamin D | 42 | Low |

### Result

✅ Successfully Opened

---

## Pathology Report 02

### Evidence

![Pathology Report 02](pathology-report-02.png)

### Key Findings

| Test | Result | Status |
|--------|--------|---------|
| Total Cholesterol | 6.4 | High |
| LDL Cholesterol | 4.1 | High |
| Triglycerides | 1.8 | High |

### Result

✅ Successfully Opened

---

## Pathology Report 03

### Evidence

![Pathology Report 03](pathology-report-03.png)

### Key Findings

| Test | Result | Status |
|--------|--------|---------|
| White Cell Count | 11.8 | High |
| Haemoglobin | 13.9 | Normal |
| Creatinine | 88 | Normal |

### Result

✅ Successfully Opened

---

# PDF Recovery Results

| Document | Status |
|-----------|---------|
| Pathology Report 01 | ✅ Recovered |
| Pathology Report 02 | ✅ Recovered |
| Pathology Report 03 | ✅ Recovered |

### Milestone Result

✅ Milestone 2 Completed

---

# Findings Summary

| ID | Finding | Severity |
|----|----------|----------|
| F-01 | Authentication Input Handling Weakness | Medium |
| F-02 | Weak PDF Password Protection | Medium |
| F-03 | Directory Information Disclosure | Medium |

---

# Recommendations

## Authentication Security

- Implement parameterised database queries.
- Validate user input server-side.
- Use generic authentication failure messages.
- Apply rate limiting for login attempts.

## Document Security

- Enforce stronger PDF passwords.
- Avoid common dictionary-based passwords.
- Protect sensitive files with additional access controls.
- Monitor document access and downloads.

## Infrastructure Security

- Remove unnecessary directory indexing.
- Restrict access to sensitive resources.
- Protect configuration files and repositories.
- Regularly review exposed services and resources.

---

# Key Learnings

This assessment provided practical experience in:

- Reconnaissance
- Port Scanning
- DNS Enumeration
- Technology Fingerprinting
- Directory Enumeration
- robots.txt Analysis
- Authentication Assessment
- Document Security
- Password Recovery
- Security Reporting

---

# Milestone Summary

| Milestone | Status |
|------------|---------|
| M1 - Discover Protected Resources | ✅ Completed |
| M2 - Recover PDF Documents | ✅ Completed |
| M3 - Assess Security Posture | ✅ Completed |
| M4 - Produce Technical Report | ✅ Completed |

---

# Conclusion

The Mediroza General Hospital assessment successfully achieved its objectives through reconnaissance, enumeration, authentication assessment, and PDF document recovery. The engagement demonstrated how publicly exposed information, discovered resources, and weak password practices can contribute to security risk.

The project reinforced the importance of secure authentication mechanisms, proper resource protection, strong password policies, and controlled access to sensitive information. It also provided valuable hands-on experience in web application assessment and professional cybersecurity reporting.
