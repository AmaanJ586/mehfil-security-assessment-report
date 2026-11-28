# Cross-Site Scripting (XSS) Findings

## Finding 1: Reflected Cross-Site Scripting

**Severity:** Medium  
**Vulnerability Type:** Reflected XSS  
**Affected Functionality:** Search functionality  
**Affected Input:** Search input  
**Test Environment:** PortSwigger Web Security Academy  

### 1. Description

The application was found to be vulnerable to Reflected Cross-Site Scripting (XSS) through its search functionality.

User-supplied input was reflected into the application's response without appropriate output encoding. Testing demonstrated that specially crafted input could be interpreted by the browser as executable JavaScript rather than harmless text.

### 2. Testing and Evidence

The search request was intercepted and examined using Burp Suite. The submitted input was reflected in the page response.

Browser testing confirmed that JavaScript execution was possible, demonstrating that the input was not safely handled in the relevant output context.

**Evidence:**

### Evidence

**1. Lab Overview**

![Reflected XSS Lab](../screenshots/xss/1-reflected-xss-lab-description.png)

**2. Input and Reflection**

![Search Input](../screenshots/xss/2-reflected-search-input.png)

![Search Result](../screenshots/xss/3-reflected-search-result.png)

**3. Request and Response Analysis**

![Burp Request Response](../screenshots/xss/4-reflected-burp-request-response.png)

![Repeater Response](../screenshots/xss/5-reflected-repeater-response-inspection.png)

![Response Test Location](../screenshots/xss/6-reflected-response-test-location.png)

![HTML Context](../screenshots/xss/7-reflected-html-context-h1.png)

**4. Validation**

![Injection Test](../screenshots/xss/8-reflected-javascript-injection-test.png)

![Open in Browser](../screenshots/xss/9-reflected-open-in-browser.png)

![Browser Link](../screenshots/xss/10-reflected-browser-link.png)

![JavaScript Execution](../screenshots/xss/11-reflected-xss-alert-execution.png)

**5. Lab Completion**

![Reflected XSS Solved](../screenshots/xss/12-reflected-xss-lab-solved.png)


### 3. Impact

An attacker could potentially craft a malicious URL and trick a user into opening it.

Depending on the application's context and security controls, successful exploitation could allow an attacker to perform actions within the victim's browser session, manipulate displayed content, or obtain sensitive information accessible to the victim.

The testing demonstrated JavaScript execution in the training environment. Access to actual customer accounts or sensitive information was not tested.

### 4. Severity Assessment

**Medium**

The vulnerability requires a victim to interact with a crafted link or request. However, successful exploitation could affect the victim's browser session and compromise trust in the application.

Severity may increase if sensitive user information or privileged functionality is accessible through the affected context.

### 5. Remediation

1. Apply context-aware output encoding to all user-controlled data before displaying it.
2. Use secure templating frameworks that automatically escape output.
3. Validate input according to the expected format and business requirements.
4. Avoid inserting untrusted input directly into HTML.
5. Use Content Security Policy (CSP) as an additional security layer.
6. Avoid unsafe JavaScript functions and DOM operations when handling user-controlled content.
7. Test search functionality for XSS during security reviews.

---

## Finding 2: Stored Cross-Site Scripting

**Severity:** High  
**Vulnerability Type:** Stored XSS  
**Affected Functionality:** Comment functionality  
**Affected Input:** Comment submission form  
**Test Environment:** PortSwigger Web Security Academy  

### 1. Description

The application was found to be vulnerable to Stored Cross-Site Scripting (XSS) through its comment submission functionality.

User-submitted content was stored by the application and later displayed to visitors without appropriate output encoding. Testing demonstrated that submitted content could cause JavaScript to execute when the stored comment was viewed.

Unlike Reflected XSS, the malicious content remained stored within the application and could affect users viewing the affected content later.

### 2. Testing and Evidence

The comment submission functionality was examined using Burp Suite.

Testing confirmed that submitted content was accepted and stored. When the resulting comment was displayed in the browser, JavaScript execution was demonstrated.

**Evidence:**

### Evidence

**1. Lab Overview**

![Stored XSS Lab](../screenshots/xss/13-stored-xss-lab-description.png)

**2. Comment Submission**

![Comment Form](../screenshots/xss/14-stored-xss-comment-form.png)

![Burp Request Response](../screenshots/xss/15-stored-xss-burp-request-response.png)

![Comment Submission](../screenshots/xss/16-stored-xss-comment-submission.png)

**3. Validation**

![Stored JavaScript Execution](../screenshots/xss/17-stored-xss-alert-execution.png)

**4. Lab Completion**

![Stored XSS Solved](../screenshots/xss/18-stored-xss-lab-solved.png)


### 3. Impact

Stored XSS can affect multiple users who visit a page containing the malicious stored content.

Potential consequences include:

- Unauthorized actions performed through a victim's browser.
- Manipulation of page content.
- Exposure of information accessible to the victim.
- Damage to the organization's reputation and user trust.
- Potential compromise of user sessions, depending on session protections and application functionality.

The assessment confirmed stored JavaScript execution in the training environment. Actual customer accounts, sessions, or sensitive business data were not accessed.

### 4. Severity Assessment

**High**

Stored XSS is considered more serious in this assessment because the content persists in the application and may execute for multiple users without requiring each victim to open a specially crafted external link.

The potential impact depends on the affected page, users who can access it, and the privileges available within the application.

### 5. Remediation

1. Encode all user-generated content before rendering it in HTML.
2. Use secure templating engines with automatic output escaping.
3. Sanitize HTML content using a reputable allowlist-based sanitization library when HTML is intentionally permitted.
4. Validate submitted content on the server side.
5. Avoid unsafe DOM manipulation methods.
6. Implement a restrictive Content Security Policy.
7. Review comment, review, profile, event description, and other user-generated content features.
8. Conduct regular XSS testing on stored content and rendering functionality.

---

## 6. Overall XSS Recommendation

Mehfil Event Planners should prioritize fixing Stored XSS because submitted content can persist and potentially affect multiple users. Reflected XSS should also be corrected by ensuring that all user-controlled input is safely encoded before it is displayed.

Both vulnerabilities should be addressed using secure output handling, appropriate input validation, and secure coding practices. Content Security Policy should be implemented as a defense-in-depth measure rather than as a replacement for proper output encoding.
