# COMPREHENSIVE WEB APPLICATION SECURITY ASSESSMENT REPORT

**Target:** Mediroza General Hospital (Training Environment)  
**Assessment:** M1–M4 Practical Assessment  
**Programme:** Networkwalks Cybersecurity Training – Batch B084  
**Assessment Type:** Black-Box Web Application Security Assessment  
**Date:** November 2026  
**Prepared by:** Networkwalks Trainee

---

## 1. Executive Summary

This report documents the findings from the M1–M4 cybersecurity practical assessment conducted against the Mediroza General Hospital training website.

The assessment covered reconnaissance, identification of exposed entry points, analysis of authentication mechanisms, examination of user-input handling, and investigation of exposed database information.

The assessment identified several security weaknesses, including:

- Information disclosure through exposed application resources.
- An accessible directory containing a database backup.
- Exposure of fictional employee salary and shareholder records.
- SQL injection in the login mechanism, resulting in authentication bypass.
- Username enumeration through different login responses.
- Password-protected PDF reports with weak passwords that were successfully recovered during the exercise.

The assessment demonstrated how weaknesses in application configuration, authentication, input validation, and file management can expose confidential information.

**Important:** All employee, shareholder, and other database records examined during this exercise are fictional test data. They do not represent real people or verified information about an actual hospital.

## 2. Scope and Methodology

### 2.1 Scope

The assessment focused on the following application components:

- Main website and publicly accessible resources.
- Patient login functionality.
- Patient portal.
- Patient report download functionality.
- Exposed directories and backup files.
- Authentication and user-input handling.

### 2.2 Assessment Objectives

The practical assessment was divided into four stages:

| Module | Objective |
|---|---|
| M1 | Conduct reconnaissance and gather information about the target |
| M2 | Identify exposed entry points and accessible application resources |
| M3 | Investigate exposed information and database records |
| M4 | Assess authentication mechanisms and weaknesses in user-input handling |

### 2.3 Tools Used

- Kali Linux
- WHOIS
- DNS lookup utilities
- WhatWeb
- Nmap / Zenmap
- cURL
- Wafw00f
- John the Ripper
- Web browser
- Python

### 2.4 Methodology

The assessment followed a structured black-box testing approach:

1. Gather publicly available information about the target.
2. Identify accessible application endpoints.
3. Examine exposed files and directories.
4. Analyse retrieved files and metadata.
5. Test authentication responses.
6. Examine user-input handling.
7. Document findings and recommend remediation.

---

## 3. M1 – Reconnaissance

### 3.1 Objective

The objective of M1 was to gather information about the target domain, identify technologies used by the website, and understand its publicly observable infrastructure.

### 3.2 Activities Performed

The following reconnaissance activities were conducted:

- WHOIS lookup.
- DNS record enumeration.
- Web technology identification.
- HTTP response inspection.
- Web application firewall identification.

### 3.3 Findings

| Item | Observation |
|---|---|
| Domain registrar | Namecheap |
| WHOIS privacy | Enabled |
| Domain registration date | 14 August 2026 |
| IP address observed | 199.188.201.16 |
| Hosting nameservers | Namecheap-associated nameservers |
| MX records | Associated with jellyfish.systems |
| Web server identification | OpenResty 1.31.1.1 observed |
| Other server identification | LiteSpeed reported on some responses |
| PHP version | PHP 8.2.36 reported |
| CMS identification | Mediroza CMS 1.4.2 identified in PDF metadata |
| Protection identification | Wafw00f reported LiteSpeed-branded protection |

These observations were based on the responses returned by the reconnaissance tools. They should not be interpreted as a complete inventory of the target's infrastructure.

### 3.4 M1 Conclusion

The reconnaissance stage provided an initial understanding of the target's domain information, server-related technologies, and application environment.

The information gathered helped guide the subsequent identification of application entry points.

---

## 4. M2 – Identification of Exposed Entry Points

### 4.1 Objective

The objective of M2 was to identify accessible application endpoints and determine which resources could be examined during the assessment.

### 4.2 Entry Points Identified

| Endpoint | Purpose |
|---|---|
| `/patient/login.php` | Patient login functionality |
| `/patient/portal.php` | Patient portal |
| `/patient/download.php?id=1` | Report download functionality |
| `/patient/download.php?id=2` | Report download functionality |
| `/patient/download.php?id=3` | Report download functionality |
| `/old/` | Directory containing an exposed backup resource |

The `/old/` directory was discovered during the subsequent investigation of retrieved files.

### 4.3 Observations

The patient login endpoint provided an authentication entry point.

The patient portal represented a restricted application area.

The report download endpoint accepted an identifier through a URL parameter, making it relevant for further access-control testing.

The discovery of the `/old/` directory later revealed an exposed database backup.

### 4.4 M2 Conclusion

The assessment successfully identified the main application entry points and resources requiring further investigation.

These endpoints provided the basis for the authentication and input-handling tests conducted during M4.

---

## 5. M3 – Confidential Information Exposure

### 5.1 Objective

The M3 practical required an investigation of retrieved information and file properties to identify further exposure.

The specific objectives were:

1. Find the salaries of hospital employees.
2. Find the hospital's shareholder details.

### 5.2 Initial Investigation

During the earlier assessment activities, three password-protected pathology PDF reports had been retrieved.

Rather than examining only their visible contents, their metadata was also inspected.

The third PDF contained the following metadata:

| Metadata field | Value |
|---|---|
| Author | j.malik |
| Comments | DB backup moved to /old before site migration, do not delete |

This comment provided a clue pointing to a potentially exposed database backup directory.

### 5.3 Discovery of the Backup Directory

Following the metadata clue, the `/old/` directory was accessed.

A directory listing revealed a database backup file:

`mediroza_db_backup_2019.sql`

The directory listing displayed the following information:

| Property | Observed value |
|---|---|
| Filename | mediroza_db_backup_2019.sql |
| Last modified | 4 September 2026, 02:02 |
| Advertised size | 7 KB |
| File type indicated by name | SQL database backup |

The backup file was subsequently accessed through the browser, and SQL content was retrieved.

### 5.4 Backup File Analysis

The SQL content contained the following header information:

```sql
-- mediroza_db_backup_2019.sql
-- Mediroza General Hospital - internal database backup
-- Generated by Mediroza CMS 1.4.2 backup module
-- Host: localhost    Database: mediroza_hr
-- WARNING: contains confidential staff and shareholder records
-- Backup date: 2019-08-27 02:14:03
```

The database contained two relevant tables:

- `staff`
- `shareholders`

### 5.5 Staff Table Analysis

The `staff` table contained employee-related information, including:

- Staff ID
- Full name
- Job title
- Department
- Email address
- Phone number
- National identification number
- Monthly salary in ZAR
- Date joined

**Analysis summary:**

| Metric | Result |
|---|---:|
| Employee records | 30 |
| Total monthly payroll | ZAR 2,027,000 |
| Highest monthly salary | ZAR 160,000 |
| Lowest monthly salary | ZAR 19,000 |
| Average monthly salary | ZAR 67,566.67 |

The records demonstrated that the exposed database backup contained detailed employee and salary information.

### 5.6 Shareholders Table Analysis

The `shareholders` table contained:

- Shareholder ID
- Shareholder name
- Share percentage
- Shares held
- Share class

**Analysis summary:**

| Metric | Result |
|---|---:|
| Shareholder records | 10 |
| Total ownership | 100% |
| Total shares represented | 1,000,000 |
| Largest individual shareholding | 18% |

The database therefore contained information describing the fictional ownership structure of the organisation.

### 5.7 Separate cURL Retrieval Observation

A separate attempt was made to retrieve the SQL backup using cURL.

Instead of receiving the SQL content, the request returned an HTML verification page.

The downloaded file contained:

- HTML document structure.
- A page title of `One moment, please...`.
- HTTP status `200 OK`.
- Content type `text/html`.
- Server identification `openresty/1.31.1.1`.

The downloaded file was approximately 12,102 bytes.

Its SHA-256 hash was:

`6d6525dd6c7a48b380081f41c24d6c25be86fc57b5d07eb374f3b80cee8a14c4`

This hash identifies the downloaded HTML verification page, not the SQL database backup.

The browser retrieval and cURL retrieval were separate observations. The cURL response should not be mistaken for the SQL content successfully accessed through the browser.

### 5.8 M3 Conclusion

The M3 objectives were achieved.

The investigation demonstrated how metadata in an apparently unrelated document could reveal the location of an exposed database backup.

The retrieved SQL content contained 30 fictional employee records and 10 fictional shareholder records.

This demonstrated the security risks associated with publicly accessible backup files and inadequate file-access restrictions.

---

## 6. M4 – Web Application Penetration Testing

### 6.1 Objective

The M4 practical focused on examining the application's authentication mechanism and identifying weaknesses in how user input was handled.

The primary areas tested were:

1. Authentication behaviour.
2. SQL injection.
3. Username enumeration.
4. Patient report access.
5. Password-protected document security.
6. Access-control behaviour.

### 6.2 Authentication Mechanism Analysis

The patient login endpoint was examined using different username and password combinations.

The following responses were observed:

| Test condition | Application response |
|---|---|
| Non-existent username with an incorrect password | Username not found |
| Existing username with an incorrect password | Incorrect password |
| SQL injection test input | Redirected to portal.php |

The different responses demonstrated that the application disclosed information about whether a username existed.

### 6.3 SQL Injection and Authentication Bypass

SQL injection testing was performed against the login functionality.

A specially crafted username input altered the behaviour of the application's authentication query.

The application returned:

```http
HTTP/2 302 Found
Location: portal.php
```

The redirect to the patient portal was observed following the SQL injection test.

A further test using a different SQL comment-based input also produced a redirect to the portal.

Malformed SQL input reportedly produced a database-related error message containing:

`mysqli_query()`

These observations strongly indicated that user-supplied input was being incorporated into a database query without adequate protection.

**Security impact:**

- Authentication bypass.
- Potential unauthorised access to restricted application functionality.
- Exposure of database query behaviour.
- Potential further database manipulation depending on the underlying implementation.

**Recommended remediation:**

- Use parameterised queries and prepared statements.
- Avoid constructing SQL queries through direct string concatenation.
- Implement server-side input validation.
- Return generic authentication error messages.
- Disable detailed database error messages in production.
- Apply least-privilege permissions to database accounts.

### 6.4 Username Enumeration

Username enumeration was tested by comparing the application's responses to different login attempts.

The application returned different messages depending on whether the supplied username existed.

For example:

- An unknown username produced `Username not found`.
- An existing username with an incorrect password produced `Incorrect password`.

**Security impact:**

An attacker could use these differences to identify valid usernames before attempting further attacks.

**Recommended remediation:**

- Use a consistent authentication error message.
- Apply rate limiting to login attempts.
- Monitor repeated failed login attempts.
- Consider additional authentication protections where appropriate.

### 6.5 Patient Report Download Functionality

The report download endpoint accepted an identifier through the `id` parameter.

The following tests were conducted:

| Test | Observed response |
|---|---|
| `id=0` | Report not found |
| `id=4` | Report not found |

These responses showed that the tested identifiers did not correspond to available reports.

However, these tests alone were insufficient to establish whether the application was vulnerable or resistant to Insecure Direct Object Reference (IDOR).

Cross-account ownership testing was not completed.

**Assessment status:** Inconclusive.

**Recommended remediation:**

- Verify that every requested report belongs to the authenticated user.
- Enforce server-side object-level authorisation.
- Do not rely on unpredictable or sequential IDs as an access-control mechanism.
- Log and monitor unauthorised access attempts.

### 6.6 Password-Protected PDF Analysis

Three password-protected pathology PDF reports had been retrieved during the practical.

John the Ripper was used to analyse the PDF password hashes.

The exercise successfully recovered the passwords for all three test documents.

The recovered passwords demonstrated that the documents were protected using weak passwords.

During hash processing, a permission-related value was adjusted from an unsigned representation to its signed equivalent to make it compatible with the required tool format.

This was a hash-format handling adjustment and did not represent a change to the original PDF password.

**Security impact:**

Weak document passwords can allow unauthorised users who obtain protected files to access their contents.

**Recommended remediation:**

- Use strong, unique document passwords.
- Avoid predictable or commonly used passwords.
- Use appropriate encryption for sensitive documents.
- Restrict access to downloadable files.
- Avoid exposing sensitive documents through publicly accessible endpoints.

### 6.7 Session Management

Session management was considered during the assessment.

However, a conclusive before-and-after session identifier comparison was not established.

Therefore, session fixation was not confirmed as a vulnerability.

### 6.8 M4 Conclusion

The M4 practical identified weaknesses in the application's authentication and input-handling mechanisms.

The most significant observation was SQL injection resulting in authentication bypass.

Username enumeration was also demonstrated through inconsistent login responses.

The report download tests were inconclusive regarding IDOR, and session fixation was not confirmed.

---

## 7. Consolidated Findings

| ID | Finding | Severity | Status |
|---|---|---|---|
| F01 | Exposed database backup | Critical | Confirmed |
| F02 | SQL injection resulting in authentication bypass | Critical | Confirmed |
| F03 | Employee salary and shareholder information exposure | High | Confirmed |
| F04 | Username enumeration | Medium | Confirmed |
| F05 | Weak passwords protecting PDF reports | Medium | Confirmed |
| F06 | Report access-control weakness (IDOR) | Inconclusive | Further testing required |
| F07 | Session fixation | Not confirmed | Further testing required |

*Severity ratings are assessment estimates based on the observed behaviour and potential impact. They are not the result of a formal CVSS calculation.*

---

## 8. Recommendations

### 8.1 Database Backup Security

- Remove database backups from publicly accessible web directories.
- Store backups outside the web root.
- Restrict access to backup files.
- Encrypt backup files containing sensitive information.
- Establish a secure backup-retention and deletion policy.
- Regularly scan for accidentally exposed files.

### 8.2 Authentication Security

- Use prepared statements for all database queries.
- Implement secure password hashing.
- Apply login rate limiting.
- Use generic authentication error messages.
- Consider multi-factor authentication for privileged accounts.
- Review authentication logic for bypass conditions.

### 8.3 Access Control

- Implement server-side authorisation checks.
- Verify ownership before returning patient reports.
- Apply least-privilege access controls.
- Test access-control rules across different user accounts.

### 8.4 Document Security

- Use strong passwords for protected documents.
- Apply appropriate encryption.
- Restrict access to sensitive downloadable files.
- Avoid storing confidential reports in publicly accessible directories.

### 8.5 Information Disclosure

- Disable detailed database errors in production.
- Avoid exposing sensitive metadata.
- Review publicly accessible directories.
- Ensure server responses do not disclose unnecessary internal information.

### 8.6 Security Monitoring

- Monitor repeated failed login attempts.
- Log suspicious authentication activity.
- Monitor access to sensitive files.
- Perform regular vulnerability assessments.
- Keep application components and dependencies updated.

---

## 9. Conclusion

The M1–M4 practical assessment demonstrated several important web application security weaknesses.

Reconnaissance provided information about the target's publicly observable infrastructure and technologies.

Entry-point identification revealed the login, portal, and report download functionality.

The M3 investigation demonstrated how PDF metadata could reveal the location of an exposed database backup. The SQL content contained fictional employee salary records and shareholder information, satisfying the practical's stated objectives.

The M4 assessment identified SQL injection resulting in authentication bypass, username enumeration, and weak PDF document passwords.

The assessment also highlighted the importance of distinguishing confirmed vulnerabilities from areas where additional testing is required.

Overall, the exercise provided practical experience in reconnaissance, information gathering, metadata analysis, database exposure investigation, authentication testing, password security analysis, and vulnerability reporting.

---

## 10. Data Disclaimer and Assessment Limitations

### 10.1 Fictional Data Disclaimer

All employee names, salaries, shareholder names, ownership percentages, and other database records examined during this exercise are fictional test data.

They are not real people's personal information and must not be interpreted as genuine employee, patient, financial, or shareholder records belonging to an actual hospital.

The database content was used strictly for the cybersecurity training exercise.

### 10.2 Assessment Limitations

The following limitations apply:

- The reconnaissance observations represent information returned by the tools used during the assessment.
- The cURL retrieval returned an HTML verification page rather than the SQL backup.
- The browser retrieval provided the SQL content used for the M3 analysis.
- The IDOR investigation was inconclusive because cross-account ownership testing was not completed.
- Session fixation was considered but not confirmed.
- The assessment did not establish the presence or absence of every possible vulnerability.
- Findings are limited to the activities and observations documented in this report.

### 10.3 Final Statement

This report documents the findings and learning outcomes of the M1–M4 practical assessment conducted as part of the Networkwalks cybersecurity training programme.

The report is intended for educational and authorised assessment purposes.
