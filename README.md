# Week 4: Mediroza General Hospital
## Web Application Security Assessment

**Programme:** NetworkWalks Cybersecurity Internship  
**Batch:** B083  
**Assessment Type:** Black-Box Web Application Security Assessment  
**Target:** https://medirozahospital.com  
**Duration:** 5 Days

---

# Executive Summary

This assessment was conducted as part of the NetworkWalks Cybersecurity Internship (Batch B083) and focused on evaluating the security posture of the Mediroza General Hospital web application. The engagement involved reconnaissance, authentication testing, patient portal analysis, protected document recovery, and information disclosure assessment.

Directory enumeration identified several application resources, including administrative and restricted directories. Further analysis of the application's `robots.txt` file revealed additional paths associated with patient, staff, and legacy resources.

Authentication testing identified a potential weakness in the application's input validation controls which resulted in access to the patient portal. Within the portal, three encrypted pathology reports were discovered and downloaded for further analysis.

Password recovery techniques were successfully used against the protected PDF documents, allowing all three pathology reports to be opened and verified. This demonstrated that the document protection relied on weak passwords that could be recovered using commonly available wordlists.

An additional finding involved a SQL database backup containing staff and shareholder information. The exposed data structures contained confidential organisational information that could present significant privacy and security risks if publicly accessible.

Overall, the assessment highlighted concerns relating to authentication controls, document security, and the protection of sensitive organisational information. Recommendations focus on strengthening authentication mechanisms, improving access controls, enforcing stronger password policies, and securing database backups.

---

# Assessment Objectives

The primary objectives of this assessment were:

- Identify accessible web application resources.
- Perform reconnaissance against the target application.
- Review publicly accessible application information.
- Evaluate authentication behaviour.
- Reach and analyse the patient portal.
- Identify protected pathology reports.
- Recover and verify encrypted PDF documents.
- Investigate potential information disclosure issues.
- Document findings and provide remediation recommendations.

---

# Scope

| Item | Value |
|--------|--------|
| Organisation | Mediroza General Hospital |
| Assessment Type | Black-Box |
| Duration | 5 Days |
| Target Domain | medirozahospital.com |
| Assessment Areas | Reconnaissance, Authentication, Document Security, Information Disclosure |

---

# Tools Used

| Tool | Purpose |
|--------|----------|
| Kali Linux | Assessment Environment |
| Gobuster | Directory Enumeration |
| Hydra | Authentication Testing |
| PDFCrack | PDF Password Recovery |
| RockYou Wordlist | Password Recovery |
| Web Browser | Application Analysis |
| GitHub | Documentation |

---

# Phase 1: Reconnaissance

## Directory Enumeration

Gobuster was used to identify accessible application resources.

### Screenshot

![Gobuster Enumeration](images/gobuster-results.png)

### Results

```text
.git/       403
.env        403
/old/       301
/staff/     301
/robots.txt 200
/wp-admin   200
```

### Analysis

| Resource | Status | Observation |
|-----------|---------|-------------|
| .git/ | 403 | Resource exists but access denied |
| .env | 403 | Resource exists but access denied |
| /old/ | 301 | Redirect detected |
| /staff/ | 301 | Redirect detected |
| /robots.txt | 200 | Successfully accessible |
| /wp-admin | 200 | Successfully accessible |

### Key Takeaway

Reconnaissance revealed multiple application resources useful for further investigation.

---

## robots.txt Review

The robots.txt file disclosed additional application paths.

### Screenshot

![robots.txt](images/robots-txt.png)

### Observed Entries

```text
/patient/
/staff/
/old/
```

### Analysis

The disclosed paths provided insight into the application's structure and identified areas for further testing.

---

# Phase 2: Authentication Assessment

## Patient Portal Authentication Testing

Authentication testing was performed against the patient portal login page.

### Screenshot

![Patient Login](images/login-page.png)

### Observation

A specially crafted input produced a different response from the application, resulting in access to the patient portal.

### Findings

- Authentication behaviour changed based on supplied input.
- The response indicated potential weaknesses in input validation.
- Access to the patient portal was obtained.

### Screenshot

![Patient Portal Access](images/patient-portal.png)

### Security Impact

Potential weaknesses in authentication controls can increase the risk of unauthorised access.

### Result

✅ Patient Portal Access Achieved

✅ Milestone 1 Completed

---

# Phase 3: Patient Report Discovery

After accessing the patient portal, a section titled **My Lab Reports** was identified.

### Screenshot

![My Lab Reports](images/my-lab-reports.png)

### Observations

- Three pathology ### Identified Reports

| Report | Status |
|-----------|----------|
| Pathology Report 01 | Downloaded |
| Pathology Report 02 | Downloaded |
| Pathology Report 03 | Downloaded |

---

# Phase 4: PDF Password Recovery

## Password Recovery Process

PDFCrack was used together with the RockYou wordlist to recover passwords protecting the pathology reports.

### Screenshot

images/pdfcrack-results.png

### Command Used

```bash
pdfcrack patient_report_2.pdf -w /usr/share/wordlists/rockyou.txt
```

### Result

```text
found user-password: 'password'
```

---

### Command Used

```bash
pdfcrack patient_report_3.pdf -w /usr/share/wordlists/rockyou.txt
```

### Result

```text
found user-password: 'p@ssw0rd'
```

---

## Assessment Outcome

All protected PDF documents were successfully decrypted and opened.

| Document | Status |
|-----------|---------|
| Pathology Report 01 | ✅ Opened |
| Pathology Report 02 | ✅ Opened |
| Pathology Report 03 | ✅ Opened |

### Milestone Result

✅ Milestone 2 Completed

---

# Verification of Recovered Reports

## Pathology Report 01

### Screenshot

images/pathology-report-01.png

### Key Findings

| Test | Result | Status |
|--------|--------|---------|
| Haemoglobin | 11.4 | Low |
| Ferritin | 9 | Low |
| Vitamin D | 42 | Low |
| TSH | 3.1 | Normal |
| Fasting Glucose | 5.1 | Normal |

---

## Pathology Report 02

### Screenshot

images/pathology-report-02.png

### Key Findings

| Test | Result | Status |
|--------|--------|---------|
| Total Cholesterol | 6.4 | High |
| LDL Cholesterol | 4.1 | High |
| Triglycerides | 1.8 | High |
| HDL Cholesterol | 1.1 | Normal |
| Fasting Glucose | 4.9 | Normal |

---

## Pathology Report 03

### Screenshot

images/pathology-report-03.png

### Key Findings

| Test | Result | Status |
|--------|--------|---------|
| White Cell Count | 11.8 | High |
| Haemoglobin | 13.9 | Normal |
| Platelet Count | 246 | Normal |
| Fasting Glucose | 5.4 | Normal |
| Creatinine | 88 | Normal |

---

# Phase 5: Database Information Exposure

## Database Backup Discovery

During the assessment, a SQL database backup containing internal organisational information was identified.

### Screenshot

images/database-backup.png

### Observed Information

The displayed database structure contained information relating to:

- Staff names
- Email addresses
- Phone numbers
- National ID numbers
- Departments
- Job titles
- Salary information
- Employment dates
- Shareholder information

### Security Impact

If publicly accessible, this information could lead to:

- Disclosure of confidential business data
- Exposure of employee information
- Increased phishing risk
- Privacy violations
- Reputational damage

### Result

✅ Milestone 3 Completed

---

# Findings Summary

| Finding ID | Finding | Severity |
|------------|----------|----------|
| F-01 | Authentication Input Validation Weakness | Medium |
| F-02 | Weak PDF Password Protection | Medium |
| F-03 | Potential Database Backup Exposure | High |

---

# Recommendations

## Authentication Security

- Implement parameterised SQL queries.
- Validate user input on the server side.
- Use generic authentication error messages.
- Enable account monitoring and rate limiting.

## Document Security

- Eliminate weak document passwords.
- Implement stronger encryption standards.
- Restrict document access through authenticated portals.
- Monitor document downloads.

## Database Security

- Remove backups from publicly accessible locations.
- Encrypt database backups.
- Restrict access to authorised personnel.
- Monitor access to backup files.
- Implement secure backup retention policies.

---

# Lessons Learned

This project provided practical experience in:

- Directory enumeration
- Web application reconnaissance
- Authentication assessment
- Input validation weaknesses
- Password recovery techniques
- PDF document security
- Information disclosure analysis
- Risk assessment
- Professional security reporting

---

# Milestone Summary

| Milestone | Description | Status |
|------------|-------------|---------|
| M1 | Access Patient Portal | ✅ Completed |
| M2 | Recover Protected PDFs | ✅ Completed |
| M3 | Identify Sensitive Information Exposure | ✅ Completed |
| M4 | Produce Security Report | ✅ Completed |

---

# Repository Structure

```text
NETWORKWALKS-WK4-MEDIROZA/
│
├── README.md
│
└── images/
    ├── gobuster-results.png
    ├── robots-txt.png
    ├── login-page.png
    ├── patient-portal.png
    ├── my-lab-reports.png
    ├── pdfcrack-results.png
    ├── pathology-report-01.png
    ├── pathology-report-02.png
    ├── pathology-report-03.png
    └── database-backup.png
```

---

# Conclusion

The Mediroza General Hospital assessment successfully achieved all assigned objectives. Reconnaissance identified several application resources, authentication testing resulted in access to the patient portal, and password recovery techniques enabled the successful decryption and verification of three protected pathology reports.

The assessment also identified potentially sensitive organisational information contained within a database backup. Collectively, these findings highlight the importance of secure authentication mechanisms, strong document protection controls, and proper handling of sensitive organisational data.

The project provided valuable practical experience in web application security assessment, document security analysis, information disclosure assessment, and professional cybersecurity reporting.
