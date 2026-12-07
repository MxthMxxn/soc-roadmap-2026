# SOC Alert Triage Log

## Alert #1
**Date:**  May 13 2024 09:22:00 
**Alert Title:**  SOC282 - Phishing Alert - Deceptive Mail Detected
**Severity:** Medium  
**Source IP:** 37.120.233.226 (External)  
**Target:** user@company.io  

**Hypothesis:** External attacker attempting command and control  

**Evidence:**
- Malicious file attached to email
- Executable communicating with external IP address
- Suspicious commands

**Classification:** True Positive - Malicious  
**Action Taken:** Deleted email, quarantined host device
**Time to Triage:** 30 minutes 

---

## Alert #2
**Date:**  March 21 2021 12:26:57
**Alert Title:**  SOC140 - Phishing Mail Detected - Suspicious Task Scheduler
**Severity:** Medium  
**Source IP:**  189.162.189.159 (External)  
**Target:** user@company.io  

**Hypothesis:** External attacker attempting to gain access through malicious attachment 

**Evidence:**
- Malicious attachment
- Email puts pressure to open attachment
- SIEM blocked email

**Classification:** True Positive - Malicious  
**Action Taken:** Deleted email
**Time to Triage:** 15 minutes

---
