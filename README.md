#  Phishing Detection & Threat Intelligence Tool

> **Author:** Cleveland Henry Lore  
> **Platform:** Kali Linux | Python 3 | Flask | VirusTotal API | ReportLab PDF  

---

##  Overview

A professional-grade phishing detection and threat intelligence system that functions like a real **SOC analyst assistant**. It combines a local analysis engine with VirusTotal's network of 90+ security vendors to detect phishing URLs, malicious email content, and infected file attachments — and generates SOC-style PDF reports automatically.

---

##  Features

| Feature | Description |
|---|---|
|  **URL Scanner** | TLD analysis, IP-based URLs, subdomain depth, brand impersonation, DNS resolution |
|  **Email Analyzer** | Keyword detection, urgency patterns, generic greetings, sensitive data requests |
|  **File Scanner** | SHA256 hash + VirusTotal multi-vendor lookup |
|  **VirusTotal API** | 90+ vendor detections, reputation scoring, threat classification |
|  **PDF Reports** | Auto-generated SOC-style reports for every scan |
|  **CLI Interface** | Terminal-based analyst tool for Kali Linux |
|  **Web Dashboard** | Flask-powered dark-themed UI for interactive scanning |

---

##  Project Structure
```
PhishingDetectionTool/
├── phishing_engine.py      # Core local analysis engine
├── virustotal.py           # VirusTotal API integration
├── report_generator.py     # SOC PDF report generator
├── phishing_cli.py         # CLI interface
├── app.py                  # Flask web dashboard
├── config.py               # Configuration (API key, settings)
├── requirements.txt        # Python dependencies
├── templates/
│   └── index.html          # Web dashboard UI
└── reports/                # Auto-created: generated PDF reports
```

---

## Start

### 1. Clone & Install
```bash
git clone https://github.com/YOUR_USERNAME/PhishingDetectionTool.git
cd PhishingDetectionTool
pip3 install -r requirements.txt
```

### 2. Configure VirusTotal API Key

Edit `config.py`:
```python
VT_API_KEY = "YOUR_API_KEY_HERE"   # Free key at virustotal.com
```

Or get a free key at: [https://www.virustotal.com/gui/join-us](https://www.virustotal.com/gui/join-us)

### 3. Run CLI
```bash
# Scan a URL
python3 phishing_cli.py --url https://suspicious-login.tk/paypal/verify

# Scan an email file
python3 phishing_cli.py --email phishing_sample.txt

# Scan a file attachment
python3 phishing_cli.py --file invoice.pdf

# Use your own VT key at runtime
python3 phishing_cli.py --url https://example.com --api-key YOUR_VT_KEY

# Skip PDF report
python3 phishing_cli.py --url https://example.com --no-report
```

### 4. Run Web Dashboard
```bash
python3 app.py
```

Open your browser at: **http://localhost:5000**

---

## Detection Logic

### URL Analysis Engine
- HTTP vs HTTPS detection
- Raw IP-based URL detection (bypasses domain trust)
- Suspicious TLD detection (`.tk`, `.ml`, `.xyz`, `.click`, etc.)
- Subdomain depth analysis (phishing often chains subdomains)
- Brand impersonation check (paypal, amazon, apple, microsoft, etc.)
- Phishing keyword presence in URL path
- URL length anomaly detection
- Special character abuse (`@`, excessive `-`)
- Live DNS resolution

### Email Content Engine
- 40+ phishing keyword patterns
- Urgency language detection via regex
- Generic greeting detection
- Sensitive data request detection
- URL extraction and IP-URL flagging
- Uppercase ratio analysis
- Exclamation mark abuse detection

### Risk Scoring

| Score | Risk Level |
|---|---|
| 0–4 |  SAFE |
| 5–19 |  LOW |
| 20–44 |  MEDIUM |
| 45–69 |  HIGH |
| 70+ |  CRITICAL |

---

## PDF Reports

PDF reports are automatically saved to the `reports/` folder after every scan. Reports include:
- Dark-themed SOC-style header
- Risk badge with score
- Scan target details
- Flagged indicators table
- VirusTotal vendor results
- Analyst recommendations

---

## Configuration (`config.py`)
```python
VT_API_KEY  = "YOUR_API_KEY_HERE"   # VirusTotal API key
REPORTS_DIR = "reports"              # PDF output directory
FLASK_HOST  = "0.0.0.0"             # Dashboard host
FLASK_PORT  = 5000                   # Dashboard port
FLASK_DEBUG = False                  # Debug mode
```

---

## Ethical Disclaimer

> This tool is developed for **authorized cybersecurity training, research, and defensive security purposes only**.
>
> All URL and email samples used in testing were either self-created or sourced from publicly available phishing datasets for educational use. This tool must not be used against systems or individuals without explicit authorization.

---

## 🛠 Tech Stack

- **Python 3.10+**
- **Flask** — Web dashboard
- **ReportLab** — PDF report generation
- **Requests** — VirusTotal API calls
- **Socket/Re** — DNS resolution & regex pattern matching
- **Hashlib** — SHA256 file hashing

---

## 👤 Author

**Cleveland Henry Lore**  
Nairobi, Kenya  
Kali Linux | Red Team & SOC Tools
