<div align="center">

# 🛡️ PENETRATION TESTING ENGAGEMENT REPORT

**🎯 WEEK 4 | 🔐 CYBERSECURITY | 🎓 NETWORKWALKS**

![Batch](https://img.shields.io/badge/Batch-B084B-blue?style=flat-square)
![Assessment](https://img.shields.io/badge/Assessment-Penetration%20Testing-orange?style=flat-square)
![Overall Risk](https://img.shields.io/badge/Overall%20Risk-CRITICAL-red?style=flat-square)
![Classification](https://img.shields.io/badge/Classification-Confidential-lightgrey?style=flat-square)

</div>

<table align="center" width="85%">
<tr><th align="left">FIELD</th><th align="left">DETAIL</th></tr>
<tr><td><strong>Prepared for</strong></td><td>Mediroza General Hospital</td></tr>
<tr><td><strong>Prepared by</strong></td><td>Brian Simpande</td></tr>
<tr><td><strong>Programme/Batch</strong></td><td>B084B – NetworkWalks Cybersecurity Internship</td></tr>
<tr><td><strong>Engagement type</strong></td><td>Black-box penetration test</td></tr>
<tr><td><strong>Target</strong></td><td><code>https://medirozahospital.com</code></td></tr>
<tr><td><strong>Engagement duration</strong></td><td>5 days</td></tr>
<tr><td><strong>Authorisation</strong></td><td>Written authorisation stated in the source report</td></tr>
<tr><td><strong>Report date</strong></td><td>5 December 2026</td></tr>
<tr><td><strong>Classification</strong></td><td>Confidential – Authorised Personnel Only</td></tr>
</table>

> ⚠️ **Authorisation and public-repository notice:** The source report describes the target as a simulated NetworkWalks training environment and states that testing was conducted with written authorisation. Never test systems without explicit written permission. This public README intentionally excludes patient identifiers, recovered passwords, individual employee salary records and named shareholder records. Keep the unredacted report and original evidence in an access-controlled location.

## 📑 Contents

1. [Executive Summary](#-1-executive-summary)
2. [Scope and Methodology](#-2-scope-and-methodology)
3. [Findings and Proof of Exploitation](#-3-findings-and-proof-of-exploitation)
4. [Risk Rating](#-4-risk-rating)
5. [Recommendations and Remediation](#-5-recommendations-and-remediation)
6. [Appendices](#-6-appendices)

---

## 📌 1. Executive Summary

### 1.0 Letter of Authorisation

| Field | Detail |
|---|---|
| Project | Penetration Testing Project – Mediroza General Hospital |
| Date of issue | 2 December 2026 |
| Client/target owner | NetworkWalks.com |
| Authorised tester | Brian Simpande |
| Programme/batch | B084B – NetworkWalks Cybersecurity Internship |
| Authorisation period | 2 December 2026, for the documented testing engagement |

NetworkWalks Cyber Academy conducted a five-day black-box penetration test against the public-facing Mediroza General Hospital web application and patient portal. The objective was to assess the security of the portal and supporting infrastructure from the perspective of an unauthenticated external attacker.

The assessment identified a chain of weaknesses that enabled access to patient reports and exposed a publicly accessible database backup. The testing progressed from website reconnaissance to an authentication bypass, recovery of three encrypted pathology reports and discovery of an unsecured SQL backup containing staff and shareholder information.

The findings demonstrate how several weaknesses could be combined by an attacker without prior credentials or insider knowledge to access sensitive health and corporate information.

### 1.1 Key Findings

| # | Finding | Risk |
|---:|---|---|
| 1 | SQL injection in the patient portal allowed authentication bypass. | 🔴 Critical |
| 2 | Three patient pathology reports were retrieved; their PDF passwords were dictionary-crackable. | 🟠 High |
| 3 | PDF metadata disclosed an internal note referring to a forgotten backup location. | 🟡 Medium |
| 4 | The legacy `/old/` directory was publicly accessible with directory listing enabled. | 🔴 Critical |
| 5 | An unencrypted SQL backup exposed staff salary and shareholder records. | 🔴 Critical |

### 1.2 Overall Risk to the Client

<kbd>🔴 OVERALL ENGAGEMENT RISK: CRITICAL</kbd>

The combination of an authentication bypass on a system handling patient health data and unauthenticated access to payroll and shareholder records represents an unacceptable level of risk.

The report identifies potential patient confidentiality, reputational, labour-relations and regulatory consequences. Urgent remediation is recommended, beginning with the SQL injection vulnerability and public backup exposure.

### 1.3 Milestone Achievement Summary

| Milestone | Deliverable | Status |
|---|---|---|
| M1 – Initial Access | Reconnaissance, SQL injection confirmation, authentication bypass and retrieval of three reports. | ✅ Achieved |
| M2 – Data Extraction and Cracking | Hash extraction, recovery of all three PDF passwords and review of report contents. | ✅ Achieved |
| M3 – Deep Reconnaissance | Metadata investigation, discovery of `/old/` and recovery of the exposed database backup. | ✅ Achieved |
| M4 – Reporting | Findings, risk ratings and remediation guidance documented. | ✅ Achieved |

---

## 🔍 2. Scope and Methodology

### 2.1 Target and Scope

The engagement covered one target: the public website and patient portal at `https://medirozahospital.com`.

No credentials, source code, architecture diagrams or internal documentation were supplied before testing. The assessment therefore followed a black-box approach simulating an anonymous external attacker.

**Rules of engagement**

- Testing was restricted to the `medirozahospital.com` domain and its subdirectories.
- No social engineering of hospital staff or patients was performed.
- No denial-of-service (DoS) techniques were used.
- No testing was conducted outside the agreed scope.
- Written authorisation was stated to cover the five-day engagement.

### 2.2 Methodology

The assessment followed four stages:

1. **Initial Access:** Open-source reconnaissance, identification of exposed entry points and testing of the patient portal authentication mechanism.
2. **Data Extraction and Cracking:** Recovery of password protection on the three PDF reports obtained from the portal.
3. **Deep Reconnaissance:** Forensic review of recovered file metadata and investigation of further server-side exposure.
4. **Reporting:** Consolidation of findings, risk ratings and remediation guidance.

### 2.3 Tools Used

| Tool | Purpose |
|---|---|
| `whois` | Domain registration reconnaissance |
| `curl` | Retrieval of `robots.txt` |
| Web browser | Manual login-page analysis and validation |
| NetworkWalks Hash Calculator | Extraction of PDF password hashes |
| NetworkWalks Password Cracker | Dictionary testing of extracted hashes |
| OnlineHashCrack.com | Secondary PDF hash extraction |
| `qpdf` | Decryption of PDFs after password recovery |
| ExifTool | Document metadata analysis |
| `wget` / browser | Retrieval of the exposed backup |
| ChatGPT | Formatting raw SQL records for reporting |

### 2.4 Limitations

- The engagement was limited to five working days and conducted by one tester.
- Password recovery relied on a common top-100 password list and a larger JTR-style wordlist. Passwords absent from those lists might not have been recovered within the engagement window.
- Testing was restricted to the in-scope domain. Underlying network infrastructure, cloud configuration and physical security were not assessed.

---

## 🧪 3. Findings and Proof of Exploitation

This section presents the findings in the order in which they were discovered. Evidence images should be uploaded to the repository's `evidence/` folder and inserted at the indicated locations.

### 3.1 Milestone 1 – Initial Access

**Objective:** Assess the website and retrieve the three confidential patient PDF laboratory reports held in the patient portal.

#### 3.1.1 🔎 Open-Source Reconnaissance Revealed Hidden Directories

Reconnaissance began with a WHOIS lookup to confirm domain registration details, followed by a request for the site's `robots.txt` file.

The file disclosed three directories:

- `/patient/`
- `/staff/`
- `/old/`

The `/patient/` directory was investigated first. The significance of `/old/` became clear during Milestone 3.

**Evidence 1 – WHOIS lookup**

![Figure 1 – WHOIS lookup](evidence/01-whois-lookup.png)

*Figure 1: WHOIS lookup confirming domain registration details for medirozahospital.com.*

**Evidence 2 – robots.txt**

![Figure 2 – robots.txt output](evidence/02-robots-txt.png)

*Figure 2: robots.txt disclosing the restricted directories /patient/, /staff/ and /old/.*

#### 3.1.2 🔐 Patient Portal Login Page Identified

Browsing to `/patient/` revealed a Patient Portal login page inviting users to sign in to view laboratory reports and results.

**Evidence 3 – Patient portal**

![Figure 3 – Patient portal login page](evidence/03-patient-portal-login.png)

*Figure 3: Mediroza Patient Portal login page, displaying an incorrect-password response during an initial test.*

#### 3.1.3 ⚠️ SQL Injection in the Login Form – Critical

SQL injection occurs when user-supplied input is inserted directly into a database query instead of being handled safely as a parameter.

During testing, a quotation mark entered in the username field caused the application to return a raw MySQL syntax error. The response disclosed part of the underlying query structure and confirmed unsafe handling of user input.

**Evidence 4 – Input testing**

![Figure 4 – SQL injection input test](evidence/04-sql-injection-input.png)

*Figure 4: Testing the username field with a quotation mark to check for SQL injection.*

**Evidence 5 – Database error**

![Figure 5 – MySQL error response](evidence/05-mysql-error.png)

*Figure 5: Raw MySQL error response confirming that the login field was vulnerable to SQL injection.*

#### 3.1.4 🚪 Authentication Bypass via SQL Injection – Critical

Further testing confirmed that the login control could be bypassed without valid credentials. The application granted access to the portal and returned the patient report listing.

**Evidence 6 – Portal access**

![Figure 6 – Authentication bypass result](evidence/06-authentication-bypass.png)

*Figure 6: The portal granting access and displaying three confidential patient laboratory reports after the authentication control was bypassed.*

#### 3.1.5 📄 Confidential Patient Reports Retrieved

After access was obtained, the three listed PDF laboratory reports were downloaded without further authentication or verification of patient identity:

- `patient_report_1.pdf`
- `patient_report_2.pdf`
- `patient_report_3.pdf`

This demonstrated that the login vulnerability could be used to retrieve patient health records.

**Evidence 7 – Retrieved report**

![Figure 7 – Redacted patient report](evidence/07-retrieved-report-redacted.png)

*Figure 7: Redacted view of a retrieved report, demonstrating that patient pathology information was accessible through the compromised portal.*

### 3.2 Milestone 2 – Data Extraction and Cracking

**Objective:** Recover the contents of all three password-protected PDF reports.

#### 3.2.1 🔒 Retrieved Reports Were Password-Protected – High

Each downloaded report was encrypted with a user-level password. Opening the files in a PDF reader prompted for a password.

**Evidence 8 – PDF password prompts**

![Figure 8 – PDF password prompts](evidence/08-pdf-password-prompts.png)

*Figure 8: The three downloaded PDF reports prompting for passwords before they could be opened.*

#### 3.2.2 🧩 Weak, Dictionary-Crackable PDF Passwords – High

A cryptographic hash representing each PDF's password protection was extracted using the NetworkWalks Hash Calculator. The extracted hashes were then tested with the NetworkWalks Password Cracker.

The first report was recovered using the built-in top-100 password list. The second report was also recovered using that list. The third required a larger JTR-style wordlist after secondary hash extraction.

**Evidence 9 – Hash extraction**

![Figure 9 – PDF hash extraction](evidence/09-pdf-hash-extraction.png)

*Figure 9: Extracting the password hash for the first patient report using the NetworkWalks Hash Calculator.*

**Evidence 10 – Password cracker**

![Figure 10 – Password cracker configuration](evidence/10-password-cracker.png)

*Figure 10: NetworkWalks Password Cracker configured with the extracted hash and built-in wordlist.*

**Evidence 11 – Successful recovery**

![Figure 11 – Password recovery result](evidence/11-password-recovery.png)

*Figure 11: Successful password recovery for the first PDF report. The recovered password is not displayed in this public repository.*

**Evidence 12 – Secondary hash extraction**

![Figure 12 – Secondary hash extraction](evidence/12-secondary-hash-extraction.png)

*Figure 12: Secondary hash extraction used during recovery of the third PDF report.*

#### 3.2.3 📂 Report Contents Recovered

All three passwords were recovered, allowing the reports to be opened and reviewed. The documents contained patient pathology information, including identifiers, dates of birth, referring doctors, test results and reference ranges.

Patient-identifying and medical details are excluded from this public README.

**Evidence 13 – Decrypted report**

![Figure 13 – Redacted decrypted report](evidence/13-decrypted-report-redacted.png)

*Figure 13: Redacted view of a recovered PDF confirming access to patient pathology information.*

#### 3.2.4 🧾 Decrypted Copy Prepared for Metadata Analysis

A decrypted copy of a recovered report was prepared using `qpdf` so that its document properties could be examined.

**Evidence 14 – qpdf operation**

![Figure 14 – qpdf decrypted copy](evidence/14-qpdf-decryption.png)

*Figure 14: Using qpdf to prepare a decrypted copy of a recovered report for metadata analysis.*

### 3.3 Milestone 3 – Deep Reconnaissance

**Objective:** Examine recovered material for further exposure and investigate the hospital's salary and shareholder information.

#### 3.3.1 🕵️ Sensitive Metadata in Patient PDF – Medium

ExifTool was used to examine the metadata of a decrypted patient report. The metadata contained an internal author identifier and an operational comment referring to a database backup stored in `/old/`.

This clue connected the document analysis to the directory identified during initial reconnaissance.

**Evidence 15 – Metadata analysis**

![Figure 15 – Redacted metadata output](evidence/15-metadata-analysis-redacted.png)

*Figure 15: Redacted ExifTool output showing internal document metadata and a reference to the backup location.*

#### 3.3.2 🗂️ Publicly Accessible Backup Directory – Critical

The `/old/` directory was accessible without authentication and had directory listing enabled. Visitors could browse the folder contents and access the database backup file:

`mediroza_db_backup_2019.sql`

The file was downloaded for analysis during the authorised engagement.

**Evidence 16 – Exposed backup directory**

![Figure 16 – Backup directory listing](evidence/16-backup-directory.png)

*Figure 16: Directory listing enabled on /old/, exposing a database backup file to unauthenticated visitors.*

#### 3.3.3 📊 Staff Salary and Shareholder Data Exposed – Critical

The downloaded file was a plain-text SQL database export. It contained records for two tables:

- **Staff table:** 30 employee records, including names, job titles, departments and monthly salaries in South African Rand (ZAR).
- **Shareholders table:** 10 shareholder records, including names, shareholding percentages, number of shares and share classes.

The raw SQL records were restructured into readable tables for analysis. Individual records are not reproduced in this public README because they contain confidential employee and corporate information.

#### 3.3.4 🔗 Metadata and Staff-Record Correlation

The source report cross-referenced the author identifier found in the PDF metadata with the recovered staff table and identified a matching IT Systems Administrator record.

This completed the evidence trail from the document metadata to the exposed backup directory. The employee's identity and personal details are withheld from this public version.

---

## ⚠️ 4. Risk Rating

Findings were assessed using a four-level scale: Critical, High, Medium and Low. Ratings reflect technical severity and the business impact of the information or access exposed.

| # | Vulnerability | Location | Risk |
|---:|---|---|---|
| 1 | Encrypted PDF reports accessible after authentication bypass | Patient portal and report PDFs | 🟠 High |
| 2 | SQL injection authentication bypass | `/patient/login.php` | 🔴 Critical |
| 3 | Weak, dictionary-crackable PDF passwords | Three patient report PDFs | 🟠 High |
| 4 | Sensitive metadata in patient-facing PDF | Document properties | 🟡 Medium |
| 5 | Forgotten backup folder with directory listing enabled | `/old/` | 🔴 Critical |
| 6 | Staff salary and shareholder data in public, unencrypted SQL backup | `/old/mediroza_db_backup_2019.sql` | 🔴 Critical |

**Overall engagement risk: CRITICAL**

The two principal Critical server-side findings were the SQL injection vulnerability and public backup exposure. Together, they enabled unauthorised access to patient information and confidential corporate financial records.

---

## 🛠️ 5. Recommendations and Remediation

Critical findings should be treated as immediate action items.

### 5.1 SQL Injection – Critical

- Rebuild the login query using parameterised queries or prepared statements, such as PDO or `mysqli` prepared statements in PHP.
- Never concatenate user input directly into an SQL query.
- Apply the same remediation to every other form and query on the website.
- Deploy a Web Application Firewall (WAF) as a compensating control while the underlying code is corrected.

### 5.2 Username Enumeration and Authentication Hardening

- Return one generic error message, such as **“Invalid username or password”**, whether the username or password is incorrect.
- Implement account lockout or progressive rate-limiting after repeated failed login attempts.

### 5.3 PDF Access Control and Password Strength – High

- Store patient report PDFs outside the public web root.
- Serve reports only through authenticated and authorised application requests.
- Stop using shared or predictable PDF passwords.
- Where file encryption is required, generate a strong, random and unique password for each file.
- Do not rely on PDF passwords as a substitute for server-side access controls.

### 5.4 Document Metadata – Medium

- Strip metadata from patient-facing documents before distribution.
- Automate metadata removal with ExifTool as part of the report-generation process.
- Ensure operational notes and internal reminders are not included in documents intended for patients or external parties.

### 5.5 Directory Listing and Backup Exposure – Critical

- Disable directory listing on all web server directories. For Apache, the report gives `Options -Indexes` as an example.
- Remove the `/old/` directory and exposed SQL backup from the public web server.
- Never store database backups or files containing personal, health or financial data in publicly reachable web directories.
- Store backups in secured, non-public locations with access limited to authorised administrators.
- Audit the web server for other forgotten, legacy or backup files.
- Restrict access to payroll and shareholder information on a strict need-to-know basis.

### 5.6 General Recommendations

- Conduct a follow-up penetration test after remediation to verify that each fix has been correctly applied.
- Introduce secure coding training for teams maintaining the patient portal.
- Establish a basic Secure Software Development Lifecycle (SSDLC).

---

## 📎 6. Appendices

### Appendix A – Recovered Staff Salary Data

The source report records 30 employee entries in the exposed staff table. The fields included employee name, job title, department and monthly salary in South African Rand (ZAR).

Individual employee names and salary figures are withheld from this public repository. The source report also states that employee contact details and national identification numbers were excluded.

| Dataset detail | Information |
|---|---|
| Records identified | 30 employees |
| Fields exposed | Name, job title, department and monthly salary |
| Currency | South African Rand (ZAR) |
| Source | `mediroza_db_backup_2019.sql` |
| Public version | Individual records withheld |

### Appendix B – Recovered Shareholder Data

The source report records 10 shareholder entries in the exposed database backup. The fields included shareholder name, shareholding percentage, number of shares held and share class.

Individual shareholder records are withheld from this public repository.

| Dataset detail | Information |
|---|---|
| Records identified | 10 shareholders |
| Fields exposed | Name, shareholding percentage, shares held and share class |
| Source | `mediroza_db_backup_2019.sql` |
| Public version | Individual records withheld |

### Appendix C – Disclaimer

This document was produced by NetworkWalks Cyber Academy for educational purposes as part of a supervised penetration-testing training engagement.

The source report describes Mediroza General Hospital as a simulated environment owned and operated by NetworkWalks. It states that all testing was conducted with explicit written authorisation.

The techniques, payloads and tools documented in the report must never be applied to any system without the explicit written permission of its owner.

---

<div align="center">

**🎓 NETWORKWALKS CYBER ACADEMY**

**B084B – CYBERSECURITY INTERNSHIP**

*Prepared by Brian Simpande | 5 December 2026*

**🛡️ END OF REPORT**

</div>
