# FUTURE_CS_01 — Vulnerability Assessment Report

## Website Tested
http://demo.testfire.net
(AltoroJ - Intentionally vulnerable demo banking site by HCL/IBM)

## Date
20 May 2026

## Intern Name
Priyanshu Mohan Vishwakarma

##Intern ID
CIN:FIT/MAY26/CS8442

## Internship
Future Interns — Cyber Security Track (CS)

## Scope
Read-only, passive scanning only.
No exploitation or active attacks performed.

## Tools Used
- Nmap (port and service enumeration)
- OWASP ZAP (passive vulnerability scan)
- SecurityHeaders.com (header grading)
- Browser DevTools / Page Source inspection

## Key Findings Summary
| # | Finding | Risk Level |
|---|---|---|
| 1 | Site Not Using HTTPS | High |
| 2 | Missing Security Headers | High |
| 3 | Content Security Policy Missing | High |
| 4 | Insecure Cookie Configuration | High |
| 5 | Unnecessary Open Ports | High |
| 6 | GitHub Source Code Exposed | High |
| 7 | Exposed REST API (Swagger) | High |
| 8 | Server Version Exposed | Medium |
| 9 | Server Information Leak | Medium |
| 10 | Clickjacking Protection Missing | Medium |
| 11 | Cookie SameSite Missing | Medium |
| 12 | Session Management Weakness | Medium |
| 13 | Anti-CSRF Tokens Missing | Medium |
| 14 | Cross Domain JS Inclusion | Medium |
| 15 | Subresource Integrity Missing | Medium |
| 16 | Server Status Page Exposed | Medium |
| 17 | Source Code Comments | Low |
| 18 | Keywords Exposed in Comments | Low |
| 19 | X-Content-Type-Options Missing | Low |
| 20 | robots.txt Missing | Low |
| 21 | Internal Structure Exposed | Low |

## Total Findings
- High Risk: 7
- Medium Risk: 9
- Low Risk: 5
- Total: 21

## Repository Structure
FUTURE_CS_01/
├── README.md
├── report/
│   └── Vulnerability Assessment Report.pdf
├── evidence/
│   ├── screenshots/
│   └── tool-outputs/
│       ├── nmap_output.txt
│       └── Vulnerability Assessment Report.html

## Disclaimer
This assessment was conducted ethically and passively
for educational purposes only as part of Future Interns
Cyber Security Internship Program.
No exploitation or active attacks were performed.

