# Week 7 – Burp Suite Web Application Security Testing

**Program:** DG Interns HUB  
**Week:** 7  
**Topic:** Burp Suite – Web Application Testing and VAPT  
**Prepared by:** Ghanisth Mittal

## 1. Overview

This week focused on learning and using Burp Suite Community Edition for web application security testing. Practical exercises included intercepting HTTP requests, analysing application traffic, mapping endpoints, testing vulnerabilities and discovering directories using ffuf.

The practical testing was performed on locally hosted training applications, including OWASP Juice Shop and DVWA.

## 2. Objectives

- Understand the working of Burp Suite and its major modules.
- Configure the Burp Proxy and browser interception.
- Analyse HTTP requests, responses, headers, cookies and parameters.
- Perform application reconnaissance and endpoint mapping.
- Practise vulnerability testing using Repeater and Intruder.
- Discover directories and hidden endpoints using ffuf and SecLists.
- Prepare a VAPT report with evidence, impact and remediation.

## 3. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Burp Suite Community Edition | Web application traffic interception and testing |
| OWASP Juice Shop | Web application security testing |
| DVWA | Vulnerability testing in a controlled environment |
| ffuf | Directory and endpoint discovery |
| SecLists | Wordlists for discovery |
| Kali Linux | Security testing environment |
| Web Browser | Accessing and testing applications |

## 4. Tasks Completed

1. Installed and configured Burp Suite Community Edition.
2. Configured the Burp Proxy listener at `127.0.0.1:8080`.
3. Intercepted DVWA login traffic and examined HTTP History.
4. Performed reconnaissance and mapped OWASP Juice Shop endpoints.
5. Identified HTTP parameters, cookies and response headers.
6. Tested SQL Injection in OWASP Juice Shop using Burp Repeater.
7. Tested Reflected XSS in DVWA.
8. Tested Broken Access Control in DVWA.
9. Performed an Intruder Sniper attack using multiple ID payloads.
10. Performed directory discovery on DVWA and Juice Shop using ffuf and SecLists.
11. Captured screenshots of practical activities.
12. Prepared the VAPT report in PDF and editable Word formats.
13. Created the Week 7 PowerPoint presentation.

## 5. Vulnerabilities Tested

### F-01: SQL Injection
- **Target:** OWASP Juice Shop
- **Endpoint:** `/rest/products/search`
- **Parameter:** `q`
- **Testing tool:** Burp Repeater
- **Observation:** The SQL injection test returned a significantly larger product response than the normal search request.

### F-02: Reflected Cross-Site Scripting (XSS)
- **Target:** DVWA
- **Endpoint:** `/vulnerabilities/xss_r/`
- **Parameter:** `name`
- **Testing tool:** Burp Repeater and Browser
- **Observation:** The supplied script was reflected in the response and executed in the browser.

### F-03: Broken Access Control
- **Target:** DVWA
- **Endpoint:** `/vulnerabilities/authbypass/change_user_details.php`
- **Testing tool:** Burp Repeater and Intruder
- **Observation:** The application accepted a request that modified the administrator's user record by changing the supplied user ID. The original record was restored after testing.

## 6. Directory Discovery

Directory discovery was performed using ffuf with the SecLists `common.txt` wordlist.

**DVWA command:**

```bash
ffuf -u http://127.0.0.1:4280/FUZZ \
-w /usr/share/seclists/Discovery/Web-Content/common.txt \
-mc 200,301,302,403
```

**OWASP Juice Shop command:**

```bash
ffuf -u http://127.0.0.1:3000/FUZZ \
-w /usr/share/seclists/Discovery/Web-Content/common.txt \
-mc 200,301,302,403
```

The results were reviewed for possible directories and endpoints. Some Juice Shop responses had identical response sizes, so these results require further validation before being treated as confirmed accessible resources.

## 7. Evidence and Screenshots

Practical evidence is included in the `Findings/Burp Screenshots/` folder.

The screenshots cover:

- Burp Proxy listener configuration.
- DVWA login interception.
- Burp HTTP History.
- Juice Shop Site Map.
- SQL Injection normal and test responses.
- DVWA Reflected XSS testing.
- Intruder attack results.
- DVWA and Juice Shop ffuf scans.

## 8. Deliverables

- **VAPT Report:** `Week_7_Burp_Suite_VAPT_Report.pdf`
- **Editable Report:** `Week_7_Burp_Suite_VAPT_Report.docx`
- **Presentation:** `Week_7_Burp_Suite_VAPT_Presentation.pptx`

These deliverables document the testing process, observations, findings, screenshots and security recommendations.

## 9. Learning Outcomes

This week's work improved my understanding of how web applications communicate through HTTP requests and responses. I learned how Burp Suite can be used to intercept and modify requests, analyse application behaviour and test security weaknesses.

I also gained practical experience with Repeater, Intruder, Site Map and ffuf. The exercises helped me understand why server-side input validation and proper authorization checks are important for web application security.

## 10. Testing Disclaimer

All practical security testing was conducted on locally hosted training applications intended for educational purposes. Testing was limited to authorized environments and was performed as part of cybersecurity learning activities.