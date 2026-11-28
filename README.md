# WEEK 4 | MEDIROZA GENERAL HOSPITAL
## Web Application Security Assessment

**NetworkWalks Cybersecurity Internship | Batch B084**

---

| Project Information | Details |
|---|---|
| Project | Mediroza General Hospital |
| Assessment Type | Black-Box Security Assessment |
| Target | `https://medirozahospital.com` |
| Duration | 5 Days |
| Programme | NetworkWalks Cybersecurity Internship |
| Batch | B084 |
| Reporting Format | Technical Security Assessment |
| Evidence | Screenshots and assessment observations |

---

# 01. Executive Summary

This report documents the Week 4 Mediroza General Hospital security assessment conducted as part of the NetworkWalks Cybersecurity Internship.

The exercise focused on examining the web application's publicly visible resources, reviewing the patient portal, and identifying potential weaknesses involving the handling of confidential information.

The assessment produced several observations across the reconnaissance, authentication, and information-disclosure stages.

During reconnaissance, directory enumeration identified several paths and response codes. The application's `robots.txt` file also listed paths associated with patient, staff, and legacy content.

During the application review, a patient report interface was reached. It displayed three pathology report entries, each identified as an encrypted PDF document.

A separate displayed SQL backup identified itself as an internal hospital database backup. Its visible structure included staff and shareholder tables containing fields associated with personal and employment-related information.

These observations raise concerns about access control, backup storage, and the handling of sensitive organisational information.

The assessment was not completed across all four milestones. The three PDF reports were not extracted or decrypted. Consequently, this report does not claim completion of the data-extraction milestone.

The findings below are presented according to the available evidence, with limitations clearly identified.

# 02. Project Objectives

The assessment was designed to:

- Examine the web application's accessible resources.
- Review the patient portal and its handling of protected laboratory reports.
- Identify potential information-disclosure weaknesses.
- Examine the security implications of database backup exposure.
- Record findings using screenshots and technical observations.
- Recommend security controls and remediation measures.

# 03. Scope and Authorisation

The assignment brief identified the following target and assessment boundaries.

| Scope Item | Description |
|---|---|
| Target domain | `medirozahospital.com` |
| Application URL | `https://medirozahospital.com` |
| Assessment approach | Black-box |
| Duration | Five days |
| Authorisation | Written permission stated in the assignment brief |

The assignment brief specified that:

- Testing must remain within the defined domain.
- Social engineering is prohibited.
- Denial-of-service testing is prohibited.
- Testing outside the defined scope is prohibited.

This report does not claim that any additional infrastructure or third-party systems were assessed.

# 04. Assessment Environment and Tools

The assessment involved reviewing the target application through a web browser and documenting observations from the assessment environment.

| Tool / Resource | Purpose |
|---|---|
| Gobuster | Directory and resource enumeration |
| Web browser | Application and portal review |
| Hydra | Credential-testing attempt; results were not treated as confirmed |
| Terminal | Reviewing assessment output |
| Screenshots | Evidence documentation |
| GitHub | Repository and portfolio documentation |
| Markdown | Report preparation |

**Tool-use note:** Some earlier automated authentication attempts produced results that were not confirmed through the application interface. Those results are not treated as successful authentication evidence in this report.

# 05. Assessment Methodology

The assessment was organised into the following stages:

1. **Reconnaissance:** Review publicly visible application resources and directory responses.
2. **Application review:** Examine the patient portal and its visible authentication behaviour.
3. **Initial access observation:** Document the patient report interface that was reached.
4. **Information exposure review:** Document the displayed database backup structure.
5. **Reporting:** Organise the evidence, assess potential impact, and recommend remediation.

The methodology is evidence-led. A response code, visible path, or interface element is not automatically treated as proof of a vulnerability.

# 06. Phase One: Reconnaissance

## 6.1 Directory Enumeration

The initial reconnaissance stage used Gobuster to identify application paths and record their HTTP response codes.

The supplied output included responses for several resources, including:

- `.git` and related paths returning `403`.
- `.env` returning `403`.
- `/old/` returning `301`.
- `/staff/` returning `301`.
- `robots.txt` returning `200`.
- `/wp-admin` returning `200`.

These results helped identify resources for further review.

It is important to distinguish discovery from exploitation. A `403` response indicates that the requested resource was forbidden, while a `301` response indicates a redirect. Neither response, by itself, establishes that the resource is vulnerable or that its contents are exposed.

### Evidence 01: Gobuster Reconnaissance Results

![Figure 1 - Gobuster reconnaissance results](screenshots/01-gobuster-recon-results.png)

*Figure 1: Directory enumeration output showing discovered paths and their corresponding HTTP response codes.*

**Observation:** Multiple application paths were identified during reconnaissance.

**Security relevance:** Publicly discoverable paths can reveal information about an application's structure. Sensitive resources should still be protected through server-side access controls, regardless of whether their paths are known.

**Phase outcome:** Reconnaissance observations recorded.

## 6.2 robots.txt Review

The application's `robots.txt` file contained the following directives:

- `/patient/`
- `/staff/`
- `/old/`

It also referenced a sitemap.

The file provided additional information about application paths that the site administrator had requested automated crawlers not to index.

A `robots.txt` directive is not an access-control mechanism. It does not prevent users from visiting a path or protect confidential information.

### Evidence 02: robots.txt Directives

![Figure 2 - robots.txt contents](screenshots/02-robots-txt-directives.png)

*Figure 2: The robots.txt file listing patient, staff, and legacy application paths.*

**Observation:** The file publicly listed several application paths.

**Security relevance:** Organisations should avoid treating crawler-exclusion rules as protection for sensitive resources. Authentication and authorisation must be enforced independently.

**Phase outcome:** Application path information documented.

# 07. Phase Two: Authentication and Patient Portal Review

## 7.1 Login Behaviour Observation

During the patient portal review, a login response was observed that distinguished an incorrect password from other login failures.

The application returned a message indicating that only the password was incorrect when the username `admin` was submitted.

Such behaviour can reveal whether a username is recognised by the application.

This is commonly described as a user-enumeration concern.

### Evidence 03: Patient Login Error Response

![Figure 3 - Patient login error response](screenshots/03-patient-login-error.png)

*Figure 3: Login response showing a specific password-related error message. Do not include actual passwords or session information in the public screenshot.*

**Observation:** The displayed error message provided more information than a generic authentication failure.

**Potential impact:** Detailed authentication errors can help an unauthorised person distinguish valid usernames from invalid ones.

**Recommendation:** Return a consistent authentication failure message regardless of whether the username or password is incorrect. Apply appropriate rate limiting, monitoring, and account-protection controls.

**Evidence limitation:** The observation supports a potential user-enumeration issue. It does not, by itself, establish successful authentication or access to patient records.

## 7.2 Patient Report Portal

The patient portal was subsequently observed displaying three pathology report entries.

Each entry contained a report title, laboratory reference, date, encrypted PDF designation, and a Download button.

The interface also explained that passwords were required to open the documents.

This was a significant observation because the portal presented medical-report entries through an authenticated-looking interface.

### Evidence 04: M1 – Patient Report Portal

![Figure 4 - Patient report portal showing three encrypted pathology reports](screenshots/04-m1-patient-report-portal.png)

*Figure 4: Patient report interface displaying three encrypted pathology report entries. Patient names, references, and identifying information must be redacted before public publication.*

**What the evidence demonstrates:**

- The patient report page was visible.
- Three pathology report entries were displayed.
- Each report was identified as an encrypted PDF.
- Each entry included a Download option.

**Security relevance:**

Medical documents require strict confidentiality controls. Each document request should be checked against the authenticated user's permissions and the relevant patient record.

**Evidence limitation:**

The screenshot demonstrates that the report listing was visible. It does not independently prove the precise authentication mechanism or establish whether the documents were downloaded.

**Milestone 1 outcome:** Patient report portal observed and documented. The three PDF files were not retrieved.

# 08. Phase Three: Potential Database Backup Exposure

## 8.1 Database Backup Observation

A displayed SQL backup identified itself as an internal Mediroza General Hospital database backup.

The visible header contained database and backup information, together with a warning that the contents included confidential staff and shareholder records.

The visible table structure included a staff table with fields relating to:

- Staff names and job titles.
- Departments.
- Email addresses and phone numbers.
- National identification numbers.
- Monthly salary information.
- Employment dates.

The displayed output also included record contents. Actual personal information is not reproduced in this public report.

### Evidence 05: M3 – Redacted Database Backup

![Figure 5 - Redacted SQL database backup evidence](screenshots/05-m3-database-backup-redacted.png)

*Figure 5: Redacted SQL backup evidence showing backup metadata and the structure of the staff table.*

**What the evidence demonstrates:**

- The displayed content identified itself as a hospital database backup.
- A staff table structure was visible.
- The table contained fields associated with employee identity and employment information.
- The output included database records.

**Potential impact:**

If the backup is authentic and accessible to unauthorised users, its exposure could compromise staff privacy and organisational confidentiality.

Potential consequences include:

- Disclosure of personal information.
- Exposure of employee salary information.
- Increased risk of targeted phishing.
- Identity-related misuse.
- Reputational and regulatory consequences.

**Evidence limitation:**

The screenshot shows displayed SQL backup content. It does not independently establish the original storage location, the backup's authenticity, or whether it was accessible to unauthenticated users.

The finding therefore requires source and accessibility verification before being treated as a confirmed public data breach.

## 8.2 Recommended Remediation

The organisation should:

1. Store database backups outside publicly accessible web directories.
2. Restrict backup access to authorised administrators.
3. Encrypt backup files at rest and during transfer.
4. Review access logs for unauthorised access.
5. Remove unnecessary copies of sensitive backups from web-accessible locations.
6. Apply least-privilege access to staff and shareholder records.

**Milestone 3 outcome:** Potential database information exposure documented. Verification of source and accessibility remains outstanding.

# 09. Findings Summary

| Finding ID | Observation | Potential Impact | Preliminary Assessment |
|---|---|---|---|
| F-01 | Public robots.txt lists application paths | Reveals application structure | Informational |
| F-02 | Directory enumeration identifies multiple paths | Helps map application resources | Informational; responses require interpretation |
| F-03 | Login error distinguishes password failures | Username enumeration | Medium, subject to verification |
| F-04 | Patient report listing visible | Potential exposure of medical reports if access controls fail | Access-control verification required |
| F-05 | SQL backup content displayed | Potential exposure of sensitive staff information | High if unauthorised accessibility is confirmed |

The ratings are preliminary. Final severity depends on verifying the affected resource, access conditions, data authenticity, and actual impact.

# 10. Milestone Completion Summary

| Milestone | Assignment Requirement | Status |
|---|---|---|
| M1 | Initial access and patient report retrieval | Report portal observed; PDF retrieval not completed |
| M2 | Recover contents of three encrypted PDFs | Not completed |
| M3 | Identify sensitive organisational data exposure | Potential exposure documented; verification pending |
| M4 | Professional security report | Report prepared |

The report distinguishes between observed application behaviour, potential vulnerabilities, and tasks that remain incomplete.

# 11. Challenges and Limitations

The assessment encountered several limitations.

**Automated authentication attempts:** Automated testing produced results that were not consistently confirmed by the browser interface. Such results were excluded from claims of successful authentication.

**Patient report extraction:** Although the portal displayed three encrypted documents, the documents were not downloaded and decrypted.

**Database backup verification:** The displayed SQL backup contained sensitive-looking staff information, but its origin and accessibility conditions were not independently established in the available evidence.

**Evidence handling:** The database output included personal and employment-related information. Public screenshots therefore require careful redaction.

These limitations are recorded to ensure that the report remains accurate and does not overstate the results.

# 12. Security Recommendations

Based on the observations, the following security improvements are recommended.

### Application Access Control

- Enforce authentication on all sensitive application functions.
- Perform server-side authorisation checks for every patient report request.
- Restrict users to records they are authorised to access.
- Review access controls for document downloads.
- Log and monitor access to sensitive records.

### Authentication Security

- Use generic login failure messages.
- Apply appropriate rate limiting.
- Monitor repeated failed login attempts.
- Protect authentication processes against injection vulnerabilities.
- Use parameterised database queries.

### Database and Backup Security

- Keep database backups outside publicly accessible directories.
- Apply encryption and access controls to backup storage.
- Review server configurations for unintended file exposure.
- Monitor access to backup files.
- Establish secure retention and disposal procedures.

### Information Protection

- Apply least-privilege permissions to staff data.
- Restrict access to salary and identification information.
- Minimise unnecessary storage of personal information.
- Establish an incident-response process for suspected exposure.

# 13. Key Learnings

The assessment reinforced several important cybersecurity principles:

- Reconnaissance helps identify application resources but does not prove that a vulnerability exists.
- Authentication and authorisation are separate security controls.
- Detailed login error messages can reveal information about valid usernames.
- Medical reports require strict access controls.
- Database backups must be protected as carefully as production databases.
- Evidence should support every technical claim made in a security report.
- A professional assessment must clearly identify incomplete work and evidence limitations.

# 14. Ethical and Data Protection Considerations

The assignment brief stated that written authorisation had been granted and defined the target scope and testing restrictions.

Sensitive medical and employee information must remain confidential.

The public portfolio version of this report contains no unredacted patient details, personal identification numbers, contact details, salary records, credentials, or database record extracts.

Only sanitised screenshots are appropriate for publication. Original evidence should be retained privately and provided to the instructor through the approved submission channel.

The report does not claim that uncompleted milestones were successful.

# 15. Evidence Register

The following table maps the screenshots to their corresponding report sections.

| Evidence ID | Screenshot | Report Section | Purpose |
|---|---|---|---|
| EV-01 | `01-gobuster-recon-results.png` | 6.1 | Reconnaissance results |
| EV-02 | `02-robots-txt-directives.png` | 6.2 | Application path information |
| EV-03 | `03-patient-login-error.png` | 7.1 | Authentication error observation |
| EV-04 | `04-m1-patient-report-portal.png` | 7.2 | Patient report portal |
| EV-05 | `05-m3-database-backup-redacted.png` | 8.1 | Database backup observation |

Only screenshots actually captured during the assessment should be included. Missing evidence must not be recreated or represented as a completed test.

# 16. GitHub Repository Structure

The repository uses a simple structure that keeps the technical report separate from its supporting evidence.

```text
NETWORKWALKS-WK4-MEDIROZA-ASSESSMENT/
│
├── README.md
│
└── screenshots/
    │
    ├── 01-gobuster-recon-results.png
    ├── 02-robots-txt-directives.png
    ├── 03-patient-login-error.png
    ├── 04-m1-patient-report-portal.png
    └── 05-m3-database-backup-redacted.png
```

# 17. Conclusion

The Week 4 Mediroza General Hospital assessment examined the application's publicly visible resources, patient portal interface, and potential exposure of internal database information.

The reconnaissance stage identified several application paths and documented the contents of the `robots.txt` file. The patient portal review documented three encrypted pathology report entries. A separate displayed SQL backup contained a staff table structure associated with personal and employment-related information.

These observations highlight the importance of secure authentication, server-side access control, document confidentiality, and appropriate database backup storage.

The assessment did not complete the PDF extraction milestone. The database backup's origin and accessibility also require further verification before a definitive exposure finding can be made.

The project reinforced an important principle of cybersecurity work: technical observations must be supported by evidence, risks must be explained clearly, and conclusions must remain within the limits of what was actually demonstrated.

---

## Project Information

**Programme:** NetworkWalks Cybersecurity Internship  
**Batch:** B084  
**Project:** Week 4 – Mediroza General Hospital  
**Assessment:** Black-Box Security Assessment  
**Documentation:** GitHub Markdown  
**Evidence:** Redacted screenshots
