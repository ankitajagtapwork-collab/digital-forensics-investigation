Digital Forensics Investigation

Project Overview

This project demonstrates a beginner-level digital forensics investigation using simulated digital evidence. It focuses on examining suspicious login activity, analysing file metadata, documenting evidence, and verifying evidence integrity using cryptographic hashing.

The investigation follows basic digital forensic procedures using Autopsy and Windows PowerShell.

Objectives

- Understand the digital forensic investigation process.
- Identify and examine digital evidence.
- Analyse simulated suspicious login activity.
- Examine file metadata using Autopsy.
- Calculate and verify MD5 and SHA-256 hashes.
- Maintain evidence documentation and chain of custody.
- Prepare a structured digital forensics investigation report.

Tools and Technologies

- Autopsy: Digital forensic examination and metadata analysis.
- Windows PowerShell: MD5 and SHA-256 hash calculation and verification.
- Notepad: Creation and documentation of simulated evidence files.
- Windows File Explorer: Evidence file management.

Evidence Examined

Evidence E-001: Suspicious Activity

File: "Suspicious_Activity.txt.txt"

Contains simulated information describing multiple unsuccessful login attempts followed by a successful login.

Examination included:

- File content analysis.
- Metadata examination using Autopsy.
- SHA-256 hash calculation and verification using PowerShell.

Evidence E-002: Simulated Login Events

File: "Simulated_Login_Events.txt"

Contains four simulated authentication records:

- Three failed login attempts.
- One successful login.
- Target account: Admin.
- Source IP address: 192.0.2.10.

Examination included:

- Reviewing login records in Autopsy.
- Analysing file metadata.
- MD5 and SHA-256 hash calculation.
- Independent hash verification using Windows PowerShell.

Investigation Methodology

1. Evidence Preparation: Created simulated digital evidence files for examination.
2. Evidence Identification: Identified the evidence files and assigned evidence IDs.
3. Evidence Examination: Added the evidence files to an Autopsy case and examined their contents.
4. Metadata Analysis: Reviewed file properties and exported metadata into CSV format.
5. Integrity Verification: Calculated cryptographic hashes and compared Autopsy values with Windows PowerShell results.
6. Documentation: Recorded evidence details, examination observations, hash values, and chain-of-custody information.
7. Reporting: Prepared an investigation report and documented the findings.

Key Findings

- Two simulated evidence files were successfully examined.
- Three failed login attempts were followed by a successful login in E-002.
- All four simulated login events involved the same account and source IP address.
- Metadata was examined and exported using Autopsy.
- MD5 and SHA-256 hash values were independently verified for E-002.
- The SHA-256 hash of E-001 was independently checked using PowerShell.

The login pattern may be consistent with password guessing. However, the records are simulated and do not establish that a real cyberattack occurred.

Project Limitations

- All evidence used in this project is simulated.
- No real-world security incident was investigated.
- The project focuses on logical file examination rather than a complete forensic disk image.
- Deleted-file recovery and actual Windows event log analysis are outside the scope of the work completed so far.

Learning Outcomes

- Understanding basic digital forensic investigation procedures.
- Examining digital evidence using Autopsy.
- Analysing file metadata.
- Understanding MD5 and SHA-256 hashing.
- Verifying evidence integrity using multiple tools.
- Maintaining evidence logs and chain-of-custody records.
- Preparing structured forensic investigation documentation.

Project Status

In Progress

Investigator

Ankita Jagtap

---

This project was developed for educational and practical learning purposes.