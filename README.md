# Mediroza General Hospital — Penetration Testing Report (Week 4)

This repository contains my Week 4 submission for the Networkwalks Cybersecurity Internship, Batch B084.

The assignment was a 5-day black-box penetration test against a fictional hospital website, built specifically for this internship as a safe, authorized training environment. The goal was to work through the engagement like a real pentest: recon first, then find and prove real vulnerabilities, then write everything up in a professional report.

## 🎯 Objective

The engagement was broken into four milestones:

- M1 — Initial Access: get into the patient portal and retrieve the 3 confidential lab reports
- M2 — Data Extraction: crack the password protecting each of the 3 PDF files
- M3 — Further Exposure: find a deeper issue leading to staff salary and shareholder data
- M4 — Reporting: document every finding in a proper penetration testing report

## 🛠️ Tools Used

- WHOIS — domain registration lookup
- Nmap / Nmap -sV — port scanning and service/version detection
- Browser manual testing — probing the login forms for weaknesses
- pdf2john + John the Ripper — extracting and cracking PDF password hashes
- curl / wget — pulling robots.txt and downloading the exposed backup file

## 🔍 Methodology

1. Recon the target — resolve the domain, scan open ports, fingerprint the web stack
2. Manually test the login forms for unusual behavior
3. Confirm and exploit the vulnerability found
4. Extract and crack any protected files recovered
5. Dig deeper into what was exposed for further findings
6. Document everything with evidence and remediation steps

## 🚨 Findings Summary

**1. SQL Injection — Full Authentication Bypass**
The patient login page didn't sanitize user input. A single quote in the username field returned a raw SQL error, confirming the vulnerability. A crafted payload then bypassed the login entirely with no valid password, giving full access to all three patients' confidential lab reports.

**2. Weak, Crackable PDF Passwords**
All three retrieved lab reports were password-protected, but the passwords were extremely weak. Two cracked instantly against a small wordlist (123456, password), and the third fell within seconds using a larger dictionary attack.

**3. Exposed Database Backup**
Checking robots.txt revealed a hidden folder that wasn't meant to be found. That folder had directory listing enabled, exposing a full database backup containing staff names, job titles, salaries, national ID numbers, and shareholder ownership details — all downloadable without any authentication.

**4. Verbose SQL Error Messages**
The application displayed full, unmodified database errors to users, which made confirming and refining the injection much easier than it should have been.

## ⚠️ Risk Rating

- SQL Injection / Authentication Bypass — Critical
- Exposed Database Backup — Critical
- Weak PDF Passwords — Medium
- Verbose SQL Errors — Low

## ✅ Recommendations

- Use parameterized queries / prepared statements instead of raw SQL
- Turn off detailed error messages in production
- Remove backup files from any public-facing folder
- Disable directory listing on the web server
- Enforce a real password policy for protected documents
- Treat robots.txt as a courtesy to search engines, not a security control

## 📂 Repo Contents

- Mediroza_Pentest_Report.pdf — the full report with evidence for every finding
- screenshots/ — supporting screenshots referenced throughout the report

## 💡 What I Learned

This week showed me that the most damaging issues often aren't exotic exploits — they're basics that got skipped: unsanitized input, weak passwords, and a backup file left in a public folder. Checking robots.txt turned out to matter just as much as running SQL injection payloads. Going forward, I want to get faster at recon so I spend less time guessing and more time confirming.

## ✍️ Author

**Nayak Mahek Dharmesh**
Networkwalks Cybersecurity Internship — Batch B084

🔗 LinkedIn post: https://www.linkedin.com/feed/update/urn:li:activity:7532704402810351616/
