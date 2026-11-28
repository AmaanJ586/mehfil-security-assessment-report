# Secure Coding Checklist

## Mehfil Event Planners

**Purpose:** Security checklist for developers building and maintaining the event booking web application.

---

# 1. Input Validation

- [ ] Validate all user-supplied input on the server side.
- [ ] Define expected data types, formats, lengths, and ranges.
- [ ] Use allowlists where possible.
- [ ] Reject unexpected or malformed input.
- [ ] Do not trust client-side validation alone.
- [ ] Validate form fields, query parameters, headers, and API requests.
- [ ] Apply appropriate input validation to search, comments, booking forms, and event details.

# 2. SQL Injection Prevention

- [ ] Use parameterized queries or prepared statements.
- [ ] Never concatenate user input directly into SQL queries.
- [ ] Avoid dynamically constructing SQL statements from untrusted input.
- [ ] Validate database input according to expected data types and formats.
- [ ] Use database accounts with minimum required privileges.
- [ ] Avoid exposing database errors to users.
- [ ] Review database-driven search, filtering, login, and booking functionality.
- [ ] Test database queries for SQL Injection vulnerabilities.

# 3. Cross-Site Scripting (XSS) Prevention

- [ ] Encode output according to its HTML, JavaScript, URL, or other context.
- [ ] Use templates with automatic output escaping.
- [ ] Never insert untrusted content directly into HTML.
- [ ] Avoid unsafe DOM manipulation methods.
- [ ] Sanitize HTML using reputable allowlist-based libraries when HTML is permitted.
- [ ] Validate search fields, comments, event descriptions, and profile content.
- [ ] Implement a restrictive Content Security Policy (CSP).
- [ ] Test both Reflected and Stored XSS vulnerabilities.

# 4. Authentication and Password Security

- [ ] Use secure password hashing algorithms such as Argon2id or bcrypt.
- [ ] Never store plaintext passwords.
- [ ] Enforce appropriate password policies.
- [ ] Implement multi-factor authentication where appropriate.
- [ ] Protect login functionality against brute-force attempts.
- [ ] Use secure password reset procedures.
- [ ] Avoid revealing whether a username or email exists during authentication.

# 5. Session Management

- [ ] Use secure session identifiers.
- [ ] Enable Secure and HttpOnly cookie attributes.
- [ ] Configure appropriate SameSite cookie attributes.
- [ ] Regenerate session IDs after authentication.
- [ ] Expire inactive sessions.
- [ ] Invalidate sessions during logout.
- [ ] Avoid storing sensitive information in client-side session data.

# 6. Access Control

- [ ] Enforce authorization checks on the server side.
- [ ] Verify users can access only their own bookings and information.
- [ ] Restrict administrative functionality to authorized users.
- [ ] Apply least-privilege permissions.
- [ ] Prevent unauthorized access to sensitive records.
- [ ] Do not rely on hidden buttons or client-side restrictions for access control.

# 7. Data Protection

- [ ] Use HTTPS for all application communications.
- [ ] Protect sensitive customer and booking information.
- [ ] Encrypt sensitive data where appropriate.
- [ ] Avoid logging passwords, session tokens, or confidential information.
- [ ] Limit the amount of personal data collected.
- [ ] Apply appropriate data retention and deletion policies.

# 8. Error Handling and Logging

- [ ] Do not expose stack traces or internal system details to users.
- [ ] Use generic error messages for unexpected failures.
- [ ] Log security-related events.
- [ ] Protect logs from unauthorized access.
- [ ] Avoid logging sensitive data.
- [ ] Monitor repeated authentication failures and suspicious activity.

# 9. Security Configuration

- [ ] Configure security-related HTTP headers.
- [ ] Implement Content Security Policy where appropriate.
- [ ] Disable unnecessary services and features.
- [ ] Remove debug mode from production environments.
- [ ] Store secrets securely using environment variables or a secrets manager.
- [ ] Review configuration before production deployment.

# 10. Testing and Maintenance

- [ ] Perform regular security assessments.
- [ ] Test for SQL Injection and XSS.
- [ ] Review source code for unsafe input and output handling.
- [ ] Keep frameworks, libraries, and dependencies updated.
- [ ] Review security issues before deploying new features.
- [ ] Retest vulnerabilities after remediation.
- [ ] Maintain documentation of findings and fixes.

---

# Developer Security Reminder

Never trust user-controlled input.

Validate input, use parameterized database queries, encode output correctly, enforce authorization, and test security before deploying changes.

**Security is everyone's responsibility.**
