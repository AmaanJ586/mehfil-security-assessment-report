# Security Assessment Report

## Mehfil Event Planners

| Report Detail | Information |
|---|---|
| Client | Mehfil Event Planners |
| Assessment | Web Application Security Assessment |
| Assessment Focus | SQL Injection and Cross-Site Scripting |
| Testing Environment | PortSwigger Web Security Academy |
| Prepared By | Security Intern |
| Report Date | November 2026 |
| Assessment Type | Authorized Training Environment |

---

# 1. Executive Summary

This security assessment was conducted to evaluate common web application security vulnerabilities using the PortSwigger Web Security Academy's authorized training environment. The assessment focused on SQL Injection (SQLi) and Cross-Site Scripting (XSS), two vulnerabilities that can compromise the security, integrity, and confidentiality of web applications.

Testing activities included identifying vulnerable input parameters, examining application responses, validating vulnerabilities within the controlled lab environment, and documenting supporting evidence.

The assessment identified SQL Injection and Cross-Site Scripting vulnerabilities in the tested training applications. These vulnerabilities demonstrate how improperly handled user input can potentially allow attackers to manipulate database queries or execute malicious scripts in a victim's browser.

Recommendations include using parameterized SQL queries, validating user input, implementing context-aware output encoding, applying Content Security Policy (CSP), and following secure coding practices.

The findings and recommendations in this report are intended to help Mehfil Event Planners improve the security of its event booking web application and reduce the risk of similar vulnerabilities.

**Important Disclaimer:** Testing was performed on authorized training applications hosted by PortSwigger Web Security Academy. The findings demonstrate security risks and should not be interpreted as confirmed vulnerabilities in Mehfil Event Planners' actual production application.

---

# 2. Assessment Scope

## 2.1 Objectives

The objectives of this assessment were:

- Identify SQL Injection vulnerabilities.
- Identify Reflected and Stored XSS vulnerabilities.
- Demonstrate the security impact of vulnerable input handling.
- Document evidence of testing.
- Assign severity levels based on demonstrated behavior and potential impact.
- Provide practical remediation recommendations.
- Develop a secure coding checklist for developers.

## 2.2 Scope

The assessment covered the following vulnerability categories in PortSwigger Web Security Academy training applications:

| Category | Functionality Tested |
|---|---|
| SQL Injection | Product category filtering |
| Reflected XSS | Search functionality |
| Stored XSS | Comment submission functionality |

Testing was restricted to the authorized training environment.

The actual Mehfil Event Planners production application was not tested.

---

# 3. Assessment Methodology

The assessment followed a basic web application security testing process:

1. Examine the functionality and identify user-controlled inputs.
2. Observe normal application behavior and baseline requests.
3. Intercept and examine requests using Burp Suite.
4. Modify inputs within the authorized training environment.
5. Observe application responses and identify unexpected behavior.
6. Validate the identified vulnerability.
7. Capture screenshots as evidence.
8. Document findings, severity, impact, and remediation.

The assessment used manual testing techniques and browser-based validation.

---

# 4. Severity Classification

The following severity levels were used:

| Severity | Description |
|---|---|
| High | Vulnerability could cause significant security impact, affect multiple users, or expose sensitive functionality or information. |
| Medium | Vulnerability could compromise application functionality, expose limited information, or affect users under certain conditions. |
| Low | Vulnerability has limited impact and is unlikely to cause significant security damage. |

Severity ratings in this report are provisional assessments based on demonstrated behavior in the training environment. Actual production severity may vary depending on the affected data, application functionality, user privileges, and security controls.

---

# 5. Findings Summary

| ID | Vulnerability | Affected Functionality | Severity |
|---|---|---|---|
| F-01 | SQL Injection | Category filter | Medium |
| F-02 | Reflected XSS | Search functionality | Medium |
| F-03 | Stored XSS | Comment functionality | High |

**Total Findings:** 3

---

# 6. Detailed Findings

## F-01: SQL Injection in Category Filter

**Severity:** Medium  
**Vulnerability Type:** SQL Injection (SQLi)  
**Affected Endpoint:** `/filter`  
**Affected Parameter:** `category`

### Description

The application was found to be vulnerable to SQL Injection through the `category` parameter of the product filtering functionality.

The application did not properly handle user input before using it in a database query. By modifying the category parameter, it was possible to interfere with the intended filtering logic and retrieve products outside the selected category.

### Evidence

**Baseline testing**

![Baseline Page](../screenshots/sqli/baseline-page.png)

![Baseline Request](../screenshots/sqli/baseline-request.png)

![Normal Response](../screenshots/sqli/normal-response.png)

**Request analysis and validation**

![Repeater Request](../screenshots/sqli/repeater-request.png)

![SQL Injection Evidence](../screenshots/sqli/sql-injection-evidence.png)

**Lab documentation**

![Lab Description](../screenshots/sqli/lab-description.png)

![Lab Solved](../screenshots/sqli/lab-solved.png)

### Impact

An attacker exploiting this vulnerability could potentially bypass application filtering restrictions and access information that should not be returned by the intended query.

Depending on the database structure, query permissions, and vulnerable code, SQL Injection may also lead to unauthorized disclosure of sensitive information or other database manipulation.

The testing confirmed category-filter bypass and retrieval of additional products. More extensive database access or modification was not demonstrated during this assessment.

### Remediation

1. Use parameterized queries or prepared statements for all database operations.
2. Never construct SQL queries by directly concatenating user input.
3. Validate input against expected values and data types.
4. Apply the principle of least privilege to database accounts.
5. Avoid exposing detailed database errors to users.
6. Conduct security testing on database-driven filters and search functions.
7. Keep database libraries and frameworks updated.

### Recommendation

Mehfil Event Planners should ensure that all database queries in its event booking application use parameterized statements. Input validation should be implemented as an additional security layer, and database permissions should be restricted to only the operations required by the application.

---

## F-02: Reflected Cross-Site Scripting

**Severity:** Medium  
**Vulnerability Type:** Reflected XSS  
**Affected Functionality:** Search functionality  
**Affected Input:** Search input

### Description

The application was found to be vulnerable to Reflected Cross-Site Scripting (XSS) through its search functionality.

User-supplied input was reflected into the application's response without appropriate output encoding. Testing demonstrated that specially crafted input could be interpreted by the browser as executable JavaScript rather than harmless text.

### Evidence

**Lab overview**

![Reflected XSS Lab](../screenshots/xss/1-reflected-xss-lab-description.png)

**Input and reflection**

![Search Input](../screenshots/xss/2-reflected-search-input.png)

![Search Result](../screenshots/xss/3-reflected-search-result.png)

**Request and response analysis**

![Burp Request Response](../screenshots/xss/4-reflected-burp-request-response.png)

![Repeater Response](../screenshots/xss/5-reflected-repeater-response-inspection.png)

![Response Test Location](../screenshots/xss/6-reflected-response-test-location.png)

![HTML Context](../screenshots/xss/7-reflected-html-context-h1.png)

**Validation**

![Injection Test](../screenshots/xss/8-reflected-javascript-injection-test.png)

![Open in Browser](../screenshots/xss/9-reflected-open-in-browser.png)

![Browser Link](../screenshots/xss/10-reflected-browser-link.png)

![JavaScript Execution](../screenshots/xss/11-reflected-xss-alert-execution.png)

**Lab completion**

![Reflected XSS Solved](../screenshots/xss/12-reflected-xss-lab-solved.png)

### Impact

An attacker could potentially craft a malicious URL and trick a user into opening it.

Depending on the application's context and security controls, successful exploitation could allow an attacker to perform actions within the victim's browser session, manipulate displayed content, or obtain sensitive information accessible to the victim.

The testing demonstrated JavaScript execution in the training environment. Access to actual customer accounts or sensitive information was not tested.

### Remediation

1. Apply context-aware output encoding to all user-controlled data before displaying it.
2. Use secure templating frameworks that automatically escape output.
3. Validate input according to the expected format and business requirements.
4. Avoid inserting untrusted input directly into HTML.
5. Use Content Security Policy (CSP) as an additional security layer.
6. Avoid unsafe JavaScript functions and DOM operations when handling user-controlled content.
7. Test search functionality for XSS during security reviews.

### Recommendation

All user-controlled search input should be safely encoded before rendering. The development team should review the search functionality and ensure that input cannot be interpreted as executable HTML or JavaScript.

---

## F-03: Stored Cross-Site Scripting

**Severity:** High  
**Vulnerability Type:** Stored XSS  
**Affected Functionality:** Comment functionality  
**Affected Input:** Comment submission form

### Description

The application was found to be vulnerable to Stored Cross-Site Scripting (XSS) through its comment submission functionality.

User-submitted content was stored by the application and later displayed to visitors without appropriate output encoding. Testing demonstrated that submitted content could cause JavaScript to execute when the stored comment was viewed.

Unlike Reflected XSS, the malicious content remained stored within the application and could affect users viewing the affected content later.

### Evidence

**Lab overview**

![Stored XSS Lab](../screenshots/xss/13-stored-xss-lab-description.png)

**Comment submission**

![Comment Form](../screenshots/xss/14-stored-xss-comment-form.png)

![Burp Request Response](../screenshots/xss/15-stored-xss-burp-request-response.png)

![Comment Submission](../screenshots/xss/16-stored-xss-comment-submission.png)

**Validation**

![Stored JavaScript Execution](../screenshots/xss/17-stored-xss-alert-execution.png)

**Lab completion**

![Stored XSS Solved](../screenshots/xss/18-stored-xss-lab-solved.png)

### Impact

Stored XSS can affect multiple users who visit a page containing the malicious stored content.

Potential consequences include:

- Unauthorized actions performed through a victim's browser.
- Manipulation of page content.
- Exposure of information accessible to the victim.
- Damage to the organization's reputation and user trust.
- Potential compromise of user sessions, depending on session protections and application functionality.

The testing demonstrated JavaScript execution through stored comment content in the training environment. Actual customer accounts, personal information, or production data were not accessed.

### Remediation

1. Encode user-submitted content before displaying it.
2. Sanitize HTML if the application allows users to submit formatted content.
3. Use secure templating systems with automatic output encoding.
4. Validate and restrict submitted content according to business requirements.
5. Implement Content Security Policy (CSP).
6. Review all pages that display stored user comments.
7. Remove malicious stored content if discovered during an incident.

### Recommendation

Mehfil Event Planners should ensure that comments and other user-generated content are safely handled before being stored and displayed. Output encoding and appropriate sanitization should be implemented to prevent submitted content from being interpreted as executable scripts.

---

# 7. Overall Risk Assessment

The assessment identified three vulnerability types in authorized training environments: SQL Injection, Reflected XSS, and Stored XSS.

Stored XSS was assigned High severity due to its potential to affect multiple users who view the compromised content. SQL Injection and Reflected XSS were assigned Medium severity based on the demonstrated behavior in the training environment.

These findings highlight the importance of secure input handling, proper database query construction, and safe output rendering.

The actual risk to Mehfil Event Planners cannot be confirmed without testing its production application.

---

# 8. General Security Recommendations

The following security improvements are recommended:

1. Implement parameterized queries throughout the application.
2. Validate all user inputs using appropriate allowlists and data types.
3. Apply context-aware output encoding.
4. Sanitize user-generated HTML where necessary.
5. Implement Content Security Policy headers.
6. Apply least-privilege permissions to database accounts.
7. Avoid displaying detailed errors to users.
8. Regularly update frameworks, libraries, and dependencies.
9. Conduct periodic security assessments and code reviews.
10. Educate developers about common web application vulnerabilities.

---

# 9. Conclusion

This assessment demonstrated SQL Injection and Cross-Site Scripting vulnerabilities within authorized PortSwigger Web Security Academy training applications.

The findings show how insecure handling of user input can introduce security risks into web applications. Implementing the recommended remediation measures can help reduce these risks and improve the security of web applications.

No testing was performed against Mehfil Event Planners' actual production application. Therefore, this report should be treated as a training-based security assessment and a set of recommendations for improving application security.

---

# Appendix A — Assessment Evidence

Screenshots documenting the assessment activities, request analysis, vulnerability validation, and successful lab completion are included throughout this report.

The evidence is organized within the repository's `screenshots/` directory:

- `screenshots/sqli/` — SQL Injection testing evidence.
- `screenshots/xss/` — Reflected and Stored XSS testing evidence.

---

# Appendix B — Supporting Documentation

Additional documentation included in this repository:

- `findings/sqli-findings.md` — SQL Injection assessment details.
- `findings/xss-findings.md` — Reflected and Stored XSS assessment details.
- `checklist/secure-coding-checklist.md` — Secure coding checklist.
- `README.md` — Project overview, testing methodology, and repository guide.
