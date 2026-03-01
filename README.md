# Day-64-100-Days-challenge-in-cybersecurity-
## Day 64: Brute Force Exploitation (DVWA)

### 📝 Overview
On Day 64, I practiced performing a **Brute Force Attack** on the Low security level of the **Damn Vulnerable Web Application (DVWA)**. The goal was to understand how automated tools exploit weak authentication mechanisms and lack of rate limiting.

### 🛠️ Tools Used
* **Burp Suite Professional/Community:** Used for request interception and automation.
* **DVWA (Low Security):** The target environment.
* **Custom Wordlists:** For testing common credential combinations.

### 🔍 Technical Breakdown
1.  **Interception:** Captured the `POST /login.php` request using the Burp Proxy.
2.  **Intruder Configuration:** * **Positions:** Marked the `username` and `password` parameters as payloads.
    * **Attack Type:** Used *Sniper* for single-variable testing and *Cluster Bomb* for multi-variable testing.
3.  **Analysis:** Monitored the results for a `302 Found` status code and a unique response length, indicating a successful login redirect.

### 🛡️ Lessons Learned
* **Vulnerability:** The absence of CSRF tokens and rate limiting allows for infinite automated attempts.
* **Mitigation:** * Implement **Account Lockout Policies** after $X$ failed attempts.
    * Integrate **CAPTCHA** to prevent bot-driven attacks.
    * Ensure **Rate Limiting** is active on all authentication endpoints.

> [!IMPORTANT]
> **Ethical Disclaimer:** All testing was conducted in a local, authorized lab environment. Unauthorized testing against external systems is illegal and unethical.
