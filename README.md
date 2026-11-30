# 🛡️ Mediroza General Hospital – Penetration Testing Project

<p align="center">
  <img src="https://img.shields.io/badge/NETWORKWALKS-Cybersecurity-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Project-Penetration%20Testing-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Batch-B082-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Week-04-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
</p>

<p align="center">
  <b>Web Application Security Assessment | Black-Box Penetration Testing</b>
</p>

---

## 📌 Project Overview

This project was completed as part of the **Networkwalks Cybersecurity Training Program – Week 4 (Batch B082)**.

The objective was to perform an authorized black-box penetration test against Mediroza General Hospital's web application, identify security vulnerabilities, demonstrate their potential impact, and document the findings in a professional penetration testing report.

The assessment covered reconnaissance, authentication testing, SQL injection, PDF encryption analysis, metadata investigation, directory listing, and sensitive database exposure.

### 🎯 Project Information

| Category | Details |
|---|---|
| Client | Mediroza General Hospital |
| Project Type | Penetration Testing & Vulnerability Assessment |
| Training Program | Networkwalks |
| Batch | B082 |
| Week | 04 |
| Testing Methodology | Black-Box Penetration Testing |
| Duration | 5 Days |
| Target | `https://medirozahospital.com` |
| Project Status | Completed |

---

## 🎯 Project Objectives

- Perform reconnaissance to identify exposed directories and entry points.
- Analyse authentication mechanisms and identify security weaknesses.
- Test for SQL injection vulnerabilities.
- Demonstrate access to the restricted patient portal within the authorized scope.
- Retrieve and analyse three encrypted patient PDF reports.
- Examine PDF metadata for sensitive information.
- Identify publicly accessible database backups.
- Extract and organize employee salary and shareholder information.
- Prepare a professional penetration testing report.
- Recommend security improvements and remediation measures.

---

# 🗺️ Project Milestones

This project was divided into four major milestones. Each milestone includes its objective, step-by-step explanation, tools used, practical screenshots, and results.

---

<details>
<summary><b>🔍 Milestone 1 – Initial Access</b></summary>

**Focus:** Reconnaissance | Authentication Testing | SQL Injection

### 🎯 Objective

Identify security weaknesses in the hospital's web application, test its authentication mechanism, and demonstrate access to the restricted patient portal to retrieve three confidential PDF reports.

### Step 1 – Initial Reconnaissance

**Tool: Kali Linux, cURL**

I started by performing basic reconnaissance against the target website. I checked the `robots.txt` file to identify directories and paths mentioned by the website.

**Observation:** The file revealed `/patient/`, `/staff/`, and `/old/` directories.

### 📸 Screenshot – robots.txt

![Robots](screenshots/milestone-1/M1-01-robots.png)

---

### Step 2 – Identify the Login Page

**Tool: Web Browser**

I explored the patient directory and identified the login page. This page became the primary entry point for authentication testing.

**Target page:**
```text
https://medirozahospital.com/patient/login.php
```

### 📸 Screenshot – Patient Login Page

![Login](screenshots/milestone-1/M1-02-login.png)

---

### Step 3 – Username Enumeration

**Tool: Web Browser**

I tested the login form using different username values and compared the error messages returned by the application.

**Observation:** Invalid usernames and existing usernames generated different responses, confirming username enumeration.

### 📸 Screenshot – Username Enumeration

![Enumeration](screenshots/milestone-1/M1-03-enumeration.png)

---

### Step 4 – SQL Injection Detection

**Tool: Web Browser**

I tested the username input field and observed a MySQL syntax error in the server response.

This indicated that user input was reaching the database query without proper protection.

### 📸 Screenshot – SQL Injection Detection

![SQL Injection](screenshots/milestone-1/M1-04-sqli.png)

---

### Step 5 – Authentication Bypass

**Tool: Web Browser**

I demonstrated the impact of the identified SQL injection vulnerability within the authorized training environment.

The application allowed access to the restricted patient portal without successfully validating the password.

### 📸 Screenshot – Authentication Bypass

![Login Bypass](screenshots/milestone-1/M1-05-bypass.png)

---

### Step 6 – Retrieve Patient PDF Reports

**Tool: Web Browser**

After accessing the patient portal, I identified three available PDF reports and downloaded them for the next milestone.

**Files identified:**
- `patient_report_1.pdf`
- `patient_report_2.pdf`
- `patient_report_3.pdf`

### 📸 Screenshot – Patient Portal

![Patient Portal](screenshots/milestone-1/M1-06-portal.png)

### 📸 Screenshot – Three Retrieved PDF Reports

![PDF Reports](screenshots/milestone-1/M1-07-reports.png)

---

### ✅ Milestone 1 – Result

- Identified exposed directories through reconnaissance.
- Discovered username enumeration.
- Identified SQL injection.
- Demonstrated authentication bypass.
- Retrieved three encrypted patient PDF reports.

**Key Learning:** Proper authentication, secure input handling, and parameterized SQL queries are essential to protect web applications.

</details>

---

<details>
<summary><b>🔐 Milestone 2 – PDF Encryption Analysis</b></summary>

**Focus:** File Analysis | Hash Extraction | Password Recovery

### 🎯 Objective

Analyse the encryption of all three retrieved PDF reports and recover access to their contents using appropriate password recovery techniques.

### Step 1 – Extract PDF Password Hashes

**Tool: Networkwalks Hash Calculator**

I uploaded each encrypted PDF report to the Hash Calculator and extracted its password hash.

The extracted hashes were used as input for the password recovery process.

### 📸 Screenshot – PDF Hash Extraction

![Hash Extraction](screenshots/milestone-2/M2-01-hash.png)

---

### Step 2 – Recover the First PDF Password

**Tool: Networkwalks Password Cracker, Built-in Wordlist**

I submitted the first PDF hash to the password cracker and tested it against the built-in wordlist.

The password was successfully recovered.

### 📸 Screenshot – First PDF Password Recovery

![Report 1](screenshots/milestone-2/M2-02-report1.png)

---

### Step 3 – Recover the Second PDF Password

**Tool: Networkwalks Password Cracker, Built-in Wordlist**

I repeated the password recovery process for the second PDF report.

The built-in wordlist successfully identified its password.

### 📸 Screenshot – Second PDF Password Recovery

![Report 2](screenshots/milestone-2/M2-03-report2.png)

---

### Step 4 – Test the Third PDF Password

**Tool: Networkwalks Password Cracker**

I submitted the third PDF hash and attempted recovery using the built-in wordlist.

The wordlist was exhausted without finding a match, so I moved to an additional recovery method.

### 📸 Screenshot – Initial Wordlist Failure

![Wordlist Failure](screenshots/milestone-2/M2-04-failure.png)

---

### Step 5 – Recover the Third PDF Password

**Tool: JTR Wordlist**

I used the larger JTR wordlist provided by the instructor to perform additional password testing.

This attempt successfully recovered the third PDF password.

### 📸 Screenshot – JTR Wordlist Success

![JTR Success](screenshots/milestone-2/M2-05-jtr.png)

---

### Step 6 – Decrypt the PDF File

**Tool: qpdf**

After recovering the password, I used qpdf to create an unlocked copy of the third PDF report.

The unlocked file was then ready for further metadata analysis.

### 📸 Screenshot – PDF Decryption Using qpdf

![qpdf](screenshots/milestone-2/M2-06-qpdf.png)

---

### 📊 Password Recovery Results

| PDF File | Recovery Method | Result |
|---|---|---|
| patient_report_1.pdf | Built-in Wordlist | ✅ Successful |
| patient_report_2.pdf | Built-in Wordlist | ✅ Successful |
| patient_report_3.pdf | JTR Wordlist | ✅ Successful |

### ✅ Milestone 2 – Result

- Extracted hashes from all three encrypted PDF reports.
- Recovered passwords for all three reports.
- Successfully used two different wordlists.
- Created an unlocked copy of the third PDF.

**Key Learning:** Weak passwords can be vulnerable to wordlist-based password attacks. A failed attempt with one wordlist does not necessarily mean the password is strong.

</details>

---

<details>
<summary><b>🕵️ Milestone 3 – Deep Reconnaissance & Sensitive Data Exposure</b></summary>

**Focus:** Metadata Analysis | Directory Listing | Database Exposure

### 🎯 Objective

Investigate the retrieved PDF reports, identify hidden information in their metadata, and discover further sensitive data exposed on the hospital server.

The main tasks were:
- Find the salaries of hospital employees.
- Find the shareholder details of the hospital.

### Step 1 – Analyse PDF Metadata

**Tool: ExifTool**

I used ExifTool to inspect the metadata of the unlocked PDF report.

The metadata revealed an author field and a comment containing a clue about an old database backup.

### 📸 Screenshot – PDF Metadata Analysis

![Metadata](screenshots/milestone-3/M3-01-metadata.png)

---

### Step 2 – Investigate the Metadata Clue

**Tool: ExifTool, Web Browser**

I examined the metadata comment and identified a reference to the `/old` directory.

I connected this clue with the directory discovered earlier during reconnaissance.

### 📸 Screenshot – Metadata Author and Comments

![Metadata Clue](screenshots/milestone-3/M3-02-clue.png)

---

### Step 3 – Discover the Exposed Directory

**Tool: Web Browser**

I investigated the `/old/` directory and discovered that directory listing was enabled.

This exposed the filenames of files stored inside the directory, including an old SQL database backup.

### 📸 Screenshot – Exposed Old Directory

![Old Directory](screenshots/milestone-3/M3-03-directory.png)

---

### Step 4 – Download the SQL Database Backup

**Tool: wget**

I identified the database backup file and downloaded it for analysis.

**File identified:** `mediroza_db_backup_2019.sql`

### 📸 Screenshot – SQL Database Backup

![SQL Backup](screenshots/milestone-3/M3-04-backup.png)

---

### Step 5 – Analyse Employee Salary Information

**Tool: SQL Viewer / Text Editor, ChatGPT**

I examined the `staff` table in the SQL backup and identified employee-related information.

The records included employee names, job titles, departments, and monthly salaries.

### 📸 Screenshot – Employee Salary Information

![Staff Data](screenshots/milestone-3/M3-05-staff.png)

---

### Step 6 – Analyse Shareholder Information

**Tool: SQL Viewer / Text Editor, ChatGPT**

I examined the `shareholders` table and organized the available records into a readable format.

The information included shareholder names, share percentages, shares held, and share classes.

### 📸 Screenshot – Hospital Shareholder Information

![Shareholder Data](screenshots/milestone-3/M3-06-shareholders.png)

---

### Step 7 – Correlate Metadata and Employee Records

**Tool: ExifTool, SQL Analysis**

I compared the author information found in the PDF metadata with the employee records in the database backup.

The matching information helped establish a connection between the metadata clue and the staff database.

### 📸 Screenshot – Metadata and Employee Record Correlation

![Correlation](screenshots/milestone-3/M3-07-correlation.png)

---

### 📊 Sensitive Information Discovered

**1. Hospital Employee Information**
- Employee names
- Job titles
- Departments
- Monthly salaries

**2. Hospital Shareholder Information**
- Shareholder names
- Share percentages
- Shares held
- Share classes

### ✅ Milestone 3 – Result

- Identified sensitive information in PDF metadata.
- Discovered an exposed backup directory.
- Retrieved the SQL database backup.
- Extracted employee salary information.
- Extracted shareholder details.
- Connected the metadata clue with the staff database records.

**Key Learning:** Sensitive information can be exposed through file metadata, misconfigured directories, and publicly accessible database backups. Proper file handling and access control are essential.

</details>

---

<details>
<summary><b>📑 Milestone 4 – Professional Penetration Testing Report</b></summary>

**Focus:** Vulnerability Assessment | Risk Analysis | Remediation

### 🎯 Objective

Prepare a professional penetration testing report documenting all identified vulnerabilities, their potential business impact, supporting evidence, risk ratings, and recommended remediation.

### Step 1 – Organize the Assessment Findings

**Tool: Documentation Editor**

I consolidated the findings identified during the previous three milestones.

I organized the vulnerabilities according to their affected locations, technical details, and potential impact.

### 📸 Screenshot – Vulnerability Findings

![Findings](screenshots/milestone-4/M4-01-findings.png)

---

### Step 2 – Prepare the Executive Summary

**Tool: Documentation Editor, ChatGPT**

I prepared an executive summary describing the purpose of the assessment, the overall security condition, and the major findings.

This section provides a high-level overview for readers who may not have a technical background.

### 📸 Screenshot – Executive Summary

<!-- ADD YOUR EXECUTIVE SUMMARY SCREENSHOT HERE -->

---

### Step 3 – Document Scope and Methodology

**Tool: Documentation Editor**

I documented the authorized target, testing scope, black-box methodology, and assessment activities.

This section explains what was tested and how the assessment was conducted.

### 📸 Screenshot – Scope and Methodology

<!-- ADD YOUR SCOPE AND METHODOLOGY SCREENSHOT HERE -->

---

### Step 4 – Document Vulnerabilities and Risk Ratings

**Tool: Documentation Editor**

I documented each vulnerability with its affected location, proof of exploitation, severity, and potential impact.

The findings were classified according to their risk levels: Critical, High, and Medium.

### 📸 Screenshot – Vulnerability Details and Risk Ratings

<!-- ADD YOUR VULNERABILITY DETAILS SCREENSHOT HERE -->

---

### Step 5 – Add Recommendations and Remediation

**Tool: Documentation Editor, ChatGPT**

I added practical recommendations for fixing the identified vulnerabilities.

The recommendations covered secure authentication, prepared SQL statements, file access controls, secure backup storage, and metadata protection.

### 📸 Screenshot – Recommendations and Remediation

<!-- ADD YOUR REMEDIATION SCREENSHOT HERE -->

---

### Step 6 – Prepare the Final Penetration Testing Report

**Tool: PDF Tools**

I organized the report sections and supporting evidence into a professional document.

The final report included the executive summary, scope, methodology, findings, risk ratings, and remediation recommendations.

### 📸 Screenshot – Final Penetration Testing Report

![Final Report](screenshots/milestone-4/M4-02-report.png)

---

### 📊 Final Vulnerability Findings

| No. | Vulnerability | Location | Risk |
|---:|---|---|---|
| 1 | Username Enumeration | patient/login.php | 🟠 Medium |
| 2 | SQL Injection – Login Bypass | patient/login.php | 🔴 Critical |
| 3 | Patient PDF Exposure | patient/reports/ | 🔴 High |
| 4 | Weak PDF Passwords | Patient PDF files | 🔴 High |
| 5 | Sensitive PDF Metadata | patient_report_3.pdf | 🟠 Medium |
| 6 | Directory Listing & Backup Exposure | old/ | 🔴 Critical |
| 7 | Confidential Database Exposure | old/mediroza_db_backup_2019.sql | 🔴 Critical |

### 🛡️ Recommendations and Remediation

| Vulnerability | Recommended Remediation |
|---|---|
| Username Enumeration | Use generic authentication error messages. |
| SQL Injection | Implement prepared statements and parameterized queries. |
| PDF Exposure | Store sensitive files outside the public web root and enforce access controls. |
| Weak PDF Passwords | Use strong, unique passwords and appropriate encryption. |
| Metadata Exposure | Remove unnecessary metadata before distributing documents. |
| Directory Listing | Disable directory browsing and remove exposed backups. |
| Database Exposure | Store database backups securely with strict access controls. |

### ✅ Milestone 4 – Result

- Documented seven security findings.
- Classified vulnerabilities according to severity.
- Included supporting evidence.
- Provided remediation recommendations.
- Prepared the final penetration testing report.

**Key Learning:** A penetration test is not complete until vulnerabilities are documented, their impact is explained, and actionable remediation steps are provided.

</details>

---

## 📊 Overall Vulnerability Assessment

The assessment identified seven security findings across the four milestones.

| Risk Level | Number of Findings |
|---|---:|
| 🔴 Critical | 3 |
| 🟠 High | 2 |
| 🟡 Medium | 2 |
| 🟢 Low | 0 |
| **Total** | **7** |

---

## 🧰 Tools & Technologies

The following tools and technologies were used during the assessment.

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| cURL | Reconnaissance and HTTP requests |
| Web Browser | Web application exploration |
| Networkwalks Hash Calculator | PDF hash extraction |
| Networkwalks Password Cracker | PDF password recovery |
| JTR Wordlist | Password testing |
| qpdf | PDF decryption |
| ExifTool | Metadata analysis |
| wget | File download |
| SQL | Database record analysis |
| ChatGPT | SQL data organization and reporting |

---

## 💡 Key Learnings

Through this practical penetration testing assessment, I gained hands-on experience in:

- Performing black-box web application penetration testing.
- Conducting reconnaissance and identifying exposed directories.
- Understanding authentication vulnerabilities.
- Identifying and demonstrating SQL injection.
- Analysing encrypted PDF documents.
- Understanding wordlist-based password recovery.
- Extracting file metadata using ExifTool.
- Identifying directory listing misconfiguration.
- Analysing exposed SQL database backups.
- Organizing sensitive database records.
- Understanding vulnerability severity and business impact.
- Preparing professional penetration testing reports.
- Recommending security remediation measures.

---

## 🏆 Final Project Outcome

Successfully completed all four milestones of the Networkwalks Mediroza General Hospital penetration testing project.

| Milestone | Achievement | Status |
|---|---|---|
| M1 – Initial Access | Patient portal access and PDF retrieval | ✅ Completed |
| M2 – PDF Encryption Analysis | Password recovery for three PDF reports | ✅ Completed |
| M3 – Deep Reconnaissance | Sensitive database information discovery | ✅ Completed |
| M4 – Penetration Testing Report | Professional report preparation | ✅ Completed |

**Final Outcome:** Identified and documented seven security vulnerabilities, demonstrating how multiple security weaknesses can be chained together to expose sensitive organizational information.

---

## ⚠️ Disclaimer

This project was performed as part of the Networkwalks cybersecurity training program in a controlled environment with authorization provided for the assessment.

This repository is intended strictly for educational and portfolio purposes.

- All testing was limited to the authorized target and agreed scope.
- No unauthorized testing is encouraged or permitted.
- Confidential patient records, passwords, employee personal information, shareholder details, and original database backups are intentionally excluded from this public repository.
- Screenshots should be reviewed and redacted before publication.

**Never perform penetration testing against any system without explicit written permission from its owner.**

---

## 👨‍💻 Author

**Shaikh Faizan Ahmad**

🎓 BSc Information Technology

🔐 Cybersecurity | VAPT | SOC Analyst

**Areas of Interest**

- Web Application Penetration Testing
- Vulnerability Assessment
- SQL Injection
- Reconnaissance
- Security Analysis
- Incident Response

---

<p align="center">
  <b>NETWORKWALKS | BATCH B082 | WEEK 04</b>
  <br/><br/>
  <b>LEARN • TEST • ANALYSE • SECURE</b>
  <br/><br/>
  <i>Hands-on Cybersecurity Learning & Practical Experience</i>
</p>
