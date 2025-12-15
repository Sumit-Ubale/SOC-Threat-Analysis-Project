## 🎣 Case 2: Phishing URL Analysis

### 📌 Incident Summary
A suspicious URL was reported as part of a potential phishing attempt.
The investigation focused on identifying social engineering indicators,
validating reputation, and observing browser-based behavior using
multiple threat intelligence and sandboxing tools.

---

### 📥 Input Details
- **Indicator Type:** URL  
- **URL:** https://testsafebrowsing.appspot.com/s/phishing.html  
- **Domain:** testsafebrowsing.appspot.com  
- **Source:** User-reported / SOC testing  
- **Category:** Phishing (Suspected)

---

### 🛠️ Tools Used
- VirusTotal  
- URLScan.io  
- ANY.RUN  
- Hybrid Analysis  
- AlienVault OTX  

---

### 🔍 Analysis Performed

#### VirusTotal Results
- **Detection Ratio:** 9 / 98 security vendors  
- Multiple vendors flagged the URL as **Phishing / Malicious**  
- **Content Type:** text/html  
- **Community Tags:** `phishing`, `password-input`  
- Confirms reputation-based phishing indicators  

#### URLScan.io Analysis
- **Verdict:** Potentially Malicious  
- Page visually renders a phishing login-style interface  
- Social engineering elements detected (fake update prompts, login fields)  
- External network requests observed during page load  
- Google Safe Browsing flagged the domain as malicious  

#### ANY.RUN Browser Execution
- URL rendered successfully inside a sandboxed browser  
- Browser process (`msedge.exe`) initiated multiple HTTP/HTTPS requests  
- No malware payload downloaded or executed  
- Demonstrates **credential harvesting simulation**, not malware delivery  

#### Hybrid Analysis Results
- URL classified as **Malicious** with `#phishing` tag  
- Threat Score indicates phishing behavior  
- Correlation with URLScan.io confirms malicious intent  
- No executable malware associated with the URL  

#### AlienVault OTX Enrichment
- Domain and URL reviewed in AlienVault OTX  
- No active real-world phishing campaigns associated  
- Identified as a **known phishing test/simulation artifact**  
- Used commonly for security awareness and detection validation  

---

### 🔎 Key Findings
- Webpage mimics a login and software update prompt  
- Clear social engineering techniques observed  
- Designed to test phishing detection rather than steal real credentials  
- Detection tools correctly identified phishing behavior  

---

### 🧭 MITRE ATT&CK Mapping
- **T1566 – Phishing**  
- **T1566.002 – Spearphishing Link**

---

### ✅ Final Verdict
**Phishing URL – Malicious (Test / Simulation)**  
> Classified as phishing strictly for SOC detection and awareness testing purposes.

---

### 🚦 Severity
**Medium**

---

### 🛡️ SOC Response & Action
- URL would be blocked at secure web gateway / proxy  
- Email or message containing the link marked as phishing  
- User awareness and phishing training recommended  
- Case closed as controlled SOC test activity  

---

### 📌 Conclusion
This case demonstrates how SOC teams analyze phishing URLs using
reputation-based analysis, sandboxed browser execution, and
threat intelligence enrichment to safely identify and respond to
social engineering attacks.
