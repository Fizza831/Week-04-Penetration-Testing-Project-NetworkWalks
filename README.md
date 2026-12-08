# Week 04 – Penetration Testing Project | NetworkWalks

| **Field** | **Details** |
|---|---|
| **Pentester Name** | Fizza Mushtaq |
| **Program/Batch** | B084-NETWORKWALKS |
| **Intern ID** | NW-084-347 |
| **Project** | Week 04 – Penetration Testing Assessment |
| **Target** | Mediroza General Hospital (Training Environment) |
| **Environment** | Kali Linux |
| **Evidence** | Screenshots, command outputs, and practical lab files |

## Project Overview

This project focuses on conducting a structured security assessment of the Mediroza General Hospital training environment. The practical work covered web reconnaissance, directory and resource discovery, login behavior analysis, backup-file exposure checks, PDF security analysis, and SQL injection concepts.

The assessment also included local demonstrations to understand vulnerable SQL query handling and its secure implementation using parameterized queries.

The work was performed as part of the **NetworkWalks Cybersecurity Internship – Week 04**.

## Project Modules

### M1: Web Reconnaissance and Security Assessment

**Objective:** Identify publicly exposed resources, observe website behavior, and examine potential security weaknesses.

**Tools and Technologies:**
- Kali Linux
- Web Browser
- curl
- HTTP response analysis
- HTML source inspection

**Practical Implementation:**

1. Inspected the website's `robots.txt` file.
2. Reviewed the public sitemap for indexed website pages.
3. Identified accessible patient, staff, and legacy directories.
4. Examined directory listing behavior and exposed resource paths.
5. Checked the patient reports directory and observed its HTTP response.
6. Inspected the patient download endpoint and its redirect behavior.
7. Reviewed the patient portal login page and its publicly visible information.
8. Compared login responses to identify username enumeration behavior.
9. Demonstrated SQL injection concepts in a separate local SQLite lab.
10. Implemented and tested a parameterized-query approach as a remediation.

**Key Observations:**

- Sensitive directory paths were disclosed through `robots.txt`.
- Directory listings were accessible in the observed patient, staff, and legacy paths.
- The patient reports directory returned HTTP 403.
- The download endpoint redirected unauthenticated requests to the login page.
- Different login responses indicated possible username enumeration.
- A legacy SQL backup filename was discovered in the publicly accessible legacy directory.

**Result:** Identified multiple security observations requiring further investigation and remediation.

### M2: PDF Security Analysis and Password Recovery

**Objective:** Understand PDF password protection, hash extraction, password recovery, and file decryption using provided synthetic lab files.

**Tools Used:**
- Kali Linux
- pdf2john
- John the Ripper
- qpdf
- pdfinfo

**Practical Implementation:**

1. Inspected the provided password-protected PDF.
2. Extracted its password hash.
3. Saved the extracted hash for password-cracking analysis.
4. Used John the Ripper to perform password recovery.
5. Recovered the password from the provided lab file.
6. Used qpdf to decrypt the protected PDF.
7. Verified the decrypted file using PDF information tools.

**Result:** Successfully recovered the password and verified decryption of the provided synthetic PDF.

### M3: Backup Exposure and PDF Metadata Analysis

**Objective:** Examine a publicly referenced backup resource and understand PDF metadata inspection.

**Tools Used:**
- Kali Linux
- curl
- HTTP response analysis
- ExifTool

**Practical Implementation:**

1. Identified the legacy SQL backup filename through the directory listing.
2. Sent an HTTP HEAD request to inspect the backup resource.
3. Recorded the HTTP response, content type, and content length.
4. Reviewed the backup resource's accessibility without downloading or inspecting its contents.
5. Used ExifTool to inspect metadata from a separate synthetic PDF file.

**Key Observation:**

The legacy SQL backup endpoint returned HTTP 200, with a response indicating `text/x-sql` content and a content length of 6346 bytes.

The backup contents were not downloaded or inspected. Therefore, the presence of the file indicates a potential exposure that requires investigation, not a confirmed data breach.

**Result:** Documented the backup resource's accessibility and practiced metadata inspection using a synthetic PDF.

## Local SQL Injection Demonstration

A separate local SQLite lab was used to understand SQL injection and secure query handling.

Two implementations were examined:

- **Vulnerable implementation:** Demonstrated the risks of constructing SQL queries through direct string interpolation.
- **Secure implementation:** Used parameterized queries to prevent user input from being interpreted as SQL commands.

The demonstration was conducted locally and was not an exploitation of the Mediroza target.

## Key Learning Outcomes

- Performing web reconnaissance and resource discovery.
- Understanding `robots.txt` and sitemap information.
- Inspecting HTTP responses and redirect behavior.
- Recognizing potential directory listing and backup exposure risks.
- Understanding username enumeration.
- Extracting and analyzing PDF password hashes.
- Using John the Ripper and qpdf for PDF password recovery and decryption.
- Inspecting PDF metadata using ExifTool.
- Understanding SQL injection through a local lab.
- Applying parameterized queries as a secure coding practice.
- Maintaining evidence and documenting security observations accurately.

## Important Scope and Limitations

- The assessment was conducted within the assigned training environment.
- The SQL injection demonstration was performed locally using a synthetic SQLite database.
- Patient reports were not retrieved or inspected.
- The legacy SQL backup was not downloaded or inspected.
- PDF password recovery and metadata inspection were performed using synthetic lab files.
- No claim is made that a live SQL injection, authentication bypass, or patient-data breach was achieved.

## Conclusion

Week 04 provided practical experience in web reconnaissance, security assessment, PDF analysis, backup exposure checks, and SQL injection concepts.

The exercises helped develop a better understanding of how publicly accessible resources and insecure configurations can create security risks, as well as how secure coding practices can reduce those risks.

All activities were documented with supporting evidence and performed within the scope of the assigned cybersecurity training exercises.

---


