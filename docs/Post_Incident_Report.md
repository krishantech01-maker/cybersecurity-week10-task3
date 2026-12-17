# Post-Incident Response Report: Simulated Ransomware Attack

**Incident ID:** INC-2026-1217  
**Date:** 17-12-2026  
**Lead Responder:** Krishan Kumar  
**Severity:** SEV-1 (Critical)  
**Status:** Contained, Eradicated & Recovered  

---

## 1. Incident Summary
During the simulation exercise, an adversary gained initial access via an exposed external RDP service (`192.168.56.20`) using brute-forced local administrator credentials, dumped LSASS memory to harvest domain service credentials, and attempted to deploy an encryption payload (`locker_svc.exe`) across the internal file server (`192.168.56.30`) via SMB. Rapid SOC detection and coordinated team containment stopped encryption before critical database backups were impacted.

---

## 2. Chronological Incident & Response Timeline (IST)

| Time | Phase | Event & Response Details |
| :--- | :--- | :--- |
| **10:00 AM** | Initial Access | Attacker logs into Jump Host (`192.168.56.20`) via RDP from external IP `203[.]0[.]113[.]55`. |
| **10:07 AM** | Credential Access | Adversary executes `rundll32.exe comsvcs.dll, MiniDump` to dump `lsass.exe` memory. |
| **10:12 AM** | Lateral Movement | Attacker authenticates to File Server (`192.168.56.30`) over SMB and stages `locker_svc.exe` in `C:\Windows\Temp\`. |
| **10:15 AM** | Detection | SIEM correlates LSASS access + rapid file rename spike (`*.locked`); SOC triggers **SEV-1 Bridge**. |
| **10:20 AM** | Forensic Triage | Forensics Analyst captures live memory dump (`WinPmem`) and Windows Event Logs (`4624`, `4688`, `7045`) from `.20` and `.30`. |
| **10:24 AM** | Containment | EDR isolates both hosts; Network Defender blocks `203[.]0[.]113[.]55` and disables internal SMB/RDP lateral ports. |
| **10:35 AM** | Eradication | Compromised accounts disabled; `locker_svc.exe` and rogue Windows service `WinDefendSvcUpdate` purged. |
| **11:05 AM** | Recovery | Clean snapshot restored on `192.168.56.30`; external RDP disabled behind VPN + MFA; 72h SIEM watch enabled. |

---

## 3. Forensic Findings & Extracted IoCs
* **Attacker Source IP:** `203[.]0[.]113[.]55`
* **Malicious Payload:** `C:\Windows\Temp\locker_svc.exe` (SHA-256: `3a7bd3e2360a3d29eea436fcfb7e44c735d117c42d1c1835420b6b9942dd4f1b`)
* **Persistence Service Created:** `WinDefendSvcUpdate` (Windows Event ID `7045`)
* **Impact:** Only 14 non-critical test files in a staging share were encrypted and fully restored from backup with zero data loss.
