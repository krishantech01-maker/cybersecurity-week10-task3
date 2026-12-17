# Incident Response Plan (IRP) — Team Simulation

**Document ID:** IRP-SIM-2026-W10  
**Effective Date:** 17-12-2026  
**Author:** Krishan Kumar  
**Framework:** NIST SP 800-61 Rev. 2  

---

## 1. Objective & Scope
This plan defines the standard operating procedures for the Cyber Security Incident Response Team (CSIRT) during high-severity cyber incidents affecting corporate Windows servers, Active Directory (AD), and shared file storage.

---

## 2. Team Roles & Communication Protocol
* **Incident Commander (IR Lead):** Coordinates team actions, approves network isolation, and manages executive status updates every 30 minutes.
* **Forensics & Malware Analyst:** Captures volatile RAM images, analyzes Windows Event Logs / Prefetch / MFT artifacts, and extracts Indicators of Compromise (IoCs).
* **SOC / Network Defender:** Monitors SIEM telemetry, blocks C2 IPs/domains at perimeter firewalls, and segments internal VLANs.
* **Systems & Identity Administrator:** Disables compromised Active Directory accounts, resets KRBTGT/service credentials, and restores clean backups.
* **Out-of-Band Communication:** Team coordinates via an encrypted emergency bridge channel to avoid alerting attackers monitoring corporate chat/email.

---

## 3. Lifecycle Execution Procedures
1. **Preparation:** Verify offline immutable backup integrity, EDR agent health, and pre-staged forensic collection tools (KAPE, WinPmem).
2. **Detection & Analysis:** Triage high-severity EDR/SIEM alerts, preserve volatile memory before rebooting hosts, and map attacker lateral movement paths.
3. **Containment:**
   * *Immediate:* Isolate affected hosts via EDR network containment and block SMB (`445/tcp`) & RDP (`3389/tcp`) across workstation VLANs.
   * *Identity:* Disable compromised accounts and revoke active Kerberos tickets.
4. **Eradication:** Terminate malicious processes, remove scheduled tasks/registry persistence, and patch the initial entry vector.
5. **Recovery:** Rebuild compromised servers from clean golden images, restore verified data backups, and enforce **72-hour intensive monitoring**.
6. **Post-Incident Activity:** Conduct a blameless Lessons Learned meeting within 48 hours and update detection rules.
