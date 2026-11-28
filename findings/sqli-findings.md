# SQL Injection (SQLi) Findings

## Finding 1: SQL Injection in Category Filter

**Severity:** Medium  
**Vulnerability Type:** SQL Injection (SQLi)  
**Affected Endpoint:** `/filter`  
**Affected Parameter:** `category`  
**Test Environment:** PortSwigger Web Security Academy  

### 1. Description

The application was found to be vulnerable to SQL Injection through the `category` parameter of the product filtering functionality.

The application did not properly handle user input before using it in a database query. By modifying the category parameter, it was possible to interfere with the intended filtering logic and retrieve products outside the selected category.

### 2. Testing and Evidence

During testing, the normal category filter was intercepted and modified using Burp Suite.

The modified request caused the application to return products from multiple categories instead of restricting results to the selected category.

The test successfully demonstrated that the application's filtering logic could be bypassed.

### Evidence

The following screenshots document the SQL Injection assessment:

**1. Lab Overview and Completion**

![SQLi Lab Description](../screenshots/sqli/lab-description.png)

![SQLi Lab Solved](../screenshots/sqli/lab-solved.png)

**2. Baseline Testing**

![Baseline Page](../screenshots/sqli/baseline-page.png)

![Baseline Request](../screenshots/sqli/baseline-request.png)

![Normal Response](../screenshots/sqli/normal-response.png)

**3. Vulnerability Validation**

![Repeater Request](../screenshots/sqli/repeater-request.png)

![SQL Injection Evidence](../screenshots/sqli/sql-injection-evidence.png)


### 3. Impact

An attacker exploiting this vulnerability could potentially bypass application filtering restrictions and access information that should not be returned by the intended query.

Depending on the database structure, query permissions, and the vulnerable code, SQL Injection may also lead to unauthorized disclosure of sensitive information or other database manipulation.

The testing confirmed category-filter bypass and retrieval of additional products. More extensive database access or modification was not demonstrated during this assessment.

### 4. Severity Assessment

**Medium**

The vulnerability allows users to manipulate the application's database query logic and bypass intended filtering restrictions.

The severity could increase to High if the vulnerability exposes sensitive customer information, booking records, payment-related data, or permits unauthorized database modifications.

### 5. Remediation

The following measures are recommended:

1. Use parameterized queries or prepared statements for all database operations.
2. Never construct SQL queries by directly concatenating user input.
3. Validate input against expected values and data types.
4. Apply the principle of least privilege to database accounts.
5. Avoid exposing detailed database errors to users.
6. Conduct security testing on all database-driven filters and search functions.
7. Use secure coding practices and keep database libraries and frameworks updated.

### 6. Recommendation

Mehfil Event Planners should ensure that all database queries in its event booking application use parameterized statements. Input validation should be implemented as an additional security layer, and database permissions should be restricted to only the operations required by the application.
