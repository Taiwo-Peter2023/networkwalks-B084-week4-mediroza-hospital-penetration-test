# NetworkWalks B084 – Week 4

## Mediroza Hospital Penetration Testing Assessment

**Project:** NetworkWalks Week 4 – Final Project\
**Assessment Type:** Authorised Black-Box Penetration Testing\
**Target:** `https://medirozahospital.com`\
**Environment:** Kali Linux on VirtualBox\
**Authorisation:** Written permission granted\
**Project Status:** M1, M2, M3 and M4completed

---

## 1. Project Overview

This repository documents my practical penetration-testing assessment for the NetworkWalks Week 4 training programme.

The exercise focused on assessing the security of the designated Mediroza Hospital training website, investigating the authorised patient portal, retrieving three designated PDF laboratory reports, recovering their passwords, and analysing the associated file metadata and database extracts.

The assessment was completed across three major milestones:

- **M1 – Initial Access:** Website reconnaissance, investigation of the patient portal and retrieval of the three assigned PDF reports.
- **M2 – Data Extraction:** Inspection of PDF encryption and recovery of passwords to unlock all three retrieved reports.
- **M3 – File and Data Analysis:** Examination of PDF metadata and database extracts to identify employee salary information and shareholder details.
- **M4 – Reporting:** Documentation of findings, risk ratings, supporting evidence and remediation recommendations.

The objective was to understand how information disclosure, weak access controls and insecure file handling can expose sensitive organisational information.

## 2. Scope and Authorisation

| Item                | Details                                                            |
| ------------------- | ------------------------------------------------------------------ |
| Target domain       | `medirozahospital.com`                                             |
| Target URL          | `https://medirozahospital.com`                                     |
| Resolved IP address | `199.188.201.16`                                                   |
| Assessment type     | Black-box penetration testing                                      |
| Operating system    | Kali Linux                                                         |
| Virtualisation      | Oracle VirtualBox                                                  |
| Authorisation       | Written permission granted                                         |
| Assessment scope    | The designated training website and approved assessment activities |

All testing was conducted within the authorised NetworkWalks training scope.

**Disclaimer:** Never conduct penetration testing against systems without explicit written permission. If real patient or personal information is encountered, stop accessing it and notify the instructor or system owner through the approved process.

## 3. Tools and Technologies Used

| Tool                       | Purpose                                                 |
| -------------------------- | ------------------------------------------------------- |
| Kali Linux                 | Penetration-testing environment                         |
| `dig`                      | DNS reconnaissance                                      |
| `nslookup`                 | Domain name resolution                                  |
| `whois`                    | Domain registration investigation                       |
| WhatWeb                    | Website technology fingerprinting                       |
| `curl`                     | HTTP/HTTPS request and response analysis                |
| ExifTool                   | PDF metadata inspection                                 |
| qpdf                       | PDF encryption inspection and decryption workflow       |
| Password-recovery utility  | Authorised password recovery for the assigned PDF files |
| Python and Linux utilities | Evidence organisation and data review                   |

The supplied evidence records ExifTool version 13.55 and qpdf version 12.4.2.

## 4. Project Methodology – Step-by-Step Execution

### Step 1: Environment Preparation

Kali Linux was configured and used as the primary testing environment inside VirtualBox.

A dedicated project workspace was created to organise reconnaissance output, scans, evidence, documents and reports.

```
mkdir -p ~/networkwalks-week4/{recon,scans,evidence,documents,reports}

cd ~/networkwalks-week4
```

Project directory structure:

```
networkwalks-week4/
├── recon/
├── scans/
├── evidence/
├── documents/
└── reports/
```

### Step 2: DNS Reconnaissance

DNS enumeration was performed to identify the target's IP address, name servers and mail exchange records.

Commands used:

```
dig medirozahospital.com A

dig medirozahospital.com NS

dig medirozahospital.com MX

nslookup medirozahospital.com
```

**Observed results:**

- Target IP address: `199.188.201.16`
- Primary DNS information identified Namecheap-hosted name servers.
- MX records were retrieved and documented.
- The `nslookup` output returned the target IP but also displayed intermittent DNS timeout messages.

The DNS information was saved as supporting reconnaissance evidence.

### Step 3: WHOIS Enumeration

WHOIS was used to gather publicly available domain registration information.

```
whois medirozahospital.com
```

The captured output identified:

- Registrar: NameCheap, Inc.
- Domain creation date: 14 August 2026.
- Domain expiry date: 14 August 2027.
- Name servers: `dns1.namecheaphosting.com` and `dns2.namecheaphosting.com`.
- DNSSEC status: unsigned.

Registrant information was privacy-redacted in the returned WHOIS record.

### Step 4: Website Fingerprinting

WhatWeb was used to identify the target's web technologies and server information.

```
whatweb medirozahospital.com
```

The captured output identified:

- Web server: LiteSpeed.
- Target IP: `199.188.201.16`.
- HTTP-to-HTTPS redirection.
- HTTP 403 responses during the captured HTTPS fingerprinting requests.

These results were recorded as reconnaissance observations. A 403 response alone does not establish a vulnerability.

### Step 5: Application Path Investigation

Selected application paths were reviewed within the approved assessment scope.

Paths investigated included:

```
/patient/
/staff/
/old/
```

Earlier assessment checks recorded HTTP 200 responses for these paths. The patient portal was subsequently investigated as part of the initial-access milestone.

The assessment focused on understanding the accessible application areas and identifying potential information-disclosure issues.

### Step 6: M1 – Initial Access and PDF Retrieval

The designated patient portal was investigated as part of the authorised assessment.

The tester successfully accessed the portal and retrieved the three assigned PDF laboratory reports.

The recovered files were:

```
report1.pdf
report2.pdf
report_3.pdf
```

These documents were retained as assessment evidence for the next milestone.

**M1 Result: COMPLETED**

Three designated PDF reports were retrieved from the patient portal.

### Step 7: M2 – PDF Encryption Analysis and Password Recovery

After retrieving the three PDF reports, the next stage involved examining their encryption and password protection.

qpdf and the password-recovery utility shown in the supplied evidence were used during the authorised recovery process.

The evidence archive contains:

- qpdf terminal output.
- Password-recovery interface screenshots.
- The three retrieved PDF documents.

The tester successfully recovered access to and unlocked all three PDF files.

**M2 Result: COMPLETED**

All three assigned PDF reports were unlocked.

Recovered passwords are intentionally excluded from this public documentation.

### Step 8: M3 – PDF Metadata Investigation

ExifTool was used to inspect the properties and metadata embedded in the recovered PDF files.

Commands used:

```
exiftool report1.pdf

exiftool report2.pdf

exiftool report_3.pdf
```

The metadata investigation examined document properties such as:

- Author
- Creator
- Producer
- Subject
- Title
- Comments
- PDF version
- File properties

The metadata output for the third report revealed internal application information, including:

- Author: `j.malik`
- Creator: `Mediroza CMS 1.4.2`
- Producer: `Mediroza Lab Reporting Module`
- A comment referring to a database backup moved to `/old`.

This information provided an additional lead during the investigation.

The exercise demonstrated how document metadata can unintentionally disclose internal usernames, software information and infrastructure details.

### Step 9: M3 – Staff Database Analysis

The supplied staff database extract was examined to identify employee information required by the assignment.

The staff table contained 30 records, including fields relating to:

- Employee names
- Job titles
- Departments
- Monthly salaries

The salary information was reviewed and documented in the final penetration-testing report.

Other sensitive fields present in the extract were excluded from this public repository documentation.

### Step 10: M3 – Shareholder Database Analysis

The shareholders database extract was also reviewed.

The table contained 10 shareholder records with the following fields:

- Shareholder names
- Shareholding percentages
- Number of shares held
- Share classes

The ownership information was analysed and documented in the final assessment report.

The ownership percentages in the supplied extract total 100%.

Individual shareholder records are not reproduced in this public README.

### Step 11: Evidence Collection and Documentation

Screenshots, terminal outputs, metadata results and recovered assessment artefacts were organised into the evidence archive.

The evidence was used to support the findings and milestone completion claims in the final report.

The final report followed the instructor's required structure:

1. Executive Summary
2. Scope and Methodology
3. Findings and Proof of Exploitation
4. Risk Rating
5. Recommendations and Remediation

## 5. Key Findings Summary

The following table summarises the major assessment findings.

| ID   | Finding                                          | Risk Rating         |
| ---- | ------------------------------------------------ | ------------------- |
| F-01 | Sensitive report and backup information exposure | Critical            |
| F-02 | PDF password protection was recoverable          | High                |
| F-03 | PDF metadata information disclosure              | Medium              |
| F-04 | DNS and hosting information disclosure           | Low / Informational |

The precise server-side mechanism responsible for the sensitive-file exposure should be confirmed using direct request/response evidence before attributing it to a specific web-server misconfiguration.

## 6. Recommendations and Remediation

Based on the assessment observations, the following security improvements are recommended:

1. **Secure sensitive files:** Store reports, database backups and archives outside publicly accessible web directories.
2. **Implement access controls:** Enforce server-side authentication and authorisation for every patient-report request.
3. **Protect stored information:** Encrypt sensitive documents and backups using secure key-management practices.
4. **Improve document encryption:** Use strong, unique passwords where PDF encryption is necessary.
5. **Sanitise document metadata:** Remove internal usernames, comments, software details and unnecessary filesystem paths before document publication.
6. **Secure database backups:** Restrict backup access and apply appropriate retention and deletion policies.
7. **Enable security monitoring:** Monitor report downloads, failed access attempts and unusual access to sensitive directories.
8. **Conduct security retesting:** Verify that the identified weaknesses have been corrected.

## 7. Evidence Directory

The supplied evidence archive contains the following artefacts:

```
evidence/
├── dig mediroza.png
├── dig mediroza-ns.png
├── dig-mediroza-mx.png
├── nslookup-medirozahospi.png
├── whois-medorozahospit.png
├── whois-mediro2.png
├── whois-medizahospital
├── whatweb-medirozahospitalProj.png
├── whatweb-medirozahospital-proj
├── exiftool-report1.png
├── exiftool-report2.png
├── exiftool-report-3.png
├── exiftool-report3
├── passwordcracker-sqlmap-wordlist.png
├── qpdf.png
├── report3creackeder.png
├── staff-table-week4
├── Shareholders-table
└── documents/
    ├── report1.pdf
    ├── report2.pdf
    └── report_3.pdf
```

The original evidence archive and detailed assessment report should be submitted through the instructor-approved channel.

## 8. Project Completion Summary

| Milestone | Description                                                               | Status    |
| --------- | ------------------------------------------------------------------------- | --------- |
| M1        | Initial access and retrieval of three PDF reports                         | Completed |
| M2        | Password recovery and unlocking of all three PDF reports                  | Completed |
| M3        | Metadata investigation, employee salary analysis and shareholder analysis | Completed |
| M4        | Professional penetration-testing report                                   | Prepared  |

## 9. Conclusion

The NetworkWalks Week 4 project provided practical experience in conducting an authorised web application penetration test, performing reconnaissance, investigating application paths, retrieving designated PDF files, recovering document passwords, analysing metadata and reviewing database extracts.

The exercise strengthened my understanding of information disclosure, document security, access control, evidence collection, risk assessment and security remediation.

Most importantly, it reinforced that successful penetration testing is not just about identifying weaknesses. It also involves demonstrating their impact responsibly, documenting findings accurately and recommending practical solutions.

**Project completed as part of the NetworkWalks B084 Week 4 training assessment.**

---

## Disclaimer

This repository is intended for educational and portfolio documentation of an authorised training exercise only.

All activities must remain within the scope of explicit written authorisation. Do not use these techniques against systems without permission.


```