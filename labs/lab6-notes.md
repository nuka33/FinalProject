# Lab 6 Notes

## Lab Focus
This lab focused on security verification, ethics, and responsible AI-assisted development.

## What I Did
I created a Python 3.12 authentication module with registration, login, logout, password hashing, and session validation. I also added a Flask wrapper for dynamic testing and documented security scans, fuzz testing, remediation, and ethics.

## AI Tool Used
AI coding assistant

## Main Prompts Used
- Create a Python 3.12 authentication module using Argon2 password hashing and secure session tokens.
- Run Bandit and document all security findings.
- Run Semgrep and document all findings, including low severity.
- Create Hypothesis fuzz tests for null bytes, Unicode, long inputs, invalid types, and unsafe authentication behavior.
- Create a Flask wrapper for OWASP ZAP testing.
- Document remediation and ethics.

## Code or Output Evidence
- Bandit result: no issues identified across 251 lines of code.
- Semgrep result: 0 findings, 0 blocking findings, 290 rules run, 10 targets scanned.
- Hypothesis result: `4 passed, 1 warning in 1.32s`.
- Flask wrapper prepared routes for `/health`, `/register`, `/login`, and `/logout`.
- [Placeholder: Add OWASP ZAP screenshot or exported alert result.]

## Challenges
Static scanners did not find issues, but manual review found a realistic hardening concern: unbounded password length. Long passwords can cause denial-of-service risk when expensive hashing is used, so a maximum password length was added.

## What I Learned
I learned that security verification requires both tools and human judgment. AI can generate useful security code, but the developer is responsible for reviewing, testing, and ethically owning the final result.
