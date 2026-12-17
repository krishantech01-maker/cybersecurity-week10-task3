# Lessons Learned Report — Simulation Review

**Incident ID:** INC-2026-1217  
**Date:** 17-12-2026  
**Author:** Krishan Kumar  

---

## 1. Strengths Observed During Simulation
* **Fast Mean Time to Detect (MTTD):** SIEM correlation rules detected LSASS dumping and anomalous SMB file modifications within **3 minutes** of lateral movement.
* **Disciplined Forensic Preservation:** Capturing RAM dumps *before* isolating or rebooting hosts preserved critical in-memory execution artifacts.
* **Clear Team Role Separation:** Dividing tasks across Forensics, Network Containment, and Identity Admin prevented duplicate effort under pressure.

---

## 2. Security & Process Gaps Identified
1. **Direct Internet Exposure of RDP (`3389/tcp`):** Leaving RDP reachable without a VPN gateway or Multi-Factor Authentication (MFA) enabled the initial brute-force foothold.
2. **Unrestricted Workstation-to-Server SMB:** Lateral movement succeeded because host firewalls permitted SMB connections from non-administrative jump hosts.
3. **Lack of LSASS Protection:** `lsass.exe` was not running as a Protected Process Light (`RunAsPPL`), allowing `comsvcs.dll` memory dumping.

---

## 3. Actionable Improvements

| Priority | Action Item | Owner | Target SLA |
| :--- | :--- | :--- | :--- |
| **Critical** | Close external port `3389/tcp` on all firewalls; require **VPN + Phishing-Resistant MFA** for remote access. | Network & IAM Teams | Immediate (24 Hours) |
| **High** | Enable **LSASS RunAsPPL** and Microsoft Defender Credential Guard across all Windows servers. | Systems Admin | Within 3 Days |
| **High** | Enforce Windows Defender **Attack Surface Reduction (ASR)** rules to block credential stealing from LSASS. | Endpoint Security | Within 5 Days |
| **Medium** | Implement strict host-based firewall micro-segmentation restricting internal SMB/WinRM traffic. | Network Security | Within 14 Days |
