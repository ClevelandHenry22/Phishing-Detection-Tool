# Phishing-Detection-Tool

# Phishing Detection & Threat Intelligence Tool  
### By: Cleveland Henry Lore  
### Built on Kali Linux | Python | Flask | VirusTotal API | PDF Reporting

---

## Overview

This project is a **professional-grade phishing detection system** combining:

-  **Local phishing analysis engine**
-  **VirusTotal Threat Intelligence integration**
-  **CLI tool (for analysts)**
-  **Web dashboard (Flask)**
-  **Automatic PDF security report generator**
-  **Attachment malware scanning (hash-based)**

This tool is designed to function like a **real SOC analyst assistant** — analyzing URLs, email text, and attachments while pulling data from 70+ security vendors via VirusTotal.

---

##  Features

### 1. URL Phishing Analysis  
- Suspicious TLD detection  
- Domain age (WHOIS lookup)  
- Subdomain depth check  
- IP-based URL detection  
- Structural phishing indicators  

### 2. Email Content Analyzer  
- Detects urgent or manipulative keywords  
- Flags common phishing language  
- Assigns phishing risk score  

### 3. VirusTotal API Integration  
Adds **industry-grade** threat intelligence:  
- Malicious detections from 90+ vendors  
- Suspicious classifications  
- Reputation scoring  
- Hash-based file analysis  

### 4. File Attachment Scanner  
- Computes SHA256 hash  
- Checks hash on VirusTotal  
- Detects malicious attachments  

### 5. PDF Security Report Generator  
Creates SOC-style PDF reports for:  
- URL scans  
- Email scans  
- File scans  

### 6. CLI Interface  
Easy terminal usage in Kali Linux:  
```
python3 phishing_cli.py --url https://example.com
python3 phishing_cli.py --email email.txt
python3 phishing_cli.py --file invoice.pdf
```
