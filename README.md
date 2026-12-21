# 🔓 Cryptographic Failures: Unsalted MD5 Password Hashes

PoC for extracting user password hashes via UNION-based SQL injection and instant offline recovery using Hashcat due to unsalted MD5 storage.

## 🎯 Vulnerability Details

* **Target Application:** OWASP Juice Shop
* **Vulnerability Type:** Use of a Broken or Risky Cryptographic Algorithm / SQL Injection
* **Severity:** 🟠 high
* **CWE:** [CWE-916](https://cwe.mitre.org/data/definitions/916.html), [CWE-759](https://cwe.mitre.org/data/definitions/759.html), [CWE-89](https://cwe.mitre.org/data/definitions/89.html)
* **OWASP Top 10:** A04:2025 – Cryptographic Failures / A05:2025 – Injection

## 📝 Description

The application stores user passwords as unsalted MD5 hashes (32 hex characters). MD5 is a fast hash function unsuitable for password storage. Combined with a UNION-based SQL injection in the product search endpoint (`GET /rest/products/search`), an attacker can dump the `Users` table and instantly recover weak passwords offline.
