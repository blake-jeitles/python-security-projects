# Python Security Projects

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Lint](https://github.com/blake-jeitles/python-security-projects/actions/workflows/lint.yml/badge.svg)

Hands-on cybersecurity tools I built while studying for my B.S. in Cybersecurity at Trine University. The projects cover offensive and defensive security: network analysis, vulnerability management, web security, threat detection, and machine learning for intrusion detection.

> **Ethical use only.** Everything here is for education. Only run these tools against systems you own or have explicit written permission to test.

## Projects

Each project is a Google Colab notebook (`.ipynb`) in its own folder. Open it in Colab or run it locally with Jupyter.

| Project | What it does | Key tech |
|---|---|---|
| [packet-sniffer](packet-sniffer/) | Captures and analyzes network traffic, summarizing protocols and talkers | Scapy |
| [vulnerability-scanner](vulnerability-scanner/) | Parses Nmap XML and looks up matching CVEs via the NVD API | Nmap, NVD API |
| [waf-rule-engine](waf-rule-engine/) | Web application firewall middleware with a configurable rule engine | Flask / Express |
| [phishing-email-detector](phishing-email-detector/) | Scores emails using SPF/DKIM/DMARC checks and URL reputation | dnspython, VirusTotal API |
| [honeypot-attacker-profiler](honeypot-attacker-profiler/) | Socket honeypot that logs sessions, geolocates attackers, exports IOCs | sockets, GeoIP2 |
| [web-vuln-scanner](web-vuln-scanner/) | Scanner for common web application vulnerabilities | Python |
| [reconlite](reconlite/) | Modular web recon CLI that outputs findings.json and a report | requests, argparse |
| [device-ping-utility](device-ping-utility/) | Ping sweep that flags unknown devices against an inventory | CIDR, csv |
| [structured-logging](structured-logging/) | JSON audit logging in Python | logging, json |
| [password-auditor](password-auditor/) | Audits password strength and policy compliance | Python |
| [network-port-scanner](network-port-scanner/) | TCP port scanner | sockets |
| [network-file-log-parser](network-file-log-parser/) | Parses network and file logs for suspicious activity | Python |
| [osint-recon-tool](osint-recon-tool/) | Open-source intelligence gathering helper | Python |
| [ssh-log-triage](ssh-log-triage/) | Triages SSH logs to surface brute-force and suspicious logins | Python, pandas |
| [fix-vulnerable-code](fix-vulnerable-code/) | Secure code review: finds and fixes `eval` and path traversal flaws | Python |



## Skills demonstrated

- **Network security:** packet capture, protocol analysis, host discovery, port scanning
- **Vulnerability management:** CVE lookup, vulnerability scanning, secure code review
- **Defensive engineering:** WAF rules, honeypots, structured logging, log triage, threat intel (IOCs)
- **Email security:** SPF, DKIM, DMARC
- **Machine learning for security:** feature engineering, model evaluation (ROC/AUC)

## Getting started

```bash
git clone https://github.com/blake-jeitles/python-security-projects.git
cd python-security-projects
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # add your own API keys
```

Each project folder has its own README with usage notes.

## Configuration

API keys (NVD, VirusTotal, GeoIP) are read from environment variables. See [`.env.example`](.env.example). Never commit real keys.

## About me

**Blake Jeitles**, cybersecurity student at Trine University. I train on HackTheBox and TryHackMe and work mainly in Python, Linux, and JavaScript.

[GitHub](https://github.com/blake-jeitles)

## License

MIT, see [LICENSE](LICENSE).
