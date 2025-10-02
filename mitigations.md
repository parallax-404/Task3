# Step 6 & Step 7 – Fixes and Documentation

## Step 6: Research Fixes/Mitigations

### 1. Node.js Vulnerabilities (Critical/High)
- **Issue**: Multiple CVEs affecting Node.js < 20.19.4.
- **Fix**: Upgrade Node.js to **latest stable LTS (>= 20.19.4)**.
- **Mitigation**: Until upgrade, restrict external access to Node.js services and enable application-level rate limiting.

### 2. Ruby RACK DoS (High)
- **Issue**: DoS due to crafted HTTP requests.
- **Fix**: Update Rack to **2.2.14+ or 3.0.16+**.
- **Mitigation**: Use reverse proxies (NGINX/Apache) with request throttling.

### 3. Apache Log4j < 2.17.0 DoS (Medium)
- **Issue**: Recursive lookups cause application crash.
- **Fix**: Upgrade Log4j to **>= 2.17.0**.
- **Mitigation**: If upgrade not possible, remove `Context Lookup` from configuration.

### 4. SSL Certificate Cannot Be Trusted (Medium)
- **Issue**: Self-signed certificate in use.
- **Fix**: Replace with certificate from a trusted CA (e.g., Let’s Encrypt).
- **Mitigation**: For lab/internal use, add the certificate to trusted store.

---

## Step 7: Documenting Critical Vulnerabilities

### Critical
1. **Node.js Multiple Vulnerabilities**
   - CVEs: CVE-2024-21892, CVE-2024-22019, CVE-2023-46809, CVE-2024-22017
   - Risk: Remote Code Execution, DoS, Privilege Escalation
   - Fix: Upgrade Node.js to latest secure version.

### High
2. **Ruby RACK < 2.2.14 DoS**
   - CVE: CVE-2025-46727
   - Risk: Remote attacker can exhaust memory/CPU → DoS
   - Fix: Upgrade to Rack 2.2.14+.

3. **Node.js July 2025 Release Vulnerabilities**
   - CVEs: CVE-2025-27209, CVE-2025-27210
   - Risk: HashDoS & path.join issues
   - Fix: Upgrade Node.js >= 20.19.4.

### Medium
4. **Apache Log4j < 2.17.0 DoS**
   - CVE: CVE-2021-45105
   - Risk: Crash due to recursive lookups
   - Fix: Upgrade to 2.17.0+.

5. **SSL Certificate Cannot Be Trusted**
   - Risk: Man-in-the-Middle (MITM) attacks possible
   - Fix: Use valid CA-signed SSL certificate.

---

## Conclusion
The system has several outdated components with known **critical vulnerabilities**. The highest priority is **upgrading Node.js**, followed by **patching Ruby Rack/REXML** and **updating Log4j**. SSL certificate replacement is required for secure communications.
