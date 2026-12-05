<div align="center">
🛡️ PENETRATION TESTING REPORT
🎯 WEEK 4 | 🔐 CYBERSECURITY | 🎓 NETWORKWALKS
![Batch](https://img.shields.io/badge/Batch-B084-blue?style=flat-square)
![Assessment](https://img.shields.io/badge/Assessment-Penetration%20Testing-orange?style=flat-square)
![Risk](https://img.shields.io/badge/Overall%20Risk-CRITICAL-red?style=flat-square)
</div>
---
<table align="center" width="80%">
<tr><th align="left">FIELD</th><th align="left">DETAIL</th></tr>
<tr><td><strong>Penetration Tester</strong></td><td>Brian Simpande</td></tr>
<tr><td><strong>Programme</strong></td><td>B084 – NetworkWalks</td></tr>
<tr><td><strong>Target</strong></td><td>Mediroza General Hospital training environment</td></tr>
<tr><td><strong>Assessment</strong></td><td>Authorised black-box penetration test</td></tr>
<tr><td><strong>Duration</strong></td><td>5 days</td></tr>
<tr><td><strong>Report date</strong></td><td>5 December 2026</td></tr>
</table>
> ⚠️ \*\*Authorisation and confidentiality:\*\* The source report describes the target as a controlled NetworkWalks training environment tested with written authorisation. This public README omits patient identifiers, individual salary details, recovered passwords and named shareholder records. Do not test systems without explicit written permission.
📑 Contents
Executive Summary
Scope and Methodology
Findings and Evidence
Risk Assessment
Recommendations
Appendices
---
📌 1. Executive Summary
A five-day black-box assessment was conducted against the Mediroza General Hospital training website and patient portal. The assessment identified weaknesses that could be chained to access patient reports and retrieve an exposed database backup.
The main issues were an SQL injection vulnerability in the patient portal, weak passwords protecting downloaded PDF reports, sensitive information in document metadata, and a publicly accessible backup directory.
<kbd>🔴 OVERALL RISK: CRITICAL</kbd>
Key findings
#	Finding	Risk
1	SQL injection enabled patient-portal authentication bypass	🔴 Critical
2	Three patient PDF reports were retrieved; passwords were dictionary-crackable	🟠 High
3	PDF metadata disclosed an internal backup-location clue	🟡 Medium
4	Public directory listing exposed a legacy backup folder	🔴 Critical
5	Unencrypted SQL backup exposed staff salary and shareholder records	🔴 Critical
Milestone summary
Milestone	Outcome
Initial access	✅ Achieved
Data extraction and password recovery	✅ Achieved
Deep reconnaissance	✅ Achieved
Final report	✅ Completed
---
🔍 2. Scope and Methodology
Target: `https://medirozahospital.com`
The assessment followed a black-box approach. No application credentials, source code or internal architecture documents were supplied before testing.
Scope and rules
Testing was limited to the target domain and its subdirectories.
No social engineering or denial-of-service testing was conducted.
Activities were performed within the authorised training engagement.
Method
Reconnaissance: Domain and website information was reviewed, including `robots.txt`.
Initial access: The patient portal login was examined for input-validation weaknesses.
Data recovery: Retrieved PDF files were assessed for password protection.
Deep reconnaissance: Document metadata was reviewed for further exposure clues.
Reporting: Findings, risks and remediation actions were documented.
Tools used
`whois` · `curl` · Web browser · NetworkWalks Hash Calculator · NetworkWalks Password Cracker · `qpdf` · ExifTool · `wget` · ChatGPT for SQL data formatting.
---
🧪 3. Findings and Evidence
3.1 Initial Access
Reconnaissance: The website's `robots.txt` file disclosed `/patient/`, `/staff/` and `/old/` directories. The patient directory led to the portal login page.
SQL injection: A test input caused the application to return a raw MySQL syntax error, indicating unsafe handling of user input.
Authentication bypass: Further testing demonstrated that the login control could be bypassed, exposing a listing of three patient PDF reports.
Evidence to include:
WHOIS and `robots.txt` results.
Patient portal login page.
Database error response.
Portal access and report listing.
3.2 Data Extraction and Password Recovery
All three retrieved PDF reports were password-protected. Hashes were extracted and tested against wordlists.
Report	Result
`patient\_report\_1.pdf`	✅ Password recovered
`patient\_report\_2.pdf`	✅ Password recovered
`patient\_report\_3.pdf`	✅ Password recovered using a larger wordlist
The recovered passwords allowed the reports to be opened and their contents reviewed.
Evidence to include: PDF password prompts, hash extraction, password-cracking results and a redacted view of a recovered report.
3.3 Deep Reconnaissance
Metadata clue: ExifTool identified an internal author field and a comment referring to a backup stored in `/old/`.
Public backup directory: The `/old/` directory allowed unauthenticated directory browsing. A database backup named `mediroza\_db\_backup\_2019.sql` was accessible.
Data exposure: The SQL export contained:
Records for 30 hospital employees, including job titles, departments and monthly salaries.
Records for 10 shareholders, including shareholding percentages, number of shares and share classes.
The source report also cross-referenced a staff identifier in the document metadata with the recovered staff table.
Evidence to include: Redacted metadata output, directory listing and redacted database-table evidence.
---
⚠️ 4. Risk Assessment
Finding	Severity
Patient portal SQL injection and authentication bypass	🔴 Critical
Patient reports accessible following authentication bypass	🟠 High
Weak PDF passwords	🟠 High
Sensitive document metadata	🟡 Medium
Publicly accessible backup directory	🔴 Critical
Unencrypted staff and shareholder data	🔴 Critical
Overall rating: CRITICAL
The most serious risks arose from the authentication bypass and the publicly accessible database backup. Together, these weaknesses exposed patient information and confidential organisational records.
---
🛠️ 5. Recommendations
Priority	Recommended action
🔴 Critical	Replace dynamically constructed SQL queries with parameterised queries or prepared statements.
🔴 Critical	Remove public backups, disable directory listing and store backups outside the web root.
🔴 Critical	Restrict access to patient, payroll and shareholder information to authorised users.
🟠 High	Store patient PDFs outside public directories and serve them through authenticated access controls.
🟠 High	Use strong, unique passwords where PDF encryption is required.
🟡 Medium	Remove internal comments and sensitive metadata from documents before distribution.
🔵 Follow-up	Conduct a verification test after remediation and introduce secure coding practices.
---
📂 6. Appendices
Appendix A — Staff Salary Data
The source report records 30 employee entries containing names, job titles, departments and monthly salaries in South African Rand (ZAR). Individual records are withheld from this public repository.
Appendix B — Shareholder Data
The source report records 10 shareholder entries, including shareholding percentages, shares held and share classes. Individual records are withheld.
Appendix C — Disclaimer
This report documents an authorised educational penetration-testing exercise in a controlled NetworkWalks training environment, as described in the source report. The techniques must not be used against systems without explicit written permission.
---
<div align="center">
🎓 NETWORKWALKS | B084 – CYBERSECURITY
Prepared by Brian Simpande
🛡️ END OF 
