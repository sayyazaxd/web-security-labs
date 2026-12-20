# DOM XSS - OWASP Juice Shop

## 1. Overview

- **Vulnerability:** DOM-based Cross-Site Scripting (DOM XSS)
- **Target:** OWASP Juice Shop
- **Environment:** Local Lab
- **URL:** http://127.0.0.1:3000
- **Status:** Challenge Solved
- **Category:** Cross-Site Scripting (XSS)

## 2. Objective

Understand how DOM-based Cross-Site Scripting occurs when an application processes untrusted input and handles it unsafely in the browser.

## 3. Observation

During testing, I investigated the search functionality of OWASP Juice Shop.

The application processed input through the search parameter in the URL.

The Juice Shop displayed a successful challenge notification:

`DOM XSS - Perform a DOM XSS attack`

## 4. Result

The DOM XSS challenge was successfully solved in the local training environment.

Evidence:
- Screenshot showing the successful challenge notification.
- Browser URL showing the search parameter.

## 5. Security Impact

DOM XSS can allow untrusted input to execute JavaScript in a victim's browser when the application handles that input unsafely.

Potential impact depends on the application's context and security controls.

## 6. Remediation

- Avoid unsafe DOM manipulation.
- Use safe DOM APIs such as `textContent`.
- Sanitize untrusted HTML when HTML rendering is required.
- Apply context-aware output encoding.
- Use Content Security Policy (CSP) as an additional security layer.

## 7. References

- OWASP Cross Site Scripting Prevention Cheat Sheet
- OWASP Juice Shop

## 8. Disclaimer

This was a controlled exercise conducted in my own local OWASP Juice Shop environment.

This is a training challenge, not a real-world vulnerability disclosure or CVE.
