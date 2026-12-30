# Hi, I'm Girish Sista

Computer Science grad (Cybersecurity concentration) from the University of Delaware, looking for
**entry-level SOC, security analyst and application security roles**. I learn by building: I run my own SOC lab on AWS,
attack it, detect it, and write up every investigation so another analyst could follow it. I also build and test my own
apps, and I scan them the way an attacker would see them.

### Education
**B.S. Computer Science, Cybersecurity Concentration**, University of Delaware (May 2026)

### Certifications
- TryHackMe Security Analyst Level 1 (SAL1)
- CompTIA Security+ (Security+)
- CompTIA Cybersecurity Analyst (CySA+)
- Microsoft Certified: Security Operations Analyst Associate (SC-200)

[LinkedIn](https://www.linkedin.com/in/girishsista) · girish.sista777@gmail.com · Open to relocation

---

## Featured work

### [AWS SOC Home Lab](https://github.com/sistalways/aws-soc-home-lab)
A Windows Server 2022 domain controller and Ubuntu hosts on AWS, monitored by Splunk, Wazuh, and LimaCharlie EDR.

- **Detection engineering:** detections across Wazuh, Splunk, and LimaCharlie EDR, including 4 MITRE ATT&CK techniques built in both Splunk (with Sigma rules) and the EDR and validated by running each attack with Atomic Red Team
- **Incident response:** a multi-stage intrusion worked end to end with NIST 800-61, from timeline to verified recovery, with the detection gaps it exposed ([IR-2026-001](https://github.com/sistalways/aws-soc-home-lab/tree/main/incident-response/IR-2026-001-multistage-intrusion))
- **Vulnerability management:** credentialed Nessus scans across two remediation rounds, 3 High to 0, prioritized with CISA KEV and EPSS
- **Hardening:** Active Directory domain controller with Group Policy lockout and logon banner

### [RecipeUpgrader](https://github.com/sistalways/RecipeUpgrader): application security
A deployed full-stack AI app ([live](https://recipeupgrader.pages.dev/)) that I threat-modeled, hardened and then scanned like an outside tester.

- **DAST:** scanned the live frontend and API with OWASP ZAP (0 failures), triaged all 9 alerts against real curl output, and fixed 3 gaps (HSTS, Permissions-Policy, API `Cache-Control: no-store`), each verified by rescan ([writeup](https://github.com/sistalways/RecipeUpgrader/tree/main/security/zap-baseline))
- **Access control:** login tokens verified against the provider's signing keys and Postgres row-level security, proven with a second test account that saw none of another user's data
- **AI security:** user text, LLM output and web content all treated as untrusted, with tests proving injected instructions never reach the system prompt
- **Dependency security:** CodeQL and Dependabot on every push, with all 21 flagged vulnerabilities fixed the day they appeared ([SECURITY.md](https://github.com/sistalways/RecipeUpgrader/blob/main/SECURITY.md))

### [Blue Team Writeups](https://github.com/sistalways/blue-team-writeups)
Investigation writeups from simulated scenarios and real malware traffic captures, each documenting the IOCs and MITRE ATT&CK mapping behind its findings.

- **Wireshark PCAP analysis:** verified a NetSupport RAT infection from a packet capture and decoded its 3-stage PowerShell and Python loader ([writeup](https://github.com/sistalways/blue-team-writeups/blob/main/wireshark-pcap-analysis/netsupport-rat-lucky-turkey/writeup.md))
- **Alert triage and threat hunting:** phishing and credential-abuse cases in Splunk, hypothesis-driven hunts
- **Intrusion analysis:** a full domain compromise reconstructed in Elastic (LSASS dump, pass-the-hash, DCSync)
- **IOC enrichment tool:** a dependency-free Python CLI that queries AbuseIPDB and VirusTotal and writes a Markdown report

### More projects
| Project | What it is |
|---|---|
| [linux-health-check](https://github.com/sistalways/linux-health-check) | Cron-scheduled Bash check that logs a timestamped WARNING when the Wazuh agent or a core service stops, or when disk, memory, or CPU crosses a threshold |
| [security-scanner](https://github.com/sistalways/security-scanner) | Python CLI that uses Google Gemini to review source code for security issues (learning project) |

---

## Tools I use

**SIEM / EDR:** Splunk (SPL), Wazuh, LimaCharlie, Microsoft Sentinel and Defender XDR (KQL), Elastic
**Detection and testing:** Sysmon, Sigma, Atomic Red Team, MITRE ATT&CK
**Network and vulnerability:** Wireshark, Zeek, Suricata, Nmap, Nessus
**Application security:** OWASP ZAP (DAST), CodeQL, Dependabot, Helmet, CSP and security headers, JWT and row-level security
**Cloud and identity:** AWS (EC2, VPC, IAM, CloudTrail, GuardDuty), Entra ID, Active Directory
**Code:** Python, PowerShell, Bash, SQL, TypeScript
