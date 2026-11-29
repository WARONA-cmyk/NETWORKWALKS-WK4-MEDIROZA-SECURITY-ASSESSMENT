# Week 4: Mediroza General Hospital
## Web Application Security Assessment

**Programme:** NetworkWalks Cybersecurity Internship  
**Batch:** B083  
**Assessment Type:** Black-Box Web Application Security Assessment  
**Target:** https://medirozahospital.com  
**Duration:** 5 Days

---

# Executive Summary

This project was conducted as part of the NetworkWalks Cybersecurity Internship (Batch B083). The objective was to assess the security posture of the Mediroza General Hospital web application through a black-box assessment approach.

The assessment included reconnaissance, web application enumeration, authentication testing, document recovery, and information disclosure analysis. Reconnaissance activities identified exposed application resources, server technologies, available services, and hidden directories. Further investigation resulted in access to a patient-related directory containing downloadable pathology reports.

Three encrypted PDF pathology reports were recovered and successfully opened after password recovery using PDFCrack and the RockYou wordlist. Verification of the recovered files completed the document recovery milestone.

The assessment highlighted weaknesses relating to authentication controls, directory exposure, weak document passwords, and the potential exposure of sensitive organisational information. Appropriate remediation recommendations have been provided throughout this report.

---

# Assessment Objectives

- Perform reconnaissance against the target domain.
- Enumerate publicly accessible resources.
- Identify application technologies and security controls.
- Review robots.txt disclosures.
- Assess authentication behaviour.
- Discover protected patient documents.
- Recover and verify encrypted PDF reports.
- Document findings and security recommendations.

---

# Scope

| Item | Value |
|--------|--------|
| Organisation | Mediroza General Hospital |
| Assessment Type | Black-Box |
| Duration | 5 Days |
| Domain | medirozahospital.com |
| Focus Areas | Reconnaissance, Authentication, Document Security |

---

# Tools Used

| Tool | Purpose |
|--------|----------|
| Kali Linux | Assessment Environment |
| Nmap | Network Enumeration |
| Whois | Domain Information Gathering |
| NSLookup | DNS Enumeration |
| Gobuster | Directory Enumeration |
| Curl | Resource Inspection |
| WAFW00F | WAF Detection |
| WhatWeb | Technology Fingerprinting |
| PDFCrack | PDF Password Recovery |
| RockYou Wordlist | Password Recovery |
| GitHub | Documentation |

---

# Phase 1: Reconnaissance

## Nmap Enumeration

An Nmap scan was performed against the target domain to identify exposed services.

### Evidence

![Nmap Scan](images/nmap-scan.png)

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

Multiple internet-facing services were identified, providing valuable information about the target environment.

---

## Whois Enumeration

Whois was used to gather publicly available domain registration information.

### Evidence

![Whois Lookup](images/whois-lookup.png)

### Command

```bash
whois medirozahospital.com
```

### Findings

- Registrar: NameCheap Inc.
- Domain: MEDIROZAHOSPITAL.COM
- DNS Hosting Provider Identified
- Public DNS Records Available

### Observation

Whois information provided insight into ownership and DNS infrastructure.

---

## DNS Enumeration

DNS information was gathered using NSLookup.

### Evidence

![NSLookup](images/nslookup-results.png)

### Command

```bash
nslookup medirozahospital.com
```

### Result

```text
199.188.201.16
```

### Observation

The target domain successfully resolved to a public IP address.

---

## robots.txt Analysis

The robots.txt file revealed additional application paths.

### Evidence

![robots.txt](images/robots-txt.png)

### Command

```bash
curl https://medirozahospital.com/robots.txt
```

### Results

```text
Disallow: /patient/
Disallow: /staff/
Disallow: /old/

Sitemap:
https://medirozahospital.com/sitemap.xml
```

### Observation

The disclosed paths provided useful information about application structure and potential areas for investigation.

---

## Web Application Firewall Detection

WAFW00F was used to identify security technologies protecting the application.

### Evidence

![WAF Detection](images/waf-detection.png)

### Command

```bash
wafw00f medirozahospital.com
```

### Result

```text
LiteSpeed (LiteSpeed Technologies)
```

### Observation

The site was identified as being protected by LiteSpeed technologies.

---

## Technology Fingerprinting

WhatWeb was used to identify web technologies and server information.

### Evidence

![WhatWeb](images/whatweb-scan.png)

### Command

```bash
whatweb medirozahospital.com
```

### Findings

```text
LiteSpeed
HTTP Server
HTTPS Enabled
Country: United States
IP Address: 199.188.201.16
```

### Observation

Technology fingerprinting revealed useful information regarding the server environment.

---

## Directory Enumeration

Gobuster was used to discover hidden resources.

### Evidence

![Gobuster Scan](images/gobuster-scan.png)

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
.hta
.htaccess
.htpasswd
.git
.svn/entries
.git/index
.git/config
```

### Observation

Multiple directories and files associated with application configuration and source control e inspected manually.

### Evidence

images/patient-directory.png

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

A directory listing exposed files associated with patient reports and document downloads.

### Outcome

✅ Patient report location identified

✅ Download functionality identified

---

# Phase 3: Patient Portal Assessment

Authentication testing was performed against the patient portal.

### Observation

Authentication behaviour indicated a potential weakness in input validation which resulted in access to patient-related resources.

### Outcome

✅ Patient reports discovered

✅ Milestone 1 Completed

---

# Phase 4: PDF Password Recovery

PDFCrack was used together with the RockYou wordlist to recover passwords protecting the pathology reports.

### Evidence

images/pdfcrack-results.png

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

Weak passwords allowed successful recovery of protected PDF documents through dictionary-based attacks.

---

# Phase 5: Recovered Document Verification

## Pathology Report 01

### Evidence

images/pathology-report-01.png

### Key Findings

| Test | Result | Status |
|--------|--------|---------|
| Haemoglobin | 11.4 | Low |
| Ferritin | 9 | Low |
| Vitamin D | 42 | Low |

### Outcome

✅ Successfully Opened

---

## Pathology Report 02

### Evidence

images/pathology-report-02.png

### Key Findings

| Test | Result | Status |
|--------|--------|---------|
| Total Cholesterol | 6.4 | High |
| LDL Cholesterol | 4.1 | High |
| Triglycerides | 1.8 | High |

### Outcome

✅ Successfully Opened

---

## Pathology Report 03

### Evidence

images/pathology-report-03.png

### Key Findings

| Test | Result | Status |
|--------|--------|---------|
| White Cell Count | 11.8 | High |
| Haemoglobin | 13.9 | Normal |
| Creatinine | 88 | Normal |

### Outcome

✅ Successfully Opened

---

# PDF Recovery Summary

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
| F-01 | Authentication Input Validation Weakness | Medium |
| F-02 | Weak PDF Password Protection | Medium |
| F-03 | Directory Exposure and Information Disclosure | Medium |

---

# Recommendations

## Authentication Security

- Implement parameterised queries.
- Validate all user input server-side.
- Use generic authentication failure messages.
- Apply rate limiting on login attempts.

## Document Security

- Avoid weak or commonly used passwords.
- Enforce stronger document protection.
- Restrict document access using authentication controls.
- Monitor document downloads.

## Infrastructure Security

- Disable directory listing where unnecessary.
- Remove sensitive files from public web directories.
- Restrict access to configuration and source control files.
- Continuously monitor exposed services.

---

# Lessons Learned

This assessment provided practical experience in:

- Reconnaissance
- DNS Enumeration
- Web Technology Fingerprinting
- Directory Enumeration
- robots.txt Analysis
- Authentication Assessment
- PDF Password Recovery
- Information Disclosure Analysis
- Security Reporting

---

# Milestone Summary

| Milestone | Status |
|------------|---------|
| M1 - Discover Patient Reports | ✅ Completed |
| M2 - Recover Protected PDFs | ✅ Completed |
| M3 - Assess Information Exposure | ✅ Completed |
| M4 - Produce Security Report | ✅ Completed |

---

# Repository Structure

```text
NETWORKWALKS-WK4-MEDIROZA/
│
├── README.md
│
└── images/
    ├── nmap-scan.png
    ├── whois-lookup.png
    ├── nslookup-results.png
    ├── robots-txt.png
    ├── waf-detection.png
    ├── whatweb-scan.png
    ├── gobuster-scan.png
    ├── patient-directory.png
    ├── pdfcrack-results.png
    ├── pathology-report-01.png
    ├── pathology-report-02.png
    └── pathology-report-03.png
```

---

# Conclusion

The Mediroza General Hospital assessment successfully achieved the objectives defined for the exercise. Reconnaissance activities identified exposed services, application technologies, and hidden directories. Further investigation led to the discovery of patient report resources and recovery of three encrypted pathology reports.

Password recovery demonstrated the risks associated with weak document protection mechanisms, while directory exposure highlighted the importance of securing publicly accessible resources.

The assessment reinforced key cybersecurity concepts including reconnaissance, enumeration, information disclosure analysis, document security, and professional reporting practices.
