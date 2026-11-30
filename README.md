<div align="center">

# 🔐 MEDIROZA HOSPITAL - PENETRATION TESTING REPORT

**Real-world Penetration Testing Project**

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Skill-Cybersecurity-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Kali%20Linux-404040?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Penetration%20Testing-C00000?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Skill-Reconnaissance%20&%20Footprinting-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Skill-Scanning%20&%20Network%20Discovery-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Skill-Password%20Hacking-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Skill-Hash%20Cracking-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/HexStrike%20AI-MCP-238F89?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/John%20the%20Ripper-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/NetworkWalks-404040?style=flat-square&labelColor=C00000" />
</p>

---

## 📌 Project Overview

This project is a real-world Penetration Testing Project structured in four milestones (M1, M2, M3 and M4).

👉 **M1 - Initial Access**: Attack of the website and retrieval of 3 confidential patient PDF lab reports.

    D E L I V E R A B L E: Proof of access and the 3 retrieved PDF files.

👉 **M2 - Data Extraction**: Cracking the encryption on all 3 retrieved files.

    D E L I V E R A B L E: Recovered contents of all 3 files with proof of successful access.

👉 **M3 - Attack (cracking)**: Finding staff salaries and shareholder details of the hospital.

    D E L I V E R A B L E: Full documented evidence of the exposure and a readable summary of the confidential data uncovered.

👉 **M4 - Pentest Report**: Writing a professional penetration testing report for the client.

    D E L I V E R A B L E: A complete professional penetration testing report.

The project has a timeline of 5 days.

The client has provided written authorisation to conduct security testing on their web infrastructure.

---

## ⚖️ Liability Disclaimer

This project is conducted in a controlled environment for educational purposes only. The target has been authorised for security testing by Networkwalks. These techniques must never be applied to any system without explicit written permission from the owner.

Do not use anything from here to break the law. The instructor, the authors and Networkwalks are not responsible for what you do with this knowledge. Every action you take is your own responsibility. Misuse can lead to criminal charges, heavy fines, loss of your job and a permanent record. In most countries unauthorised access is a crime even when nothing is damaged.

All patient names and patient IDs shown in this report have been redacted from the screenshots to protect confidentiality.

---

# 📘 Penetration Testing Report

---

# 1. 🎯 Executive Summary

In the context of the Mediroza Hospital's website `https://medirozahospital.com` security audit, a security assessment was conducted to evaluate its security posture on November 28th, 2026. The vulnerabilities assessment revealed security flaws that could expose sensitive information to unauthorized persons. Several significant weaknesses were identified affecting the protection of sensitive business and patient information.

The assessment demonstrated that confidential organizational data and protected patient health records are currently exposed. Multiple weaknesses across authentication controls and document protection mechanisms collectively increase the likelihood of unauthorized disclosure of sensitive information. The web platform's security posture is critically weak: independent vulnerabilities were each exploited in practice, and together they give full access to sensitive personal, medical and financial data. This puts the company's business at risk, as well as its compliance with standards and regulations regarding personal and health data.

We recommend the immediate implementation of the following measures:

**Priority 1:** Urgently (in 0–48 hours) ask the developers team to fix and enhance authentication mechanisms, remove public access to the database backup and treat all credentials in the backup as compromised. Rotate database, application, API and admin passwords and keys.

**Priority 2:** In the short term (1-2 weeks), strengthen the encryption of patient reports, delete the backup from the web root and store it in encrypted storage with restricted access or even offline, block the path at the web server level, review access logs for the backup, login endpoints and any anomalous queries to determine whether data was accessed by anyone other than authorized persons and audit team, activate the incident response and legal process, assess breach notification obligations to the data protection authority and affected individuals.

**Priority 3:** In the medium term (3-5 weeks), ensure authentication is hardened with CAPTCHA, multi-factor authentication, log and alert on repeated failures, implement system and data monitoring.

**Priority 4:** Ongoing — schedule a full penetration test and re-test after remediation to validate fixes, run periodic vulnerability scans and annual security audits, maintain an incident response plan and conduct awareness training for staff.

Ultimately, the current website security does not meet the standards expected within an Information Security Management System (ISMS), especially in the health industry. Urgent corrective actions are essential to protect the company's assets and significantly reduce data breach risks, in accordance with ISO 27001 regulatory standards.

---

# 2. 💎 Scope and Methodology

## 2.1 Project details

| Field | Detail |
|---|---|
|**Project Type** | Penetration Testing & Vulnerability Assessment|
|**Client Name**| Mediroza General Hospital|
|**Target**| `https://medirozahospital.com`|
|**Scope** |Full black-box penetration test. Identify vulnerabilities, exploit them to demonstrate real impact, and document all findings in a professional report.|
|**Rules**| Testing limited to the target domain only. No social engineering. No denial of service. No testing outside agreed scope.|
|**Authorization**| The client has provided written authorisation to conduct security testing on their web infrastructure.|
|**Timeline**| 5 days. Work independently.|

---

## 2.2 Report details

| Field | Detail |
|---|---|
| **Date** | 28 November 2026 |
| **Version** | 1.0.0 |
| **Classification** | CONFIDENTIAL|
| **Reference standards** | Compliant with ISO 27001:2022 and PASSI reference standard (ANSSI)|
| **Client company** |Mediroza General Hospital|

---

## 2.3 Methodology

The impact of vulnerabilities was demonstrated in a concrete way, using a structured penetration testing methodology ([**PTES – Penetration Testing Execution Standard**](#-tools--resources)).

```text
Reconnaissance
      ↓
Enumeration
      ↓
Vulnerability Identification
      ↓
Manual Validation
      ↓
Controlled Exploitation
      ↓
Impact Assessment
      ↓
Evidence Collection
      ↓
Risk Rating
      ↓
Remediation
```

---

## 2.4 Tools Used

The table below lists each tool used in this report and its purpose.

| Tool | Purpose |
|---|---|
| Kali Linux | Operating system used to perform the penetration testing activities|
| whois | Find domain registration details (owner, dates, name servers). |
| whatweb | Fingerprint web technologies (server, CMS, plugins, IP). |
| nslookup | Resolve the domain name to its IP address using DNS. |
| curl | Read the HTTP response headers of the website, robots.txt and sitemap.xml. |
| wafw00f | Detect whether a Web Application Firewall protects the site. |
| dnsrecon | Enumerate all DNS records (NS, MX, TXT, SRV). |
| nmap | Scan the target to find open ports, services and versions. |
| HexStrike AI (MCP server) + Claude Desktop | Orchestrate `pdf2john` hash extraction and John the Ripper password cracking against the retrieved PDF files. |
| John the Ripper | Crack the PDF owner/user password hashes. |

---

# 3. 💎 Findings and Proof of Exploitation

---

## 3.1 Milestone 1 - Attack and patient reports retrieval

---

### 🫆 Footprinting & Reconnaissance

Reconnaissance was performed against the `https://medirozahospital.com` website using Kali Linux tools: **Whois, Nslookup, Curl, WhatWeb, Wafw00f and DNSRecon**. The target was first assigned to a shell variable (`TARGET`) to avoid typing mistakes across commands.

![Target homepage](screenshots/01-recon-target-homepage.png)
![TARGET variable set](screenshots/02-recon-target-variable-set.png)

**WHOIS** was used to obtain publicly available registration information: registrar **NameCheap**, DNSSEC **unsigned**, and no further sensitive information exposed.

![Whois output](screenshots/03-recon-whois-output.png)
![Whois tech contact and nslookup](screenshots/04-recon-whois-tech-contact-nslookup.png)

**Nslookup** resolved the website to its IP address, **`199.188.201.16`**, and the result was saved to a text file.

![Nslookup saved output](screenshots/05-recon-nslookup-saved-output.png)

**Curl** was used to inspect the HTTP response headers. A first attempt mistakenly used `http://` instead of `https://`, returning a `301 Moved Permanently` redirect — a useful reminder that the site enforces HTTPS.

![Curl http redirect mistake](screenshots/06-recon-curl-http-redirect-mistake.png)

The corrected command (`curl -i https://$TARGET`) returned `HTTP/2 200`, identifying the **LiteSpeed** web server and the **Mediroza CMS 1.4.2** generator tag in the page source. A further pass with `curl -I` was run to isolate just the response headers.

![Curl -i https 200](screenshots/07-recon-curl-i-https-200.png)
![Curl -I headers only](screenshots/08-recon-curl-I-headers-only.png)

**WhatWeb** fingerprinted the technologies in use: **HTML5**, **LiteSpeed**, IP **199.188.201.16**, and returned an **HTTP 403** on direct fingerprinting — no software versions exposed.

![WhatWeb output](screenshots/09-recon-whatweb-output.png)

**Wafw00f** identified that the site sits behind **LiteSpeed (LiteSpeed Technologies)** WAF.

![Wafw00f output](screenshots/10-recon-wafw00f-output.png)

**DNSRecon** enumerated DNS records, including nameservers, MX records, SPF/DMARC TXT records and SRV records.

![DNSRecon output](screenshots/11-recon-dnsrecon-output.png)

---

### 🔍 Ports Scanning with Nmap

A quick service/version scan was run first:

```bash
nmap -sV -sC 199.188.201.16
```

This identified several open ports, including FTP, SMTP, DNS, an HTTP proxy (403 Forbidden) and mail-related services (POP3/IMAP).

![Nmap quick scan start](screenshots/12-nmap-quick-scan-start.png)
![Nmap quick scan ports](screenshots/13-nmap-quick-scan-ports.png)
![Nmap quick scan complete](screenshots/14-nmap-quick-scan-complete.png)

A full scan was then run across all ports:

```bash
nmap -A -p- -T4 199.188.201.16 -oN scan_full.txt
```

The full scan confirmed the earlier findings, added OS/service guesses (virtualized/NAT environment) and a traceroute to the host.

![Nmap full scan start](screenshots/15-nmap-full-scan-start.png)
![Nmap full scan ports](screenshots/16-nmap-full-scan-ports.png)
![Nmap full scan complete](screenshots/17-nmap-full-scan-complete.png)

The outputs of all scans were saved to text files in `/output_files/`.

---

### Enumeration

`curl` was used to enumerate the site further:

```bash
curl -s https://medirozahospital.com | grep -Eo 'href="[^"]+"' | sort -u
curl https://medirozahospital.com/sitemap.xml
curl https://medirozahospital.com/robots.txt
```

![Curl enumeration, sitemap and robots.txt](screenshots/18-enum-curl-links-sitemap-robots.png)

Information disclosure was found via **`robots.txt`**: paths not visible through normal navigation were disclosed.

They were 3 key paths:

```text
https://medirozahospital.com/patient/
https://medirozahospital.com/staff/
https://medirozahospital.com/old/
```

Those are exposed entry points. Each was opened in the browser.

#### /patient/

![Index of patient](screenshots/19-enum-index-of-patient.png)

#### /staff/

![Index of staff](screenshots/20-enum-index-of-staff.png)

#### /old/

![Index of old](screenshots/21-enum-index-of-old.png)

The presence of a `/patient/reports/` folder indicated patient report files existed behind the **Patient Portal**. Attempting to browse it directly returned a **403 Forbidden** — privileged access through the portal was required.

![Patient reports folder forbidden](screenshots/22-patient-reports-folder-403-forbidden.png)

Common usernames and passwords were trialed against the portal, and the authentication mechanism's behaviour was analyzed. A trial with the default username `admin` returned **"Incorrect password"** rather than an invalid-username message — this behaviour confirms which part of the credential pair is wrong, and effectively validates usernames even when the password is incorrect.

![Patient portal login incorrect password](screenshots/23-patient-portal-login-incorrect-password.png)

As common passwords failed, SQL injection was attempted instead. Access was gained by commenting out the password check with the payload `admin'--` in the username field.

![Patient portal SQL injection bypass](screenshots/24-patient-portal-sql-injection-bypass.png)

The bypass granted access to the "My lab reports" page, listing all 3 confidential pathology reports.

![Patient portal reports list access granted](screenshots/25-patient-portal-reports-list-access-granted.png)

All 3 reports were downloaded using the `download` buttons.

![Downloaded encrypted PDF reports](screenshots/26-downloaded-encrypted-pdf-reports.png)

The downloaded encrypted reports are: **`patient_report_1.pdf`**, **`patient_report_2.pdf`** and **`patient_report_3.pdf`**.

---

## 3.2 Milestone 2 - Cracking the encrypted files

---

### Calculating hash values

**HexStrike AI**, an MCP server exposing offensive-security tooling, was connected to **Claude Desktop** and used to drive the cracking workflow. The server was started locally and `John the Ripper` was confirmed as available (`John the Ripper 1.9.0-jumbo-1`, Kali packaging), alongside the `rockyou.txt` wordlist.

![HexStrike AI MCP server start](screenshots/27-hexstrike-ai-mcp-server-start.png)
![HexStrike John the Ripper check](screenshots/28-hexstrike-john-the-ripper-check.png)

MD5, SHA‑1 and SHA‑256 hashes of the 3 downloaded PDFs were calculated through the agent and saved to text files in the format `patient_report_X.hash.txt`.

![Hash calculation request](screenshots/29-hash-calculation-request.png)
![Hash calculation results](screenshots/30-hash-calculation-results.png)
![Hash values saved to files](screenshots/31-hash-values-saved-to-files.png)

---

### Cracking the passwords

The crackable PDF hash (owner/user password hash, not the file checksum) was then extracted with `pdf2john` and fed to **John the Ripper**. A PDF permission-flags quirk required the permission value to be represented as a signed 32‑bit integer (`-4` instead of `4294967292`) before John would load the hash correctly.

![John the Ripper crack setup](screenshots/32-john-the-ripper-crack-setup.png)

All three passwords cracked almost instantly using John's default `password.lst` wordlist in "single crack" mode — the `rockyou.txt` wordlist was not even needed, as these were weak/common test passwords:

| File | Password |
|---|---|
| `patient_report_1.pdf` | `123456` |
| `patient_report_2.pdf` | `password` |
| `patient_report_3.pdf` | `!@#$%^&` |

![Patient report 1 password cracked](screenshots/33-patient-report-1-password-cracked.png)
![Patient report 2 password cracked](screenshots/34-patient-report-2-password-cracked.png)
![Patient report 3 password cracked](screenshots/35-patient-report-3-password-cracked.png)

---

### Contents recovering

Each encrypted PDF was opened with its cracked password, and all three files' contents were recovered successfully. Patient name and patient ID have been redacted in the screenshots below to protect confidentiality.

![Patient report 1 opened, redacted](screenshots/36-patient-report-1-opened-redacted.png)
![Patient report 2 opened, redacted](screenshots/37-patient-report-2-opened-redacted.png)
![Patient report 3 opened, redacted](screenshots/38-patient-report-3-opened-redacted.png)

---

## 3.3 Milestone 3 - Critical data exposure on the client server

---

A thorough analysis was conducted of everything retrieved so far, and the `/staff/` and `/old/` paths found during enumeration were targeted next.

### Exploiting /staff/ enumerated path

Common credentials and SQL injection payloads were entered into `/staff/login.php`. Unlike the patient portal, the staff login consistently returned a generic **"Invalid username or password"** message regardless of the input, giving no username-enumeration signal. No valuable result was obtained via this path.

![Staff index revisited](screenshots/39-staff-index-revisited.png)
![Staff login invalid credentials](screenshots/40-staff-login-invalid-credentials.png)
![Staff login SQL injection attempt failed](screenshots/41-staff-login-sqli-attempt-failed.png)

### Exploiting /old/ enumerated path

The file **`mediroza_db_backup_2019.sql`** was opened directly from the exposed `/old/` directory listing.

![Old index revisited](screenshots/42-old-index-revisited.png)

The opened file revealed the company's internal database backup.

![Database backup opened, staff table](screenshots/43-db-backup-opened-staff-table.png)
![Database backup staff data continued](screenshots/44-db-backup-staff-data-continued.png)
![Database backup shareholders table](screenshots/45-db-backup-shareholders-table.png)

The exposed details were critical and sensitive: business financial data and staff personal data. Specifically, the database (name: **`mediroza_hr`**), confidential staff and shareholder records were clearly exposed. The salaries of all hospital employees and the hospital's shareholder details were extracted, and a readable summary of the confidential data uncovered was produced below.

---

### Database and technical details

|Element|Details|
|----|----|
|Backup date: |2019-08-27 02:14:03|
|Backup name:|mediroza_db_backup_2019.sql|
|Backup type:|internal database backup|
|Contents:| confidential staff and shareholder records |
|Host: | localhost |
|Database name: | mediroza_hr|
|Company:| Mediroza General Hospital |
|Generated by: | Mediroza CMS 1.4.2 backup module|

---

### Salaries

ID (`id`)|Full Name (`full_name`)|Job Title (`job_title`)|Department (`department`)|Salary in ZAR (`monthly_salary_zar`)|Date Joined (`date_joined`)|
----|-------|-----------|--------|-----------|------------|
1|Dr. Rajesh Naidoo|Chief Pathologist|Diagnostics Lab|138000|2009-03-16|
2|Sarah Botha|Chief Financial Officer|Finance|152000|2011-07-01|
3|Dr. Johan van der Merwe|Medical Director|Management|160000|2007-01-22|
4|Dr. Anita Naicker|Consultant Cardiologist|Cardiology|132000|2012-09-10|
5|Dr. Ahmed Kara|Consultant Physician|Internal Medicine|128000|2013-02-18|
6|Dr. Yusuf Cassim|Senior Registrar|Emergency & Trauma|74000|2018-05-04|
7|Michael Roberts|HR Director|Human Resources|96000|2010-11-15|
8|Susan Pretorius|HR Officer|Human Resources|32000|2016-08-23|
9|Jameel Malik|IT Systems Administrator|IT|58000|2015-04-12|
10|Thabo Molefe|Network Engineer|IT|46000|2017-10-02|
11|Nomvula Khumalo|Registered Nurse|Emergency & Trauma|34000|2016-01-19|
12|Lerato Mokoena|Registered Nurse|Pediatrics|33000|2017-06-07|
13|Bongani Ndlovu|Registered Nurse|Cardiology|35000|2015-12-01|
14|Zanele Mahlangu|Nursing Sister|Theatre|42000|2013-03-25|
15|Kagiso Sithole|Pharmacist|Pharmacy|61000|2014-09-08|
16|Naledi Zulu|Pharmacy Assistant|Pharmacy|26000|2019-02-14|
17|Themba Nkosi|Radiographer|Radiology|44000|2016-07-30|
18|Palesa Radebe|Radiographer|Radiology|43000|2017-04-11|
19|Deepak Pillay|Lab Technologist|Diagnostics Lab|41000|2015-05-20|
20|Kavitha Govender|Lab Technician|Diagnostics Lab|35000|2018-08-06|
21|Dr. Suresh Moodley|Consultant Radiologist|Radiology|130000|2012-02-28|
22|Dr. Fatima Patel|Pediatrician|Pediatrics|118000|2013-10-17|
23|Nisha Singh|Physiotherapist|Rehabilitation|48000|2016-11-09|
24|Dr. Vikram Chetty|Anaesthetist|Theatre|135000|2011-06-13|
25|David Smith|Facilities Manager|Operations|52000|2014-01-27|
26|Karen O'Connor|Billing Administrator|Finance|29000|2018-03-19|
27|James Wilson|Security Supervisor|Operations|27000|2019-09-02|
28|Linda Fourie|Receptionist|Front Office|19000|2020-02-10|
29|Peter van Wyk|Procurement Officer|Supply Chain|38000|2015-08-24|
30|Andile Mbeki|Ward Clerk|Administration|21000|2019-11-05|

---

### Shareholders

|ID (`id`)|Shareholder Name (`shareholder_name`)|Share Percent (`share_percent`)|Shares Held (`shares_held`)|Share Class (`share_class`)|
-----|-------------------|------------------|---------|---------|
1|Dr. Rajesh Naidoo|18.0|180000|Ordinary|
2|Cedar Health Holdings (Pty) Ltd|15.0|150000|Ordinary|
3|Dr. Johan van der Merwe|12.0|120000|Ordinary|
4|Reddy Family Trust|11.0|110000|Ordinary|
5|Thabo Molefe|10.0|100000|Ordinary|
6|Sarah Botha|9.0|90000|Ordinary|
7|Dr. Ahmed Kara|8.0|80000|Preferential|
8|Naledi Zulu|7.0|70000|Ordinary|
9|Michael Roberts|6.0|60000|Ordinary|
10|Dr. Vikram Chetty|4.0|40000|Preferential|

---

# 4. 💎 Risk Rating

Based on the information collected during the penetration testing activities, the following potential risks were identified.

[**OWASP resources**](#-tools--resources) were used for risk classification and rating.

---

## Risk evaluation criteria

**Likelihood and Impact Levels:** 🟢 Low 🟡 Medium 🟠 High

**Risk severity levels:** 🔵 Note 🟢 Low 🟡 Medium 🟠 High 🔴 Critical

<table cellspacing="0" cellpadding="5" border="1" align="center">
<tr>
<th colspan="5" align="center">Overall Risk Severity</th>
</tr>
<tr>
<th rowspan="4" width="15%" align="center">Impact</th>
<td width="15%" align="center">HIGH</td>
<td width="15%" bgcolor="orange" align="center">Medium</td>
<td width="15%" bgcolor="red" align="center">High</td>
<td width="15%" bgcolor="pink" align="center">Critical</td>
</tr>
<tr>
<td align="center">MEDIUM</td>
<td bgcolor="yellow" align="center">Low</td>
<td bgcolor="orange" align="center">Medium</td>
<td bgcolor="red" align="center">High</td>
</tr>
<tr>
<td align="center">LOW</td>
<td bgcolor="lightgreen" align="center">Note</td>
<td bgcolor="yellow" align="center">Low</td>
<td bgcolor="orange" align="center">Medium</td>
</tr>
<tr>
<td align="center">&nbsp;</td>
<td align="center">LOW</td>
<td align="center">MEDIUM</td>
<td align="center">HIGH</td>
</tr>
<tr>
<td align="center">&nbsp;</td>
<th colspan="4" align="center">Likelihood</th>
</tr>
</table>
<br/>

---

## Risk Severity Classification

|Rating|Description|Management Attention|
|------------|----|-----|
|🔴 Critical|Immediate risk of unauthorized access, large-scale data exposure, or significant business impact.|Immediate remediation required (0-48 Hours)|
|🟠 High|Serious weakness that could lead to compromise of sensitive assets.|Remediate as a priority (1-2 Weeks)|
|🟡 Medium|Exploitable weakness with limited scope or requiring additional conditions.|Planned remediation (3-5 Weeks)|
|🟢 Low|Security weakness with limited impact or exploitability.|Monitor and address during normal maintenance (Ongoing)|
|🔵 Note|Very low impact security notification|Document and monitor|

---

## Risk rating

|ID|Finding|OWASP Category|Likelihood|Impact|Risk Rating|
|---|---|----------|-----------|------|-------|
|1|Weak Passwords Protecting Encrypted Reports|A07 Identification and Authentication Failures|🟠 High|🟠 High|🔴 Critical|
|2|Publicly Accessible Legacy Database Backup|A01 Broken Access Control / A02 Security Misconfiguration|🟠 High|🟠 High|🔴 Critical|
|3|SQL Injection in Patient Portal Authentication|A05 Injection|🟠 High|🟠 High|🔴 Critical|
|4|Unauthorized Access to Confidential Patient Reports|A01 Broken Access Control|🟠 High|🟠 High|🔴 Critical|
|5|No Account Lockout or Rate Limiting|A07 Identification and Authentication Failures|🟠 High|🟠 High|🟠 High|
|6|Username Enumeration Through Authentication Messages|A07 Identification and Authentication Failures|🟠 High|🟡 Medium|🟠 High|
|7|Directory Listing Enabled on Patient Portal|A02 Security Misconfiguration|🟠 High|🟡 Medium|🟠 High|
|8|Sensitive Directory Disclosure via robots.txt|A02 Security Misconfiguration|🟡 Medium|🟡 Medium|🟡 Medium|

---

# 5. 💎 Recommendations and Remediation

Based on the observations from these activities, the following security corrections and improvements are recommended.

---

## 5.1. Prioritized recommendations and remediations

The following recommendations are prioritized according to the assessed risk level and aligned with OWASP Top 10 (2025) principles. Critical findings should be addressed immediately, followed by High and Medium risk findings.

|ID|Finding|Risk|Recommendations|Remediation|Actions|
|-----|------|-------|----------|---------|------|
|1|Weak Passwords Protecting Encrypted Reports|🔴 Critical|Strengthen protection of sensitive documents and stored records.|Enforce strong password requirements. Block passwords found in known breach datasets and common password dictionaries. Add multi-factor authentication for the patient portal and administrative access. Consider centralized document access controls rather than separate document passwords. Require minimum length and complexity standards. Assess breach notification obligations to the data protection authority and affected individuals.|0-48 Hours|
|2|Publicly Accessible Legacy Database Backup|🔴 Critical|Eliminate public exposure of sensitive business and personal data.|Immediately remove backup files from web-accessible locations. Store backups outside the web root. Restrict access using file system permissions. Review exposure logs and assess potential data compromise. Implement backup management and retention policies.|0-48 Hours|
|3|SQL Injection in Patient Portal Authentication|🔴 Critical|Eliminate injection vulnerabilities from all application components.|Replace dynamic SQL statements with parameterized queries and prepared statements. Validate and sanitize user input server-side. Perform secure code review and vulnerability testing across all database interactions.|0-48 Hours|
|4|Unauthorized Access to Confidential Patient Reports|🔴 Critical|Ensure sensitive medical information is accessible only to authorized users.|Review and redesign authorization controls. Enforce server-side access validation for every request. Implement role-based access control (RBAC) and verify authorization before granting access to reports.|0-48 Hours|
|5|No Account Lockout or Rate Limiting|🟠 High|Reduce the effectiveness of credential guessing and password attacks.|Implement rate limiting, account lockout policies, progressive delays, and monitoring for repeated authentication failures. Consider CAPTCHA protection after multiple failed attempts.|1-2 Weeks|
|6|Username Enumeration Through Authentication Messages|🟠 High|Prevent attackers from identifying valid accounts.|Replace detailed authentication errors with generic responses such as "Invalid username or password." Ensure identical responses are returned regardless of whether a username exists.|1-2 Weeks|
|7|Directory Listing Enabled on Patient Portal|🟠 High|Prevent disclosure of application structure and internal resources.|Disable directory indexing on the web server. Configure Apache/Nginx/IIS to deny directory browsing. Implement least-privilege access controls on application directories.|1-2 Weeks|
|8|Sensitive Directory Disclosure via robots.txt|🟡 Medium|Minimize information disclosure through publicly accessible configuration files.|Remove references to sensitive, legacy, administrative, or restricted directories from robots.txt. Ensure sensitive resources are protected through access controls rather than obscurity. Review all publicly exposed metadata files.|3-5 Weeks|

---

## 5.2. Other recommendations

1. **Review publicly exposed technology information** — Organizations should regularly review what information about their web technologies is exposed.
2. **Keep software updated** — CMS platforms, plugins and other web technologies should be regularly updated and reviewed against current security advisories.
3. **Review HTTP headers** — HTTP response headers should be reviewed regularly to determine whether unnecessary technical information is being exposed.
4. **Review DNS records regularly** — DNS records should be checked periodically to ensure that only required information and services are publicly exposed.
5. **Properly configure and monitor the WAF** — Keep the WAF (LiteSpeed) enabled and tuned.
6. **Perform regular internal network discovery** — Organizations should periodically scan their own networks to identify active devices.
7. **Investigate unknown devices** — Any unexpected device discovered during network scanning should be investigated and verified.
8. **Maintain network documentation** — Network topology and device information should be documented and updated regularly.
9. **Perform security testing with authorization** — Reconnaissance and scanning should only be performed against systems and networks where appropriate authorization has been provided.
10. **Align the hospital ISM with international standards and regulations** — ISO/IEC 27001 and applicable healthcare and privacy regulations.

---

# 6. Conclusion

The security assessment of the Mediroza Hospital web platform identified a combination of weaknesses that collectively resulted in unauthorized access to sensitive organizational and patient information. The assessment revealed deficiencies in security configuration, access control, authentication mechanisms, input validation, and document protection controls. Most notably, critical weaknesses allowed unauthorized access to confidential patient reports and exposed sensitive business information, creating substantial risks to data confidentiality, regulatory compliance, and organizational reputation.

The findings indicate that security controls currently in place are insufficient for an environment processing sensitive healthcare and corporate information. Several vulnerabilities could be exploited by an attacker with moderate technical skills and publicly available tools, demonstrating that the application's security posture does not adequately reflect the sensitivity of the assets being protected.

Remediation efforts should prioritize the elimination of critical vulnerabilities, particularly those affecting access control, authentication, and sensitive data exposure. High-risk findings should be addressed immediately thereafter to reduce the likelihood of future compromise and strengthen the organization's overall resilience against cyber threats.

Definitively, the overall security posture of the assessed website is **Critical** due to the presence of multiple high-impact vulnerabilities that can be chained together to achieve unauthorized access to sensitive information. Prompt remediation, strengthened security governance, and the adoption of secure development and operational practices are strongly recommended to reduce organizational risk and improve long-term security maturity.

---

## 🏹 For more

This penetration testing project was limited to the steps mentioned above. However, a full audit would include an analysis of the remaining open ports and their potential exploitation, and an evaluation of running services. Furthermore, various cybersecurity tools — such as OpenVAS or ZAP — could be employed to conduct a more in-depth analysis of the web platform. In this context, more listed vulnerabilities (CVE) and their CVSS scores would be detected.

---

-End-

---

# 🔗 Tools & Resources

- **HexStrike AI:** [https://github.com/0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)
- **John the Ripper:** [https://www.openwall.com/john/](https://www.openwall.com/john/)
- **PTES (Penetration Testing Execution Standard):** [http://www.pentest-standard.org/](http://www.pentest-standard.org/) ([technical guidelines mirror](https://pentest-standard.readthedocs.io/en/latest/))
- **OWASP Risk Rating Methodology:** [https://owasp.org/www-community/OWASP_Risk_Rating_Methodology](https://owasp.org/www-community/OWASP_Risk_Rating_Methodology)
- **OWASP Top 10:** [https://owasp.org/www-project-top-ten/](https://owasp.org/www-project-top-ten/)

---

## 📌 Project Information

**Program Name:** Cybersecurity at Networkwalks | **Week:** 04 | **Project:** Real-world Penetration Testing - Mediroza Hospital | **Repository:** GitHub
