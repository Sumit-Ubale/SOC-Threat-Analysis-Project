## 🧪 Case 3: Suspicious Executable File Analysis

### 📌 Incident Summary
A suspicious executable file with `.exe` extension was submitted for SOC
analysis. The objective was to determine whether the file exhibits malicious
behavior or attempts to masquerade as a legitimate executable.

---

### 📥 Input Details
- **File Name:** eicar_com.exe  
- **File Type:** Executable (Masqueraded Text File)  
- **File Size:** 15 Bytes  
- **SHA-256 Hash:**  
  `22692771e5160a5d0b0a12a509e21eca8de844c41c9ad3ec202153913fd0920`
- **Source:** Manual upload for SOC testing

---

### 🛠️ Tools Used
- VirusTotal  
- Hybrid Analysis  
- ANY.RUN  
- AlienVault OTX  

---

### 🔍 Analysis Performed

#### VirusTotal Results
- **Detection Ratio:** 0 / 62 vendors  
- File classified as **Undetected**
- File identified as text-based content despite `.exe` extension

#### Hybrid Analysis Results
- **Threat Score:** No specific threat  
- **AV Detection:** Clean  
- No malicious indicators observed  
- Static analysis confirms non-executable behavior

#### ANY.RUN Results
- File opened using **Notepad**
- No child processes spawned
- No registry modifications
- No persistence mechanisms
- No suspicious network activity observed

#### AlienVault OTX Results
- IOC Pulse created using file hashes
- Classified as **EICAR Test / Benign Sample**
- No known threat campaigns associated

---

### 🔎 Key Findings
- File uses misleading `.exe` extension
- Actual content is a **plain text EICAR test string**
- No execution logic present
- No malicious payload or behavior detected
- Demonstrates a **false positive / masquerading scenario**

---

### 🧭 MITRE ATT&CK Mapping
- **T1036 – Masquerading**

---

### ✅ Final Verdict
**Benign (Test File / False Positive)**  
> The file is non-malicious and intended only for antivirus and SOC testing.

---

### 🚦 Severity
**Low**

---

### 🛡️ SOC Response & Action
- File flagged for extension mismatch
- Analyst confirmed benign nature
- No containment or remediation required
- Case closed as false positive

---

### 📌 Conclusion
This case highlights the importance of deep file analysis in SOC operations.
Despite having an executable extension, the file contained no malicious logic.
Such cases demonstrate how SOC analysts must validate alerts to prevent false
positives and unnecessary incident escalation.
