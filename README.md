# Week 4 Internship — Web Application Security Assessment

**Author:** Ahmed Umar
**Networkwalks Internship Week:** Week 4

A summary of vulnerability classes identified during a security assessment of a web application and patient-facing portal. Target identity, exact paths, and credentials have been withheld pending remediation and responsible disclosure.

| # | Finding | Category | Severity |
|---|---------|----------|----------|
| 1 | Sensitive backup file publicly accessible via an unprotected directory, exposing internal personnel and organizational records | Information Disclosure | Critical |
| 2 | Confidential documents protected only by weak, easily guessable passwords | Authentication / Access Control | High |
| 3 | Sensitive internal paths disclosed via `robots.txt` | Information Disclosure | Medium |

## Methodology (high level)

- WHOIS / DNS reconnaissance
- `robots.txt` review
- HTTP header analysis
- Directory and path enumeration
- Credential strength testing on protected documents

## Evidence (Screenshots)

*Non-sensitive process screenshots only — no exposed records, credentials, or identifying details shown.*

![Screenshot 1](rv1.png)
*Caption: describe the step shown (e.g. tool output, request/response headers) — avoid any visible hostnames, file contents, or credentials.*

![Screenshot 2](rv2.png)
*Caption: describe the step shown.*

![Screenshot 3](rv3.png)
*Caption: describe the step shown.*

![Screenshot 4](rv4.png)
*Caption: describe the step shown.*

## Notes

- Specific domains, file paths, and passwords are intentionally omitted from this summary.
- Full technical details were reported privately to the affected organization.
