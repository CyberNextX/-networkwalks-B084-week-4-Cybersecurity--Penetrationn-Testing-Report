<div align="center">

### 🌐 PENETRATION TESTING REPORT

**🎯 W4-PM-FINAL** &nbsp; | &nbsp; **🛡️ CYBERSECURITY** &nbsp; | &nbsp; **🎓 NETWORKWALKS**

---------------------------------------------------------------------------------------------

</div>

<br/>

<table width="75%" align="center" border="1" cellpadding="12" cellspacing="0">
<tr>
<th width="40%" align="center">FIELD</th>
<th width="60%" align="center">DETAIL</th>
</tr>
<tr>
<td><strong>Pentester Name</strong></td>
<td><strong>Brian Simpande</strong></td>
</tr>
<tr bgcolor="#0969DA">
<td><strong><font color="#FFFFFF">Programme/Batch</font></strong></td>
<td><font color="#FFFFFF">B084 – NetworkWalks</font></td>
</tr>
<tr bgcolor="#0969DA">
<td><strong><font color="#FFFFFF">Date</font></strong></td>
<td><font color="#FFFFFF">5 December 2026</font></td>
</tr>
<tr bgcolor="#0969DA">
<td><strong><font color="#FFFFFF">Modules completed</font></strong></td>
<td><font color="#FFFFFF">W4-PM1 – Initial Access<br/>W4-PM2 – Data Extraction and Cracking<br/>W4-PM3 – Deep Reconnaissance<br/>W4-PM4 – Penetration Testing Report</font></td>
</tr>
<tr bgcolor="#0969DA">
<td><strong><font color="#FFFFFF">Client/Target</font></strong></td>
<td><font color="#FFFFFF">Mediroza General Hospital (authorised NetworkWalks training environment)<br/>https://medirozahospital.com</font></td>
</tr>
<tr bgcolor="#0969DA">
<td><strong><font color="#FFFFFF">Permission secured from client?</font></strong></td>
<td><font color="#FFFFFF">Yes – written authorisation stated in the source report</font></td>
</tr>
<tr bgcolor="#0969DA">
<td><strong><font color="#FFFFFF">Area covered</font></strong></td>
<td><font color="#FFFFFF"><strong>Week 4:</strong> Penetration testing, vulnerability assessment, evidence documentation and remediation</font></td>
</tr>
</table>

<br/>

<p align="center">
  <img src="https://img.shields.io/badge/Skill-Cybersecurity-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Assessment-Penetration%20Testing-0070C0?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Methodology-Black--Box-E87500?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Risk-CRITICAL-C00000?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/NetworkWalks-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/GitHub-404040?style=flat-square&labelColor=0070C0&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/Author-Brian%20Simpande-404040?style=flat-square&labelColor=C00000" />
</p>

**NETWORKWALKS | PRACTICAL ACTIVITIES**

## ⚖️ Disclaimer

All activities documented in this report are described in the source document as having been conducted for educational and research purposes under written authorisation in a controlled NetworkWalks training environment.

Testing must only be conducted against systems for which explicit written permission has been granted. Unauthorised access to protected information may constitute a criminal offence.

This public README intentionally redacts patient-identifying information, individual employee salary details and named shareholder records. The unredacted report should be retained only in an appropriately access-controlled location.

The author, instructor and NetworkWalks are not responsible for misuse of the information. All actions remain the sole responsibility of the individual.

---

## Contents

1. [Executive Summary](#1-executive-summary)
   - [Letter of Authorisation](#10-letter-of-authorisation)
   - [Key Findings](#11-key-findings)
   - [Overall Risk to the Client](#12-overall-risk-to-the-client)
   - [Milestone Achievement Summary](#13-milestone-achievement-summary)
2. [Scope and Methodology](#2-scope-and-methodology)
   - [Target and Scope](#21-target-and-scope)
   - [Methodology](#22-methodology)
   - [Tools Used](#23-tools-used)
   - [Limitations](#24-limitations)
3. [Findings and Proof of Exploitation](#3-findings-and-proof-of-exploitation)
   - [Milestone 1 — Initial Access](#31-milestone-1--initial-access)
   - [Milestone 2 — Data Extraction and Cracking](#32-milestone-2--data-extraction-and-cracking)
   - [Milestone 3 — Deep Reconnaissance](#33-milestone-3--deep-reconnaissance)
4. [Risk Rating](#4-risk-rating)
5. [Recommendations and Remediation](#5-recommendations-and-remediation)
6. [Appendix A — Recovered Staff Salary Data](#appendix-a--recovered-staff-salary-data)
7. [Appendix B — Recovered Shareholder Data](#appendix-b--recovered-shareholder-data)
8. [Appendix C — Disclaimer](#appendix-c--disclaimer)

---

# 1. Executive Summary

## 1.0 Letter of Authorisation

| Field | Detail |
|---|---|
| Project title | Penetration Testing Project — Mediroza General Hospital |
| Date of issue | 2 December 2026 |
| Client / target owner | NetworkWalks.com — target: `https://medirozahospital.com` |
| Authorised tester (Intern) | Brian Simpande |
| Programme / batch | B084B — NetworkWalks Cybersecurity Internship |
| Authorisation valid | 2 December 2026, for the duration of the testing session documented in the report |

Between the dates of the agreed engagement window, NetworkWalks Cyber Academy conducted a black-box penetration test against the public-facing web application of Mediroza General Hospital, hosted at `https://medirozahospital.com`. The objective was to assess the security posture of the hospital's patient portal and supporting infrastructure from the perspective of an unauthenticated external attacker, and to determine what level of unauthorised access to sensitive data could realistically be achieved.

The assessment identified a critical chain of vulnerabilities. Testing progressed from reconnaissance of the website, through an authentication bypass on the patient portal, recovery of three confidential encrypted patient pathology reports, and discovery of an unsecured, publicly accessible database backup file containing salary records for 30 hospital employees and the hospital's shareholder register.

The engagement demonstrated how several weaknesses could be chained by an attacker with no prior credentials or insider knowledge, using publicly available tools, to expose patient, employee and corporate information. The findings indicate that the web application and server configuration provided materially insufficient protection for patient health information (PHI) and confidential financial and corporate data.

## 1.1 Key Findings

| # | Finding | Risk |
|---:|---|---|
| 1 | The patient portal login page was vulnerable to SQL injection, allowing authentication bypass without valid credentials. | **CRITICAL** |
| 2 | Three confidential patient pathology reports were retrieved from the portal. All three were protected by weak, dictionary-crackable passwords. | **HIGH** |
| 3 | Sensitive metadata in a patient PDF disclosed an internal administrator note referring to a forgotten backup location on the web server. | **MEDIUM** |
| 4 | A legacy backup folder (`/old/`) was publicly accessible with directory listing enabled, allowing unauthenticated visitors to browse and download its contents. | **CRITICAL** |
| 5 | The exposed backup was a full, unencrypted SQL database export containing salary records for 30 hospital employees and the shareholder register. | **CRITICAL** |

## 1.2 Overall Risk to the Client

**Overall engagement risk rating: CRITICAL**

The combination of an authentication bypass on a system handling patient health data and unauthenticated public exposure of payroll and shareholder records represents an unacceptable level of risk.

Exposure of patient data of this kind could trigger reporting obligations under applicable health-data and personal-information protection legislation. Exposure of salary and shareholder data could also have significant reputational, labour-relations and regulatory consequences.

The source report recommends urgent remediation, beginning with the SQL injection vulnerability and public backup exposure.

## 1.3 Milestone Achievement Summary

All four project milestones set out in the engagement brief were attempted and achieved in full.

| Milestone | Required deliverable | Status | Evidence / report reference |
|---|---|---|---|
| M1 | Initial Access | **ACHIEVED ✓** | Section 3.1 — reconnaissance, login page identification, SQL injection confirmation, authentication bypass and retrieval of three reports. |
| M2 | Data Extraction and Cracking | **ACHIEVED ✓** | Section 3.2 — hashes extracted for all three PDFs; passwords recovered and report contents opened. |
| M3 | Deep Reconnaissance | **ACHIEVED ✓** | Section 3.3 — metadata clue traced to `/old/`; backup file retrieved; staff salary and shareholder datasets recovered. |
| M4 | Penetration Testing Report | **ACHIEVED ✓** | This report. |

---

# 2. Scope and Methodology

## 2.1 Target and Scope

The engagement was scoped as a full black-box penetration test against one target: the public website and patient portal at `https://medirozahospital.com`.

No credentials, source code, architecture diagrams or internal documentation were provided before the engagement. This was consistent with a black-box methodology simulating an anonymous external attacker.

### Rules of Engagement

- Testing was restricted to the `medirozahospital.com` domain and its subdirectories.
- No social engineering of hospital staff or patients was performed.
- No denial-of-service (DoS) techniques were used against the target infrastructure.
- No testing was conducted outside the agreed scope.
- Written authorisation was provided by the client for the five-day engagement window.

## 2.2 Methodology

The assessment followed a structured four-stage methodology, progressing from passive reconnaissance to exploitation and data analysis.

| Stage | Milestone | Activities |
|---|---|---|
| 1 | Initial Access | Open-source reconnaissance, identification of exposed entry points and analysis of the patient portal authentication mechanism. |
| 2 | Data Extraction and Cracking | Recovery of the encryption protecting the three confidential PDF reports obtained from the portal. |
| 3 | Deep Reconnaissance | Forensic analysis of recovered file metadata to identify further server-side exposure and investigate that exposure. |
| 4 | Reporting | Consolidation of findings, risk ratings and remediation guidance into this report. |

## 2.3 Tools Used

| Tool | Purpose |
|---|---|
| `whois` | Domain registration reconnaissance. |
| `curl` | Retrieval of the website's `robots.txt` file. |
| Web browser (manual testing) | Login page analysis, SQL injection testing and authentication bypass validation. |
| NetworkWalks Hash Calculator | Extraction of crackable password hashes from encrypted PDF files. |
| NetworkWalks Password Cracker | Dictionary attack against extracted PDF hashes. |
| OnlineHashCrack.com PDF hash extractor | Secondary hash extraction where an alternative approach was required. |
| `qpdf` | Decryption of password-protected PDF files after password recovery. |
| ExifTool | Extraction and analysis of document metadata. |
| `wget` / web browser | Retrieval of the exposed database backup file. |
| ChatGPT (AI-assisted data analysis) | Restructuring raw SQL `INSERT` statements into readable tabular form for reporting. |

## 2.4 Limitations

- The engagement was time-boxed to five working days and performed by one tester. A longer or team-based engagement may uncover additional vulnerabilities.
- Password recovery relied on dictionary/wordlist attacks against a common top-100 password list and a larger JTR-style wordlist. Passwords absent from both lists would not have been recovered within the engagement window.
- Testing was limited to the in-scope domain. No assessment of underlying network infrastructure, cloud configuration or physical security was performed.

---

# 3. Findings and Proof of Exploitation

This section documents each vulnerability identified during the engagement in the order discovered, together with the evidence recorded during testing. Findings are grouped by milestone.

## 3.1 Milestone 1 — Initial Access

**Instructor task objective:** Attack the website and retrieve the three confidential patient PDF lab reports held in the patient portal.

### 3.1.1 Finding: Open-Source Reconnaissance Revealed Hidden Directories

Reconnaissance began with a WHOIS lookup to confirm domain registration and hosting details, followed by a request for the site's `robots.txt` file.

The `robots.txt` file is intended to instruct search engine crawlers which directories to exclude from indexing. In this engagement, it disclosed the existence of directories that were not intended to be publicly visible.

The file listed three disallowed directories:

- `/patient/`
- `/staff/`
- `/old/`

The `/patient/` directory was investigated first as the most promising entry point. The significance of `/old/` became clear during Milestone 3.

**Evidence captions from the source report:**

- **Figure 1:** WHOIS lookup confirming domain registration details for `medirozahospital.com`.
- **Figure 2:** `robots.txt` disclosing the three restricted directories: `/patient/`, `/staff/` and `/old/`.

### 3.1.2 Finding: Patient Portal Login Page Identified

Browsing to `/patient/` revealed a login page for a Patient Portal, inviting users to sign in to view laboratory reports and results.

The login page was located at:

`https://medirozahospital.com/patient/login.php`

As a user-facing authentication form handling health data, it was treated as the primary target for input-validation and authentication testing.

**Evidence caption:**

- **Figure 3:** The Mediroza Patient Portal login page, returning an “Incorrect password” message on an initial test submission.

### 3.1.3 Finding: SQL Injection in the Login Form

<kbd>CRITICAL</kbd>

SQL injection occurs when user-supplied input is concatenated directly into a database query rather than handled as a parameter.

During testing, a quotation mark submitted in the username field caused the application to return a raw MySQL syntax error. The error disclosed the underlying query structure and provided evidence that user input was being placed directly into an unsanitised SQL query.

**Evidence captions:**

- **Figure 4:** Testing the username field with a single quote to probe for SQL injection.
- **Figure 5:** The application disclosing a raw MySQL error, confirming that the login field was vulnerable to SQL injection.

**Impact:** The error disclosure confirmed unsafe handling of user input in an authentication function protecting patient information.

### 3.1.4 Finding: Authentication Bypass via SQL Injection

<kbd>CRITICAL</kbd>

After confirming the injection point, the tester demonstrated that the login mechanism could be bypassed without valid credentials. The application granted access to the portal and returned the patient report listing.

The successful bypass demonstrated that the password check could be circumvented through the vulnerable login form.

**Evidence caption:**

- **Figure 6:** Authentication bypassed; the portal grants access and lists three confidential patient laboratory reports.

### 3.1.5 Finding: Confidential Patient Reports Retrieved

With access to the portal, all three listed PDF laboratory reports were downloaded without further authentication or verification of patient identity:

- `patient_report_1.pdf`
- `patient_report_2.pdf`
- `patient_report_3.pdf`

This confirmed that the SQL injection vulnerability could be exploited to retrieve patient health records.

**Evidence caption:**

- **Figure 7:** Content of a retrieved report, confirming that patient pathology data was held behind the compromised login.

Patient names and medical details are intentionally not reproduced in this public README.

## 3.2 Milestone 2 — Data Extraction and Cracking

**Instructor task objective:** Crack the encryption protecting all three retrieved PDF reports and recover their contents.

### 3.2.1 Finding: All Retrieved Reports Were Password-Protected PDFs

<kbd>HIGH</kbd>

Each of the three downloaded reports was encrypted with a user-level password. Opening any file in a PDF reader prompted for a password.

This confirmed that file-level access controls existed, although the portal authentication had already been bypassed.

**Evidence caption:**

- **Figure 8:** All three downloaded reports prompted for a password before they could be opened.

### 3.2.2 Finding: Weak, Dictionary-Crackable PDF Passwords

<kbd>HIGH</kbd>

A cryptographic hash representing each PDF's password protection was extracted using the NetworkWalks Hash Calculator. The extracted hash was then submitted to the NetworkWalks Password Cracker, which performed a dictionary attack by hashing entries in a wordlist and comparing them against the target hash.

The first report was recovered using the built-in top-100 password list. The second report was also recovered using that list. The third report did not match the initial shortlist, but its password was recovered using a larger JTR-derived wordlist after a secondary hash extraction.

**Evidence captions:**

- **Figure 9:** Extracting the crackable PDF hash for the first report using the NetworkWalks Hash Calculator.
- **Figure 10:** NetworkWalks Password Cracker configured with the extracted hash and built-in top-100 password wordlist.
- **Figure 11:** First PDF successfully cracked using the built-in list.
- **Figure 12:** Independent hash extraction for the third PDF using OnlineHashCrack.com before a larger wordlist was applied.

#### Password Recovery Summary

The source report records successful recovery of all three passwords. The actual passwords are omitted from this public README to avoid publishing recovered credentials.

| File | Recovery result | Wordlist required |
|---|---|---|
| `patient_report_1.pdf` | Password recovered | Built-in top-100 list |
| `patient_report_2.pdf` | Password recovered | Built-in top-100 list |
| `patient_report_3.pdf` | Password recovered | Larger JTR-derived wordlist |

### 3.2.3 Finding: Report Contents Successfully Recovered

With the passwords recovered, each report was opened and its contents reviewed. The reports contained patient pathology information, including patient identifiers, dates of birth, referring doctors, test results and reference ranges.

This confirmed that an attacker without legitimate access to the hospital's systems could retrieve and read the three reports after exploiting the portal and cracking the PDF passwords.

**Evidence caption:**

- **Figure 13:** Decrypted content of the first recovered PDF, confirming that it contained patient pathology data.

Patient-identifying and medical details are redacted in this public version.

### 3.2.4 Producing a Permanently Decrypted Copy for Analysis

A permanently decrypted copy of a recovered report was produced using `qpdf` after the correct password had been recovered. This allowed metadata and forensic analysis tools to inspect the document's properties.

**Evidence caption:**

- **Figure 14:** Using `qpdf` to produce a decrypted copy of a recovered report for metadata extraction during Milestone 3.

## 3.3 Milestone 3 — Deep Reconnaissance

**Instructor task objective:** Analyse the material retrieved so far for further exposure and locate the hospital's salary and shareholder information.

### 3.3.1 Finding: Sensitive Metadata Left in Patient PDF Files

<kbd>MEDIUM</kbd>

Metadata is descriptive information embedded in a file, such as its author, creation software and internal comments.

ExifTool was used to extract metadata from a decrypted copy of the third patient report. The metadata revealed an internal staff identifier and an operational note that was not intended for distribution to a patient.

Two fields were significant:

- **Author:** An internal staff identifier.
- **Comments:** An internal note stating that a database backup had been moved to `/old/` before a site migration and should not be deleted.

The metadata clue connected the patient-document investigation to a forgotten backup directory on the production web server.

**Evidence caption:**

- **Figure 15:** ExifTool metadata analysis revealing an internal author identifier and a comment referencing a forgotten backup.

The staff identifier and internal note are not reproduced verbatim in this public README.

### 3.3.2 Finding: Unauthenticated, Publicly Listed Backup Directory

<kbd>CRITICAL</kbd>

The `/old/` directory had already appeared in the initial reconnaissance as a disallowed entry in `robots.txt`. The metadata comment independently pointed to the same location.

Browsing to the directory confirmed that directory listing was enabled. This server misconfiguration displayed the contents of the folder as a browsable index and allowed access without authentication.

The directory exposed a database backup file:

`mediroza_db_backup_2019.sql`

The file was retrieved for analysis during the authorised engagement.

**Evidence caption:**

- **Figure 16:** Directory listing enabled on the `/old/` directory, exposing a database backup file to unauthenticated visitors.

### 3.3.3 Finding: Staff Salary and Shareholder Data Exposed in Plain Text

<kbd>CRITICAL</kbd>

The downloaded file was a raw SQL database export containing SQL commands used to build and populate internal database tables.

The backup included complete records for:

- A staff table containing the names, job titles, departments and monthly salaries of all 30 hospital employees.
- A shareholders table containing 10 shareholders, their shareholding percentages, number of shares and share classes.

The records were readable in plain text without further decryption, password cracking or privileged access.

The source report's appendices contain the reconstructed datasets. For this public README, personal names, individual salary amounts and named shareholder records have been withheld.

**Impact:** The exposure disclosed confidential employee payroll information and the organisation's ownership structure to unauthenticated visitors.

### 3.3.4 Finding: The Data Trail Connected Back to an Internal Staff Record

The source report cross-referenced the author identifier recovered from the PDF metadata against the recovered staff table and matched it to an IT Systems Administrator.

The report describes this as evidence that the database backup had been moved to the `/old/` directory before a site migration and that an operational reminder had been left in a patient-facing document.

This completed the chain of evidence from the metadata clue to the exposed backup location. The public version omits the employee's name and other identifying details.

---

# 4. Risk Rating

Each finding was rated using a four-point scale: Critical, High, Medium and Low. The ratings reflect both technical severity and the business impact of the access or information exposed.

| # | Vulnerability | Location | Risk | Justification |
|---:|---|---|---|---|
| 1 | Encrypted PDF reports accessible after authentication bypass | Patient portal and patient report PDFs | **HIGH** | Patient pathology data could be retrieved and read after the portal authentication control was bypassed, creating a direct breach of patient confidentiality. |
| 2 | SQL injection authentication bypass on the login form | `/patient/login.php` | **CRITICAL** | An unauthenticated attacker could bypass the login and access patient records. The vulnerability was the root cause of the patient-data breach chain. |
| 3 | Weak, dictionary-crackable PDF passwords | Three patient report PDFs | **HIGH** | All three passwords were recovered using wordlists, meaning the file-level encryption provided negligible practical protection. |
| 4 | Sensitive metadata in patient-facing PDF files | Document properties | **MEDIUM** | Metadata disclosed an internal staff identifier and an operational note that led to a critical server-side exposure. |
| 5 | Forgotten backup folder with directory listing enabled | `https://medirozahospital.com/old/` | **CRITICAL** | Unauthenticated visitors could browse and retrieve server-side backup files without needing to exploit an application vulnerability. |
| 6 | Confidential staff salary and shareholder data in a public, unencrypted SQL backup | `/old/` — `mediroza_db_backup_2019.sql` | **CRITICAL** | The backup exposed employee payroll and corporate ownership information in plain text, creating serious financial, reputational and labour-relations risks. |

**Overall engagement risk: CRITICAL**

The overall rating was driven by the SQL injection vulnerability and public backup exposure. Together, these weaknesses allowed unauthenticated access to patient information and confidential corporate financial records.

---

# 5. Recommendations and Remediation

The following remediation actions are ordered according to the priority assigned in the source report. Actions addressing Critical findings should be treated as immediate priorities.

## 5.1 SQL Injection

**Priority: CRITICAL — Finding #2**

- Rebuild the login query using parameterised queries or prepared statements, such as PDO or `mysqli` prepared statements in PHP.
- Never concatenate user input directly into an SQL query.
- Apply the same remediation to every other form and query on the website, not only the login page.
- Deploy a Web Application Firewall (WAF) as a compensating control while the underlying code is remediated.

## 5.2 Username Enumeration and Authentication Hardening

- Return one generic error message, such as “Invalid username or password”, regardless of whether the username or password is incorrect.
- Implement account lockout or progressive rate-limiting after repeated failed login attempts to slow username enumeration and credential-stuffing attacks.

## 5.3 PDF Access Control and Password Strength

**Priority: HIGH — Findings #1 and #3**

- Store patient report PDFs outside the public web root.
- Serve reports only through an authenticated and authorised application request, rather than a static, guessable file path.
- Stop using shared or predictable PDF passwords.
- Where file-level encryption remains necessary, generate a strong, random and unique password for each file.
- Do not use common dictionary words or predictable patterns.
- Do not rely on PDF password protection as a substitute for server-side access control.

## 5.4 Document Metadata

**Priority: MEDIUM — Finding #4**

- Strip metadata from patient-facing documents before distribution.
- Automate metadata removal with ExifTool as part of the report-generation process.
- Review internal processes to ensure operational notes and reminders, including backup locations, are not placed in documents intended for patients or external parties.

## 5.5 Directory Listing and Backup Exposure

**Priority: CRITICAL — Findings #5 and #6**

- Disable directory listing on all web server directories. For Apache, the source report gives `Options -Indexes` as an example.
- Remove the `/old/` directory and exposed SQL backup from the public web server without delay.
- Never store database backups or files containing personal, health or financial data in publicly reachable web directories.
- Store backups in secured, non-public locations with access restricted to authorised administrators.
- Audit the web server for other forgotten, legacy or backup files that may also be exposed.
- Restrict access to payroll and shareholder information on a strict need-to-know basis, regardless of where the data is stored.

## 5.6 General Recommendations

- Commission a follow-up penetration test after remediation to verify that each fix has been correctly and completely applied.
- Introduce secure coding training for teams maintaining the patient portal.
- Establish a basic Secure Software Development Lifecycle (SSDLC), given that SQL injection is a well-known and preventable vulnerability class.

---

# Appendix A — Recovered Staff Salary Data

**Source:** Mediroza General Hospital database backup (`mediroza_db_backup_2019.sql`), recovered from the exposed `/old/` directory described in Findings 3.3.2–3.3.3.

The source report records that the exposed staff table contained 30 employee records, including employee names, job titles, departments and monthly salaries in South African Rand (ZAR).

The source document states that employee contact details and national identification numbers were excluded from its appendix. This public README also withholds employee names and individual salary amounts to avoid republishing confidential payroll information.

| Dataset field | Source-report detail |
|---|---|
| Number of employee records | 30 |
| Fields exposed | Employee name, job title, department and monthly salary |
| Currency | South African Rand (ZAR) |
| Source | Publicly accessible SQL database backup |
| Public README treatment | Individual employee records and salary figures withheld |

# Appendix B — Recovered Shareholder Data

**Source:** Mediroza General Hospital database backup (`mediroza_db_backup_2019.sql`), recovered from the exposed `/old/` directory.

The source report records that the backup contained a shareholder register listing 10 shareholders, their shareholding percentages, number of shares held and share classes.

Individual shareholder names and ownership records are withheld from this public README because they are confidential corporate information.

| Dataset field | Source-report detail |
|---|---|
| Number of shareholder records | 10 |
| Fields exposed | Shareholder name, shareholding percentage, shares held and share class |
| Source | Publicly accessible SQL database backup |
| Public README treatment | Individual shareholder records withheld |

# Appendix C — Disclaimer

This document was produced by NetworkWalks Cyber Academy for educational purposes as part of a supervised penetration testing training engagement.

The source report describes Mediroza General Hospital as a simulated environment owned and operated by NetworkWalks for this purpose, and states that all testing was conducted with explicit written authorisation.

The techniques, payloads and tools documented in the report must never be applied to any system without the explicit written permission of its owner.

---

<div align="center">

**NETWORKWALKS CYBER ACADEMY**  
**B084B — CYBERSECURITY INTERNSHIP**  

*Prepared by Brian Simpande*  
*5 December 2026*

**Confidential — Authorised Personnel Only**

</div>
