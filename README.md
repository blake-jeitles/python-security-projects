# Python Security Projects

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Lint](https://github.com/blake-jeitles/python-security-projects/actions/workflows/lint.yml/badge.svg)
![Projects](https://img.shields.io/badge/projects-15-informational)

A portfolio of hands-on cybersecurity tools written in Python while studying for my B.S. in Cybersecurity at Trine University. The projects span both sides of security: **offensive** work (reconnaissance, scanning, enumeration) and **defensive** work (detection, logging, filtering, incident triage), plus machine learning applied to intrusion detection.

Every project is a Google Colab notebook in its own folder, with a short README, so you can read the code, run it in a browser, and see how each tool works without installing anything.

> **Ethical use only.** Everything here is for education and authorized testing. Only run these tools against systems and networks you own or have explicit written permission to test. See [Responsible use](#responsible-use).

---

## Contents

- [Projects at a glance](#projects-at-a-glance)
- [Project details](#project-details)
- [What this repo demonstrates](#what-this-repo-demonstrates)
- [Repository layout](#repository-layout)
- [Running the projects](#running-the-projects)
- [Handling secrets and data](#handling-secrets-and-data)
- [Responsible use](#responsible-use)
- [About me](#about-me)
- [License](#license)

---

## Projects at a glance

| Project | Focus | What it does | Key tech |
|---|---|---|---|
| [packet-sniffer](packet-sniffer/) | Network analysis | Captures traffic and summarizes protocols and top talkers | Scapy |
| [vulnerability-scanner](vulnerability-scanner/) | Vulnerability management | Parses Nmap XML and looks up matching CVEs | Nmap, NVD API |
| [waf-rule-engine](waf-rule-engine/) | Web defense | Web application firewall with a configurable rule engine | Flask / Express middleware |
| [phishing-email-detector](phishing-email-detector/) | Email security | Scores emails using authentication checks and URL reputation | dnspython, VirusTotal API |
| [honeypot-attacker-profiler](honeypot-attacker-profiler/) | Threat intelligence | Logs attacker sessions, geolocates them, exports IOCs | sockets, GeoIP2 |
| [web-vuln-scanner](web-vuln-scanner/) | Web security | Scans for common web application vulnerabilities | Python |
| [reconlite](reconlite/) | Reconnaissance | Modular web recon CLI that writes a JSON findings file and report | requests, argparse |
| [device-ping-utility](device-ping-utility/) | Asset discovery | Ping sweep that flags unknown devices against an inventory | CIDR, csv |
| [structured-logging](structured-logging/) | Logging and auditing | JSON audit logging with Python's logging module | logging, json |
| [password-auditor](password-auditor/) | Credential security | Audits password strength and policy compliance | Python |
| [network-port-scanner](network-port-scanner/) | Network recon | TCP port scanner | sockets |
| [network-file-log-parser](network-file-log-parser/) | Log analysis | Parses network and file logs for suspicious activity | Python |
| [osint-recon-tool](osint-recon-tool/) | OSINT | Gathers open-source intelligence on a target | Python |
| [ssh-log-triage](ssh-log-triage/) | Incident response | Triages SSH logs for brute-force and suspicious logins | Python, pandas |
| [fix-vulnerable-code](fix-vulnerable-code/) | Secure coding | Reviews and rewrites code with `eval` and path traversal flaws | Python |

**Machine learning IDS (separate repo):** [MarkBlake--Intrusion-Detection-System](https://github.com/blake-jeitles/MarkBlake--Intrusion-Detection-System) is a Random Forest intrusion detection system with ROC/AUC evaluation and a multi-format dataset loader. It was a team project, so it lives in its own repo.

---

## Project details

### Network analysis and discovery

**Packet sniffer and traffic analyzer.** Uses Scapy to capture packets and break traffic down by protocol and by the hosts doing the most talking. It shows how the network layers appear on the wire and how an analyst starts looking for anomalies.

**Device ping utility.** Takes a CIDR range and a `devices.csv` inventory, sweeps the network, and sorts every address into three groups: unresponsive, known and active, or **unknown and active**. That last group is the one that matters, since an unrecognized live device is a rogue-device red flag.

**Network port scanner.** A TCP scanner built on sockets. It demonstrates how port states are determined and why scanning your own network is a basic exposure check.

### Vulnerability management and secure coding

**Vulnerability scanner (CVE lookup).** Reads Nmap XML output and queries the NVD API to match discovered services with known CVEs. It connects scanning results to actual vulnerability data.

**Web application vulnerability scanner.** Looks for common web application weaknesses and reports what it finds.

**Fix the vulnerable code.** A secure code review exercise. It identifies dangerous patterns such as `eval` on user input and path traversal in a small report-viewer program, explains the risk in an executive-style summary, and rewrites the code safely (JSON parsing instead of `eval`, validated paths).

**Password auditor.** Checks passwords against strength criteria and policy rules.

### Defensive engineering

**WAF rule engine.** Middleware that inspects incoming web requests against a set of rules and blocks or flags matches. It demonstrates the core idea behind a web application firewall: pattern-based request filtering in front of an app.

**Structured logging.** Replaces ad hoc prints with Python's `logging` module and JSON-formatted output written to an `audit.log`. Structured logs are what make later searching, alerting, and forensics practical.

**Honeypot and attacker profiler.** A socket-based honeypot that records each session, enriches connections with GeoIP2 location data, and exports indicators of compromise (IOCs) in a STIX-style format. Run it only in an isolated environment.

### Detection, triage, and intelligence

**Phishing email detector.** Parses EML and MBOX files and checks SPF, DKIM, and DMARC records with dnspython. It scores URLs with VirusTotal's free API and combines the signals into an overall verdict.

**SSH log triage.** Works through SSH authentication logs to surface repeated failures, brute-force patterns, and unusual logins.

**Network and file log parser.** Parses network and file logs into a form where suspicious activity can be spotted and counted.

### Reconnaissance

**reconlite.** A modular, ethical web recon command-line tool. It targets a local OWASP Juice Shop instance or a mock server, so no real third-party site is touched, and writes `findings.json` plus a readable `report.md`.

**OSINT recon tool.** Collects publicly available information about a target. Use it only on subjects you are authorized to research.

---

## What this repo demonstrates

| Area | Skills shown |
|---|---|
| Network security | Packet capture, protocol analysis, host discovery, port scanning |
| Vulnerability management | Nmap integration, CVE lookup via the NVD API, secure code review |
| Defensive engineering | WAF rules, honeypots, structured logging, IOC export |
| Email security | SPF, DKIM, DMARC, URL reputation, EML/MBOX parsing |
| Incident response | Log parsing, brute-force detection, triage workflow |
| Software practices | Modular design, CLI tools, JSON/Markdown reporting, secrets kept out of code |
| Machine learning for security | Feature engineering and ROC/AUC evaluation (see the IDS repo) |

---

## Repository layout

```
python-security-projects/
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── requirements.txt
├── .github/workflows/lint.yml
├── packet-sniffer/
│   ├── README.md
│   └── packet_sniffer.ipynb
├── vulnerability-scanner/
├── waf-rule-engine/
├── phishing-email-detector/
├── honeypot-attacker-profiler/
├── web-vuln-scanner/
├── reconlite/
├── device-ping-utility/
├── structured-logging/
├── password-auditor/
├── network-port-scanner/
├── network-file-log-parser/
├── osint-recon-tool/
├── ssh-log-triage/
└── fix-vulnerable-code/
```

Each folder holds one notebook and a README with a short description and run notes.

---

## Running the projects

### Option 1: Google Colab (easiest)

1. Open a project folder and click its notebook.
2. Use the **Open in Colab** badge or go to [colab.research.google.com](https://colab.research.google.com/), choose **GitHub**, and paste the notebook's URL.
3. Run the cells from top to bottom.

Some tools need a network, a target, or an API key. Colab's cloud machines cannot sniff your home network or ping your LAN, so the packet-capture and device-sweep projects work best on a machine you control. They are written so you can read the logic and run them against sample data.

### Option 2: Locally

```bash
git clone https://github.com/blake-jeitles/python-security-projects.git
cd python-security-projects
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

### API keys

Some projects use free API keys (NVD, VirusTotal) and a GeoIP database. Copy `.env.example` to `.env` and fill in your own values. The `.env` file is ignored by Git.

---

## Handling secrets and data

- API keys are read from environment variables, never written into notebooks.
- Sample data should be synthetic or sanitized. No real credentials, captured traffic from private networks, or personal information belongs in this repo.
- `.gitignore` excludes `.env`, packet captures (`.pcap`), logs, and trained model files.

---

## Responsible use

These tools can cause harm if misused. By running anything here you agree to:

- Test only systems you own or have **written permission** to test.
- Run scanners and honeypots in isolated or lab environments.
- Respect API terms of service and rate limits.
- Follow your school's, employer's, and local laws' rules on security testing.

The author is not responsible for misuse.

---

## About me

I'm **Blake Jeitles**, a cybersecurity student at Trine University. I practice on HackTheBox and TryHackMe and work mainly in Python, Linux, and JavaScript.

- GitHub: [blake-jeitles](https://github.com/blake-jeitles)

---

## License

Released under the MIT License. See [LICENSE](LICENSE).
