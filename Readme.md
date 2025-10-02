# Vulnerability Assessment using Nessus Essentials

## Task Overview
This task involved conducting a vulnerability assessment on a local machine using **Nessus Essentials**. The objective was to identify security weaknesses, review the results, and document potential mitigations.

## Tools Used
- **Nessus Essentials (10.9.4)** – Vulnerability scanning tool by Tenable
- **Target**: Localhost (192.168.64.2)
- **Scan Type**: Basic Network Scan
- **Duration**: ~8.5 minutes

## Steps Performed
1. Installed **Nessus Essentials** on the system.
2. Configured scan target as the **local machine IP (192.168.64.2)**.
3. Selected **Basic Network Scan** and started the scan.
4. Waited for completion (~510 seconds).
5. Generated report containing vulnerabilities and informational findings.
6. Analyzed vulnerabilities for severity and impact.
7. Documented **critical/high issues** and researched **possible fixes**.
8. Collected screenshots and outputs for submission.

## Summary of Findings
- Multiple **critical and high-severity vulnerabilities** detected:
  - **Node.js** outdated versions with multiple CVEs (Remote Code Execution, DoS, Permission Model bypass).
  - **Ruby RACK and REXML** libraries vulnerable to DoS.
  - **Apache Log4j 2.x < 2.17.0** affected by recursion-based DoS.
  - **SSL Certificate cannot be trusted** (self-signed).
- Medium/Informational findings:
  - SSL/TLS cipher and protocol support.
  - Service and OS fingerprinting.
  - Software enumeration.

## Risk Assessment
- **Critical**: Node.js vulnerabilities (CVSS 9.8).
- **High**: Ruby RACK DoS, Node.js July 2025 vulnerabilities.
- **Medium**: SSL certificate trust issues, Apache Log4j DoS.
- **Informational**: Service detection, software enumeration.

## Next Steps
Refer to `mitigations.md` for proposed fixes and remediation strategies for the most critical vulnerabilities.
