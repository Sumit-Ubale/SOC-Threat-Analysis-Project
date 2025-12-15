## 🧪 Case 1: EICAR Test File Analysis

### 📌 Incident Summary
A suspicious text file was identified during security testing activities.
The file was analyzed to validate antivirus detection, sandbox behavior,
and threat intelligence enrichment using a standard, non-destructive
EICAR antivirus test signature.

---

### 📥 Input Details
- **File Name:** eicar_test.txt  
- **File Type:** Text File  
- **File Size:** 70 Bytes  
- **SHA-256 Hash:**  
  `8b3f191819931d1f2cef7289239b5f77c00b079847b9c2636e56854d1e5eff71`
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
- **Detection Ratio:** 62 / 68 security vendors  
- **Threat Category:** Virus  
- **Threat Label:** `virus.eicar/test`  
- **Family Labels:** `eicar`, `test`, `file`  
- Multiple vendors identified the file as **EICAR Test File**  
- No malicious payload detected  

#### Hybrid Analysis Results
- File identified as a known antivirus test signature  
- Several engines explicitly marked it as **“EICAR Test File (not a virus)”**  
- No sandbox execution behavior observed  
- No persistence or network activity detected  

#### ANY.RUN Sandbox Results
- File execution triggered default Windows handling (`OpenWith.exe`)  
- No malicious process creation observed  
- No registry modification or persistence mechanisms detected  
- No command-and-control (C2) or suspicious network communication  
- Confirms the file is a **non-destructive antivirus test artifact**  

#### AlienVault OTX Enrichment
- File hashes (MD5, SHA1, SHA256) were extracted and reviewed  
- Indicators identified as **EICAR antivirus test signatures**  
- No active threat pulses or real-world attack campaigns associated  
- Confirms the file is not linked to any real malware operation  

---

### 🔎 Key Findings
- The file contains a standardized EICAR antivirus test string  
- Designed solely to trigger detection engines without causing harm  
- Signature-based tools successfully detect the file  
- Behavioral and threat intelligence analysis provide no additional malicious indicators  

---

### 🧭 MITRE ATT&CK Mapping
- **T1204 – User Execution (Test Simulation)**  

---

### ✅ Final Verdict
**Malicious (Test File – Non-Destructive)**  
> Classified as malicious strictly for detection validation and SOC testing purposes.

---

### 🚦 Severity
**Low**

---

### 🛡️ SOC Response & Action
- Detection and alerting capabilities successfully validated  
- No containment or remediation required  
- Case closed as controlled SOC test activity  

---

### 📌 Conclusion
This case demonstrates how SOC teams validate security controls using
safe antivirus test files and highlights the distinction between
signature-based detection, sandbox analysis, and threat intelligence enrichment.
