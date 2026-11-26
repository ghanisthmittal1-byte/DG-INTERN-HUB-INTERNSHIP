# Week 6 – VAPT Findings

## Overview

This folder contains the documented findings identified during the Week 6 Web Security and VAPT assessment.

Testing was performed against the intentionally vulnerable DVWA application in the authorized laboratory environment.

The findings were validated manually using controlled test inputs. OWASP ZAP was also used for automated web application scanning.

---

## Manual Findings

| ID | Finding | DVWA Level | CVSS v3.1 | Severity |
|---|---|---|---:|---|
| F01 | SQL Injection | Low | 9.1 | Critical |
| F02 | Reflected XSS | Low | 6.1 | Medium |
| F03 | Stored XSS | Low | 6.1 | Medium |
| F04 | Command Injection | Low | 9.8 | Critical |
| F05 | Unrestricted File Upload | Low | 5.3 | Medium |
| F06 | Brute Force | Low | 4.8 | Medium |

---

## F01 – SQL Injection

**File:** `F01_SQL_Injection.docx`

**Payload:**

```text
1' OR '1'='1
```

**Evidence:**

- `F01_SQLi_Normal_Input.png`
- `F01_SQLi_Payload_Result.png`
- `F01_SQLi_Request_Response.png`

**CVSS:** 9.1 Critical

**Vector:**

```text
CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N
```

---

## F02 – Reflected XSS

**File:** `F02_XSS_Reflected.docx`

**Payload:**

```html
<script>alert('XSS')</script>
```

**Evidence:**

- `F02_XSS_Reflected_Normal.png`
- `F02_XSS_Reflected_Payload.png`
- `F02_XSS_Reflected_Request.png`
- `F02_XSS_Reflected_Response.png`

**CVSS:** 6.1 Medium

**Vector:**

```text
CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N
```

---

## F03 – Stored XSS

**File:** `F03_XSS_Stored.docx`

**Payload:**

```html
<script>alert(1)</script>
```

The payload was entered into the Message field because the Name field had a character limit.

**Evidence:**

- `F03_XSS_Stored_Input.png`
- `F03_XSS_Stored_Alert.png`
- `F03_XSS_Stored_Request.png`
- `F03_XSS_Stored_Response.png`

**CVSS:** 6.1 Medium

**Vector:**

```text
CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N
```

---

## F04 – Command Injection

**File:** `F04_Command_Injection.docx`

**Payload:**

```text
127.0.0.1; whoami
```

**Evidence:**

- `F04_Command_Injection_Normal.png`
- `F04_Command_Injection_Payload.png`
- `F04_Command_Injection_Request.png`
- `F04_Command_Injection_Response.png`

**CVSS:** 9.8 Critical

**Vector:**

```text
CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H
```

---

## F05 – Unrestricted File Upload

**File:** `F05_File_Upload.docx`

**Test File:**

```text
test.php
```

**File Content:**

```php
<?php echo "F05_TEST"; ?>
```

**Evidence:**

- `F05_File_Upload_Normal.png`
- `F05_File_Upload_Payload.png`
- `F05_File_Upload_Request.png`
- `F05_File_Upload_Response.png`

**CVSS:** 5.3 Medium

**Vector:**

```text
CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:N
```

### Evidence Limitation

The evidence demonstrates that the application accepted the PHP file. Server-side execution of the uploaded PHP file was not demonstrated.

Therefore, this finding is documented as **Unrestricted File Upload** and does not claim confirmed remote code execution.

---

## F06 – Brute Force

**File:** `F06_Brute_Force.docx`

**Technique:** OWASP ZAP Fuzzer

**Test Password Candidates:**

```text
wrongpassword
password
123456
admin
```

**Evidence:**

- `F06_Brute_Force_Normal.png`
- `F06_Brute_Force_Fuzzer.png`
- `F06_Brute_Force_Request.png`
- `F06_Brute_Force_Response.png`

**CVSS:** 4.8 Medium

**Vector:**

```text
CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:L/A:N
```

---

# OWASP ZAP Automated Findings

The automated OWASP ZAP scan was performed against the DVWA application.

## Z01 – Content Security Policy Header Not Set

**Severity:** Medium

**Evidence:** `F00_ZAP_CSP_Header_Not_Set.png`

A Content Security Policy can reduce the impact of some client-side attacks by restricting which resources and scripts a browser is allowed to load.

---

## Z02 – Missing Anti-clickjacking Header

**Severity:** Medium

**Evidence:** `F00_ZAP_Anti_Clickjacking_Header.png`

The application did not provide an appropriate anti-clickjacking protection header.

---

## Z03 – Cookie Without SameSite Attribute

**Severity:** Low

**Evidence:** `F00_ZAP_Cookie_SameSite.png`

The cookie did not specify a SameSite attribute, which can increase exposure to certain cross-site request scenarios.

---

## Z04 – In Page Banner Information Leak

**Severity:** Low

**Evidence:** `F00_ZAP_Banner_Information_Leak.png`

The application exposed information through a page banner.

---

## Z05 – X-Powered-By Header Information Leak

**Severity:** Low

**Evidence:** `F00_ZAP_X_Powered_By_Leak.png`

The X-Powered-By response header disclosed technology information.

---

## Z06 – Server Version Information Leak

**Severity:** Low

**Evidence:** `F00_ZAP_Server_Version_Leak.png`

The Server response header disclosed server version information.

---

## Z07 – X-Content-Type-Options Header Missing

**Severity:** Low

**Evidence:** `F00_ZAP_X_Content_Type_Options.png`

The application did not provide the recommended X-Content-Type-Options header.

---

## Z08 – Authentication Request Identified

**Severity:** Informational

**Evidence:** `F00_ZAP_Authentication_Request.png`

ZAP identified an authentication-related request during scanning.

This is informational and is not automatically a vulnerability.

---

## Z09 – Session Management Response Identified

**Severity:** Informational

**Evidence:** `F00_ZAP_Session_Management_Response.png`

ZAP identified a response related to session management.

This is informational and is not automatically a vulnerability.

---

# Scanner vs Manual Testing

OWASP ZAP identified several security-header, information-disclosure, and session-related observations.

However, the six major manual findings were not identified as equivalent confirmed vulnerabilities by the automated scan:

- SQL Injection
- Reflected XSS
- Stored XSS
- Command Injection
- Unrestricted File Upload
- Brute Force

This demonstrates why automated scanning should be combined with manual security testing.

Automated scanners may miss vulnerabilities because of:

- Authentication requirements
- Application workflow
- Dynamic parameters
- Input validation behavior
- Payload limitations
- Required user interaction
- Context-specific application logic

---

# Severity Summary

| Severity | Count |
|---|---:|
| Critical | 2 |
| High | 0 |
| Medium | 4 |
| Low | 0 |
| Informational | 0 |

The two Critical findings are:

1. F01 – SQL Injection
2. F04 – Command Injection

The four Medium findings are:

1. F02 – Reflected XSS
2. F03 – Stored XSS
3. F05 – Unrestricted File Upload
4. F06 – Brute Force

---

# Evidence Naming Convention

Evidence files use the following naming pattern:

```text
F01_<Finding>_<Evidence>.png
F02_<Finding>_<Evidence>.png
...
F06_<Finding>_<Evidence>.png
```

ZAP evidence uses:

```text
F00_ZAP_<Alert>.png
```

The screenshots should be kept in this `Findings` folder alongside their corresponding DOCX finding reports.

---

# Important Testing Restriction

All testing documented in this folder was performed against intentionally vulnerable training systems in the authorized lab environment.

The techniques and payloads must not be used against public, third-party, or unauthorized systems.

# Conclusion

The findings in this folder provide evidence of vulnerabilities identified through manual testing and observations produced by OWASP ZAP.

Each finding contains its testing method, evidence, impact, remediation recommendation, and CVSS v3.1 assessment.