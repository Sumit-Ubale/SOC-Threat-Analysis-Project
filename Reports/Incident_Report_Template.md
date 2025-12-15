# 🚨 Security Incident Report

---

## 🆔 Incident Information
- **Incident ID:** SOC-IR-001  
- **Date & Time:** 15 December 2025  
- **Reported By:** SOC Monitoring / Manual Analysis  
- **Analyst Name:** Sumit Ubale  
- **Severity Level:** Low  
- **Incident Status:** Closed  

---

## 🧩 Incident Classification
- **Incident Type:**  
  - Malware Test File  
  - Phishing URL  
  - Suspicious Executable (False Positive)

- **Attack Category:**  
  - Malware Simulation  
  - Social Engineering  
  - Masquerading

---

## 📝 Incident Description
During routine SOC testing and threat-hunting activities, multiple suspicious
artifacts were identified, including a known antivirus test file (EICAR),
a phishing web page URL, and a suspicious executable file with misleading
extension. These artifacts were analyzed to validate SOC detection,
triage, and incident response workflows.

---

## 📂 Affected Assets
- **Endpoints:** Test Virtual Machines (Windows 10 Sandbox)
- **Users Impacted:** None
- **Production Systems:** Not affected

---

## 🔍 Investigation Summary

### Case 1: EICAR Test File
- File triggered multiple antivirus detections
- Confirmed as non-destructive test signature
- No malicious behavior observed

### Case 2: Phishing URL
- URL designed to mimic a legitimate login page
- Detected by VirusTotal, URLScan, and Hybrid Analysis
- Classified as phishing / social engineering attack

### Case 3: Suspicious Executable
- File used `.exe` extension but contained plain text
- No execution or malicious activity observed
- Classified as false positive / masquerading attempt

---

## 🛠️ Tools Used
- VirusTotal  
- Hybrid Analysis  
- ANY.RUN  
- URLScan.io  
- AlienVault OTX  

---

## 🧠 Indicators of Compromise (IOCs)

### File Hashes
- **SHA-256:**  
  - `8b3f191819931d1f2cef7289239b5f77c00b079847b9c2636e56854d1e5eff71`
  - `22692771e5160a5d0b0a12a509e21eca8de844c41c9ad3ec202153913fd0920`

### URLs
- `https://testsafebrowsing.appspot.com/s/phishing.html`

---

## 🧭 MITRE ATT&CK Mapping
- **T1204 – User Execution**
- **T1566 – Phishing**
- **T1036 – Masquerading**

---

## ⚖️ Impact Assessment
- **Data Loss:** None  
- **System Compromise:** None  
- **Business Impact:** None  
- **Risk Level:** Low  

---

## ✅ Final Verdict
- **Case 1:** Malicious (Test File – Non-Destructive)  
- **Case 2:** Malicious (Phishing URL)  
- **Case 3:** Benign (False Positive)

---

## 🛡️ Response & Mitigation
- No containment required (test environment)
- Detection rules validated successfully
- SOC alert triage process verified
- Incident documented for training purposes

---

## 📈 Lessons Learned
- Multi-tool correlation reduces false positives
- File extension alone is insufficient for verdict
- Sandbox execution is critical for executable analysis
- IOC enrichment improves detection accuracy

---

## 📌 Recommendations
- Continue regular SOC simulation exercises
- Enhance phishing awareness training
- Implement stricter file-type validation
- Automate IOC ingestion via threat intelligence feeds

---

## 🏁 Incident Closure
This incident was a controlled SOC simulation exercise.
No real threat was identified, and all findings were documented
successfully.

**Incident Status:** ✅ Closed  
**Reviewed & Approved By:** SOC Team  
