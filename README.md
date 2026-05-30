# CodeAlpha_SecureCodingReview
A security-focused code review project that identifies common vulnerabilities in application code, analyzes security risks, and provides recommendations for secure coding practices and remediation.
# 🔐 Secure Coding Review - Flask Web App

Comprehensive security audit of a Python Flask application based on the **[OWASP Top 10](ca://s?q=OWASP_Top_10_framework)**.  
Conducted using **Bandit**, **Safety**, and manual inspection.

---

## 📖 Summary
- **12 vulnerabilities** identified  
- **6 Critical**, **4 High**, **2 Medium**  
- Application **not safe for production** in current state

---

## 🚩 Critical Findings
- **[SQL Injection](ca://s?q=SQL_Injection)** – Authentication bypass, DB compromise  
- **[Command Injection](ca://s?q=Command_Injection)** – Full server takeover via `shell=True`  
- **[Insecure Deserialization](ca://s?q=Insecure_deserialization)** – Remote code execution with `pickle`  
- **[Debug Endpoint Exposure](ca://s?q=Debug_endpoint_exposure)** – Secrets & credentials leaked  
- **[Missing Admin Auth](ca://s?q=Missing_authentication_on_admin_routes)** – Unauthorized account deletion  
- **[Hardcoded Credentials](ca://s?q=Hardcoded_credentials)** – Secret key & DB password in source

---

## ⚠️ High & Medium Issues
- **[XSS](ca://s?q=Cross_Site_Scripting_XSS)** – Session hijacking  
- **[Weak Password Hashing](ca://s?q=Weak_password_hashing_MD5)** – MD5 easily cracked  
- **[Path Traversal](ca://s?q=Path_traversal_attack)** – Arbitrary file read  
- **[Open Redirect](ca://s?q=Open_redirect_attack)** – Phishing vector  
- **[Verbose Errors](ca://s?q=Verbose_error_messages)** – Information disclosure  
- **[Debug Mode](ca://s?q=Flask_debug_mode)** – Remote code execution risk

---

## 🛠️ Tools Used
- **Bandit** – Static analysis  
- **Safety** – Dependency vulnerability check  
- **OWASP ZAP** – Dynamic scanning  
- **sqlmap** – SQL injection testing  
- **Nikto** – Web server scan  

---

## ✅ Recommended Immediate Actions
1. Rotate all hardcoded credentials  
2. Replace SQL string concatenation with parameterized queries  
3. Remove `/debug` endpoint & disable Flask debug mode  
4. Add authentication/authorization decorators to admin routes  
5. Replace `pickle` with JSON for safe deserialization  
6. Remove `shell=True` from subprocess calls  

---

## 📌 Conclusion
This audit revealed **severe exploitable flaws** across multiple OWASP categories.  
Estimated remediation effort: **16–24 developer hours**.  
Follow-up penetration testing is required after fixes.

---

