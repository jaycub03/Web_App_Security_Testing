# Web Application Security Testing - OWASP ZAP

Dynamic application security testing (DAST) on a Docker containerized DVWA environment using OWASP ZAP 2.17.0. Identified and validated web application vulnerabilities and generated a structured vulnerability assessment report.

## Overview
**Tool:** OWASP ZAP 2.17.0 (ZAP by Checkmarx)  
**Target:** DVWA (Damn Vulnerable Web Application) running on Docker at localhost:8080  
**Test Type:** Dynamic Application Security Testing (DAST)  
**Date:** February 4, 2026  
**Endpoints Scanned:** 1,494  

## Vulnerabilities Found

| Vulnerability | Risk | Confidence | CWE |
|---|---|---|---|
| CSP: Failure to Define Directive with No Fallback | Medium | High | CWE-693 |
| User Controllable HTML Element Attribute (Potential XSS) | Informational | Low | CWE-20 |
| Information Disclosure - Sensitive Information in URL | Informational | Medium | CWE-598 |
| Authentication Request Identified | Informational | Medium | N/A |

## Key Findings

### Finding 1 — Missing Content Security Policy (CSP) — Medium Risk
The application failed to define CSP directives with no fallback on the ACSRF endpoint. This allows browsers to load resources from any origin, increasing the attack surface for XSS and data injection attacks.
- **Affected URL:** GET http://localhost:8080/UI/acsrf/
- **CWE:** CWE-693 (Protection Mechanism Failure)
- **Remediation:** Implement a strict CSP header defining all resource directives

### Finding 2 — Potential XSS via User Controllable HTML Attributes — Informational
ZAP identified user-controllable input being reflected in HTML element attributes, indicating potential cross-site scripting attack vectors that require manual validation.
- **CWE:** CWE-20 (Improper Input Validation)
- **Remediation:** Implement input validation and output encoding on all user-supplied data

### Finding 3 — Sensitive Information in URL — Informational
API keys and credentials were identified being passed as URL parameters, which can be logged in server access logs and browser history.
- **CWE:** CWE-598 (Information Exposure Through Query Strings in GET Request)
- **Remediation:** Move sensitive parameters to POST request body or request headers

## Environment
- Docker containerized DVWA instance
- OWASP ZAP 2.17.0 configured as intercepting proxy
- Active and passive scanning performed against localhost:8080
- 1,494 endpoints crawled and tested

## Screenshots
![ZAP Scan](zap_scan.PNG)
![ZAP Alerts](zap_alerts.PNG)
![XSS Evidence](xss_proof.PNG)
![ZAP Evidence](zap_evidence.PNG)
![Docker Working](Docker_Working.PNG)
![Login](Login.PNG)
![Security Low](Security_low.PNG)

## Report
Full ZAP scanning report available: [zap_report.pdf](zap_report.pdf)

## Tools Used
- OWASP ZAP 2.17.0
- Docker Desktop
- DVWA (Damn Vulnerable Web Application)
- OWASP Testing Guide (WSTG)
