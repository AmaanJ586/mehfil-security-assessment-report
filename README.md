# Mehfil Event Planners – Web Application Security Assessment

## Project Overview

This project documents a web application security assessment conducted for Mehfil Event Planners as part of an internship security assessment task.

The assessment focused on identifying and understanding common web application vulnerabilities using authorized PortSwigger Web Security Academy training labs.

The primary testing areas were:

- SQL Injection (SQLi)
- Reflected Cross-Site Scripting (XSS)
- Stored Cross-Site Scripting (XSS)

The objective was to document the vulnerabilities, demonstrate their potential impact, provide remediation recommendations, and develop a secure coding checklist.

**Disclaimer:** Testing was performed on PortSwigger Web Security Academy training applications. No testing was conducted against Mehfil Event Planners' actual production application.

---

## Objectives

- Identify vulnerable user-controlled input.
- Demonstrate SQL Injection in a database-driven filter.
- Demonstrate Reflected XSS in a search function.
- Demonstrate Stored XSS in a comment function.
- Capture screenshots as evidence.
- Assign severity levels.
- Recommend appropriate remediation.
- Prepare a security assessment report.
- Develop a secure coding checklist.

---

## Tools Used

| Tool | Purpose |
|---|---|
| PortSwigger Web Security Academy | Authorized vulnerability testing labs |
| Burp Suite | Intercepting and analyzing HTTP requests |
| Web Browser | Testing and validating application behavior |
| Git | Version control |
| GitHub | Repository hosting and project documentation |
| Markdown | Writing the report, findings, checklist, and README |
| Markdown PDF Extension | Converting Markdown documentation into PDF |

---

## Vulnerabilities Identified

| ID | Vulnerability | Affected Functionality | Severity |
|---|---|---|---|
| F-01 | SQL Injection | Category filter | Medium |
| F-02 | Reflected XSS | Search functionality | Medium |
| F-03 | Stored XSS | Comment functionality | High |

### 1. SQL Injection

SQL Injection was demonstrated through the category filter's `category` parameter.

The testing demonstrated that the intended filtering logic could be bypassed, allowing products from multiple categories to be displayed.

**Impact:** Potential unauthorized data access or database manipulation, depending on the application's database structure and privileges.

**Remediation:** Use parameterized SQL queries, validate input, apply least-privilege database permissions, and avoid exposing database errors.

### 2. Reflected XSS

Reflected XSS was demonstrated through the search functionality.

User-controlled input was reflected into the response without appropriate output encoding, allowing JavaScript execution in the browser.

**Impact:** Potential manipulation of page content, unauthorized browser actions, or exposure of information accessible to the victim.

**Remediation:** Implement context-aware output encoding, use secure templating, validate input, and apply Content Security Policy.

### 3. Stored XSS

Stored XSS was demonstrated through the comment functionality.

Submitted content was stored and later rendered in the application, allowing JavaScript execution when the affected content was viewed.

**Impact:** Potential impact on multiple users who access the stored content, including unauthorized browser actions, content manipulation, and possible session-related risks.

**Remediation:** Encode user-generated content, sanitize permitted HTML using allowlist-based libraries, validate input, and implement CSP.

---

## Repository Structure

```text
mehfil-security-assessment-report/
│
├── README.md
│
├── report/
│   └── security-assessment-report.md
│
├── findings/
│   ├── sqli-findings.md
│   └── xss-findings.md
│
├── checklist/
│   └── secure-coding-checklist.md
│
├── screenshots/
│   ├── sqli/
│   └── xss/
│
└── deliverables/
    ├── security-assessment-report.pdf
    └── secure-coding-checklist.pdf
```

---

## Testing Methodology

The assessment followed these steps:

1. Access the authorized training lab.
2. Identify user-controlled inputs and application functionality.
3. Observe normal requests and responses.
4. Intercept requests using Burp Suite.
5. Modify inputs within the authorized lab.
6. Observe the application's behavior.
7. Validate the vulnerability using browser-based testing.
8. Capture screenshots.
9. Document findings, impact, severity, and remediation.

---

## Steps to Reproduce

**Important:** Reproduce these tests only within the corresponding authorized PortSwigger Web Security Academy labs.

### SQL Injection

1. Open the SQL Injection lab involving a vulnerable category filter.
2. Examine the normal category filtering request.
3. Intercept the request using Burp Suite.
4. Send the request to Repeater.
5. Modify the category parameter using the lab's documented testing method.
6. Observe whether the filtering behavior can be bypassed.
7. Record the response and capture screenshots.

**Evidence:** `screenshots/sqli/`

### Reflected XSS

1. Open the Reflected XSS training lab.
2. Locate the search functionality.
3. Submit a normal search and observe the response.
4. Intercept the request using Burp Suite.
5. Examine how the search input is reflected in the response.
6. Validate the vulnerability in the authorized lab.
7. Capture the request, response, and browser evidence.

**Evidence:** `screenshots/xss/`

### Stored XSS

1. Open the Stored XSS training lab.
2. Locate the comment submission functionality.
3. Submit a normal comment and observe how it is displayed.
4. Intercept the submission request using Burp Suite.
5. Examine how submitted content is stored and rendered.
6. Validate the vulnerability in the authorized lab.
7. Revisit the stored content and observe the result.
8. Capture screenshots of the submission and validation.

**Evidence:** `screenshots/xss/`

---

## Documentation

| File | Description |
|---|---|
| `report/security-assessment-report.md` | Complete security assessment report |
| `findings/sqli-findings.md` | SQL Injection technical findings |
| `findings/xss-findings.md` | Reflected and Stored XSS findings |
| `checklist/secure-coding-checklist.md` | Developer security checklist |

PDF versions of the report and checklist are included in the \deliverables/` folder.`

---

## Recommendations

- Use prepared statements and parameterized SQL queries.
- Validate all user-controlled input.
- Encode output according to its context.
- Sanitize user-generated HTML when necessary.
- Implement Content Security Policy.
- Enforce authentication and authorization.
- Use secure session management.
- Protect customer and booking information.
- Perform regular security assessments.
- Retest vulnerabilities after remediation.

---

---

## Final Deliverables

### Security Assessment Report
[Download Security Assessment Report (PDF)](deliverables/security-assessment-report.pdf)

### Secure Coding Checklist
[Download Secure Coding Checklist (PDF)](deliverables/secure-coding-checklist.pdf)

### Demo Recording

[Watch Security Assessment Demo](demo/mehfil-security-assessment-demo.mp4)

The recording demonstrates the completed SQL Injection, Reflected XSS, and Stored XSS labs, along with the final project deliverables.


## Conclusion

This project demonstrated three common web application vulnerabilities in an authorized training environment: SQL Injection, Reflected XSS, and Stored XSS.

The assessment documented evidence, evaluated potential impact, assigned severity levels, and provided practical remediation recommendations.

The report and secure coding checklist provide a foundation for improving the security of Mehfil Event Planners' event booking application.

---

## Author

Security Intern – Ezitech Internship Project
