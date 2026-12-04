# Hospital Web Application Penetration Testing

**Project:** Hospital Web Application Security Assessment  
**Author:** Oluwaseun Olatunji  
**Engagement Type:** Authorised Penetration Testing  
**Written Permission:** Granted  
**Focus Area:** Web Application Security | SQL Injection | Password Cracking

---

## Project Overview

This project documents a practical penetration testing engagement conducted against a hospital web application with written permission granted by the system owner.

The assessment focused on identifying vulnerabilities within the web application, exploiting weaknesses in its authentication mechanism, retrieving confidential patient laboratory reports, and recovering passwords protecting the retrieved PDF documents.

The project was completed across three milestones:

- **M1 – Initial Access**
- **M2 – Data Extraction**
- **M3 – Penetration Testing Report**

The original milestone involving employee salaries and shareholder information was not completed and is therefore excluded from this project documentation.

---

# M1 – Initial Access

## Objective

Conduct reconnaissance against the hospital web application, identify exposed entry points, investigate authentication mechanisms, and gain access to restricted patient laboratory reports.

## Methodology

1. Conducted reconnaissance against the target using Kali Linux.
2. Identified the web application's exposed entry points.
3. Examined the login portal and its authentication behaviour.
4. Identified an SQL injection vulnerability in the login mechanism.
5. Successfully exploited the vulnerability to bypass authentication.
6. Gained access to the restricted patient file area.
7. Retrieved three confidential patient PDF laboratory reports.

## Tools Used

- Kali Linux
- Reconnaissance tools
- SQL injection techniques

## Evidence and Screenshots

### 1. Reconnaissance – Kali Linux

![Reconnaissance Screenshot 1](screenshots/m1-reconnaissance-01.png)

### 2. Reconnaissance – Kali Linux

![Reconnaissance Screenshot 2](screenshots/m1-reconnaissance-02.png)

### 3. Successful Access – Patient PDF Reports

The login portal was successfully bypassed through SQL injection, providing access to the restricted patient files.

Three confidential PDF laboratory reports were retrieved.

![Retrieved Patient PDF Files](screenshots/m1-patient-pdf-files.png)

## Outcome

Successfully exploited the authentication vulnerability and retrieved three confidential patient PDF laboratory reports.

---

# M2 – Data Extraction

## Objective

Analyse and recover the passwords protecting the three retrieved patient PDF laboratory reports.

## Methodology

1. Examined the encryption and password protection applied to the retrieved PDF documents.
2. Extracted and analysed the relevant hashes.
3. Used a hash calculator to assist with hash analysis.
4. Applied password-cracking techniques to recover the document passwords.
5. Verified recovered passwords by opening the protected PDF documents.
6. Successfully accessed the protected laboratory report contents.

## Tools Used

- Password Cracker
- Hash Calculator

## Evidence and Screenshots

### 1. Patient 1 – Password Recovery

Used password-cracking techniques and hash analysis to recover the password protecting the first patient's PDF report.

![Patient 1 Password Recovery](screenshots/m2-patient1-password-cracking.png)

### 2. Patient 1 – Laboratory Report

Successfully accessed the first patient's confidential laboratory report after recovering its password.

![Patient 1 Laboratory Report](screenshots/m2-patient1-lab-report.png)

### 3. Patient 2 – Password Recovery

Applied password-cracking techniques and hash analysis to recover the password protecting the second patient's PDF report.

![Patient 2 Password Recovery](screenshots/m2-patient2-password-cracking.png)

### 4. Patient 2 – Laboratory Report

Successfully accessed the second patient's laboratory report after recovering its password.

![Patient 2 Laboratory Report](screenshots/m2-patient2-lab-report.png)

## Outcome

Successfully recovered the passwords protecting the retrieved PDF documents and gained access to their confidential laboratory report contents.

The screenshots above provide evidence of password recovery and document access for two of the retrieved reports.

---

# M3 – Penetration Testing Report

## 1. Executive Summary

A penetration testing assessment was conducted against the hospital web application to identify security weaknesses that could expose confidential patient information.

The assessment identified significant weaknesses in the application's authentication mechanism and document access security.

SQL injection was successfully exploited to bypass the login portal and gain access to restricted patient laboratory reports. Three confidential PDF documents were retrieved. Password-cracking techniques and hash analysis were subsequently used to recover document passwords and access protected laboratory report contents.

These findings demonstrate the potential impact of inadequate input validation, weak authentication controls, and insufficient protection of sensitive documents.

**Overall Risk:** High, based on the demonstrated unauthorised access to confidential patient information.

## 2. Scope and Methodology

### Scope

The assessment covered the authorised hospital web application and its patient document access functionality.

### Methodology

The following activities were performed:

- Reconnaissance and information gathering.
- Identification of exposed application entry points.
- Authentication mechanism analysis.
- SQL injection testing and exploitation.
- Restricted patient file access.
- Retrieval of confidential PDF documents.
- PDF password and hash analysis.
- Password recovery and document verification.
- Documentation of findings and remediation recommendations.

### Tools Used

- Kali Linux
- Reconnaissance tools
- SQL injection techniques
- Password Cracker
- Hash Calculator

### Authorisation

Written permission was granted for the penetration testing engagement.

## 3. Findings and Proof of Exploitation

### Findings Summary

| No. | Vulnerability | Location | Risk |
|---|---|---|---|
| 1 | SQL injection authentication bypass | Login portal | Critical |
| 2 | Confidential patient PDFs accessible after login bypass | Patient reports area | High |
| 3 | Weak PDF passwords susceptible to password cracking | Patient PDF documents | High |

### Finding 1 – SQL Injection Authentication Bypass

**Risk Rating: Critical**

**Description:**

The login portal contained an SQL injection vulnerability that allowed authentication to be bypassed.

**Impact:**

An attacker could exploit the vulnerability to gain unauthorised access to restricted areas of the application and potentially access confidential patient information.

**Evidence:**

Refer to the M1 reconnaissance and patient PDF retrieval screenshots.

### Finding 2 – Unauthorised Access to Confidential Patient Reports

**Risk Rating: High**

**Description:**

Following the successful authentication bypass, three confidential patient PDF laboratory reports were accessible within the restricted patient file area.

**Impact:**

Unauthorised individuals could access sensitive patient documents, resulting in a potential breach of confidentiality and privacy.

**Evidence:**

Refer to the M1 patient PDF retrieval screenshot.

### Finding 3 – Weak PDF Password Protection

**Risk Rating: High**

**Description:**

The retrieved PDF documents were protected by passwords that could be recovered using password-cracking techniques and hash analysis.

**Impact:**

Weak document passwords could allow unauthorised individuals to access confidential patient laboratory reports.

**Evidence:**

Refer to the M2 password recovery and laboratory report screenshots.

## 4. Risk Rating

| Vulnerability | Risk Rating | Justification |
|---|---|---|
| SQL injection authentication bypass | Critical | Enabled unauthorised access to restricted application resources. |
| Confidential PDF exposure | High | Exposed sensitive patient laboratory documents. |
| Weak PDF passwords | High | Allowed recovery of passwords protecting confidential documents. |

## 5. Recommendations and Remediation

### SQL Injection

- Implement parameterised queries and prepared statements.
- Never construct SQL queries using untrusted user input.
- Apply strict server-side input validation.
- Use secure database access controls and least-privilege permissions.

### Patient PDF Access Control

- Store confidential PDF documents outside the publicly accessible web root.
- Enforce server-side authentication and authorisation checks before serving documents.
- Ensure users can only access records they are authorised to view.
- Implement secure session management.

### PDF Password Protection

- Use strong, unique passwords for sensitive documents.
- Apply appropriate encryption to confidential PDF files.
- Avoid predictable or commonly used passwords.
- Review document protection policies regularly.

### General Security Recommendations

- Conduct regular web application vulnerability assessments.
- Implement security logging and monitoring.
- Perform periodic penetration testing.
- Review access controls protecting sensitive patient information.

---

## Project Conclusion

This engagement provided practical experience in web application penetration testing, reconnaissance, SQL injection exploitation, authentication bypass, confidential document retrieval, hash analysis, and password cracking.

The assessment demonstrated how weaknesses in authentication and document protection mechanisms can expose sensitive information.

The completed milestones provided valuable hands-on experience in identifying vulnerabilities, demonstrating their impact, and documenting actionable remediation recommendations.

---

**Author:** Oluwaseun Olatunji  
**Project:** Hospital Web Application Penetration Testing  
**Engagement Authorisation:** Written Permission Granted  
**Field:** Cybersecurity | Offensive Security | Penetration Testing

*This project was conducted for educational purposes within an authorised testing environment. These techniques must never be applied to systems without explicit written permission from their owners.*
