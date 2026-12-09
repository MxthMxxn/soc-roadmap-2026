# SOC Alert Triage Log

## Alert #1
**Date:**  5-13-2024 09:22:00 
**Alert Title:**  SOC282 - Phishing Alert - Deceptive Mail Detected
**Severity:** Medium  
**Source IP:** XX.XXX.XXX.XXX (External)  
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
**Date:**  3-21-2021 12:26:57
**Alert Title:**  SOC140 - Phishing Mail Detected - Suspicious Task Scheduler
**Severity:** Medium  
**Source IP:**  XXX.XXX.XXX.XXX (External)  
**Target:** user@company.io  

**Hypothesis:** External attacker attempting to gain access through malicious attachment 

**Evidence:**
- Malicious attachment
- Email puts pressure to open attachment
- SIEM blocked email

**Classification:** True Positive - Malicious  
**Action Taken:** Deleted email
**Time to Triage:** 20 minutes

---

## Alert #3
**Date:**  3-22-2021 21:23:12
**Alert Title:**  SOC141 - Phishing URL Detected
**Severity:** High 
**Destination Address** XX.XXX.XXX.X
**Target:** user@company.io

**Hypothesis:** External Attacker is using malicious URL

**Evidence:**
- Malicious URL (Malicious score: 100%)

**Classification:** True Positive - Malicious  
**Action Taken:** Host contained
**Time to Triage:** 20 minutes

---

## Alert #4
**Date:** 2-2-2021 04:24:09
**Alert Title:** SOC120 - Phishing Mail Detected - Internal to Internal
**Severity:** Medium  
**Source IP:** XXX.XX.XX.X (Internal)
**Source Address:** user@company.io (Internal)
**Target Address:** user@company.io (Internal)

**Hypothesis:** False positive; no suspicious activity

**Evidence:**
- No suspicious activity in email
- Both internal addresses

**Classification:** False Positive
**Action Taken:** Closed alert
**Time to Triage:** 6 minutes

---

## Alert #5
**Date:** 1-31-2021 15:48:30
**Alert Title:** SOC114 - Malicious Attachment Detected - Phishing Alert
**Severity:** High  
**Source IP:** XXX.XX.XX.X (Internal)
**Device Action:** Allowed
**Source Address:** user@email.ca (External)
**Target Address:** user@company.io (Internal)

**Hypothesis:** Phishing email disguised as invoice

**Evidence:**
- Invoice sent to business email
- File hash marked as malicious
- Email not opened

**Classification:** True Positive
**Action Taken:** 
**Time to Triage:** 23 minutes

---

## Alert #6
**Date:** 2-28-2022 04:12:45
**Alert Title:** SOC168 - Whoami Command Detected in Request Body
**Severity:** High  
**Source IP:** XX.XXX.XXX.XX (External)
**Device Action:** Allowed


**Hypothesis:** Command Injection through POST parameters on our website

**Evidence:**
- Alert trigger by Request Body Containing the whoami string
- Requested URL "`https://XXX.XX.XX.XX/video/`"
- POST parameters include "cat /etc/passwd" and "cat /etc/shadow"

**Classification:** True Positive
**Action Taken:** Contained host device, performed tier 2 escalation
**Time to Triage:** 30 minutes

---

## Alert #7
**Date:** 1-03-2022 10:10:41
**Alert Title:** SOC170 - Passwd Found in Requested URL - Possible LFI Attack
**Severity:** High  
**Source IP:** XXX.XX.XX.XXX (External)
**Device Action:** Allowed


**Hypothesis:** Failed Local File Inclusion through GET parameters on our website

**Evidence:**
- Requested URL "`https://XXX.XX.XX.XX/?file=../../../../etc/passwd`"
- HTTP Response Status: 500
- No evidence of malicious code in server terminal history


**Classification:** True Positive
**Action Taken:** No action taken
**Time to Triage:** 10 minutes

---

## Alert #8
**Date:** 2-28-2022 22:48:05
**Alert Title:** SOC169 - Possible IDOR Attack Detected
**Severity:** Medium  
**Source IP:** XXX.XXX.XXX.XXX (External)
**Device Action:** Allowed


**Hypothesis:** Successful IDOR attack on website

**Evidence:**
- Alert triggered by consecutive requests to the same page
- URL contains "/get_user_info/"
- Multiple POST IDOR attempts "user_id=2 through 5"
- All attempts successful (HTTP Status: 200; Different HTTP response sizes for each attempt)

**Classification:** True Positive
**Action Taken:** Contained compromised device, escalated to tier 2
**Time to Triage:** 9 minutes

---

## Alert #9
**Date:** 2-25-2022 11:34:32
**Alert Title:** SOC165 - Possible SQL Injection Payload Detected
**Severity:** High  
**Source IP:** XXX.XX.XXX.XX (External)
**Device Action:** Allowed


**Hypothesis:** Failed SQL Injection through website

**Evidence:**
- Requested URL Contains OR 1 = 1
- HTTP response status: 500

**Classification:** True Positive
**Action Taken:** No action taken
**Time to Triage:** 5 minutes

---

## Alert #10
**Date:** 2-26-2022 18:56:46
**Alert Title:** SOC166 - Javascript Code Detected in Requested URL
**Severity:** Medium  
**Source IP:** XXX.XX.XX.XX (External)
**Device Action:** Allowed


**Hypothesis:** XSS test using Javascript in URL

**Evidence:**
- Alert triggered by Javascript code detected in URL
- Multiple URL requests containing Javascript code
- Only used "script" and "alert"
- Stopped after multiple 302 HTTP statuses

**Classification:** True Positive
**Action Taken:** No action taken
**Time to Triage:** 12 minutes

---

## Alert #11
**Date:** 2-27-2022 00:36:04
**Alert Title:** SOC167 - LS Command Detected in Requested URL
**Severity:** High  
**Source IP:** XXX.XX.XX.XX (Internal)
**Device Action:** Allowed


**Hypothesis:** False Postive triggered by internal device using URL with LS ("skills") 

**Evidence:**
- Alert triggered URL containing LS
- No suspicious traffic

**Classification:** False Positive
**Action Taken:** No action taken
**Time to Triage:** 6 minutes
