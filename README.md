# 🛡️ SOC Analyst Toolkit

> A comprehensive collection of tools, detection rules, playbooks, and automation scripts for Security Operations Center (SOC) analysts. Built to streamline threat detection, incident response, and threat intelligence workflows.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![Sigma](https://img.shields.io/badge/Rules-Sigma-orange)
![License](https://img.shields.io/badge/License-MIT-green)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-red)

---

## 📁 Project Structure

```
soc-analyst-toolkit/
├── scripts/                   # Python automation & analysis scripts
│   ├── ioc_extractor.py       # Extract IOCs from raw text/logs
│   ├── log_analyzer.py        # Parse and analyze Windows/Linux logs
│   ├── threat_enricher.py     # Enrich IPs/domains via VirusTotal, AbuseIPDB
│   └── alert_triage.py        # Automated alert triage and scoring
├── detection-rules/           # Sigma detection rules
│   ├── lateral_movement/
│   ├── persistence/
│   ├── privilege_escalation/
│   └── exfiltration/
├── playbooks/                 # Incident response playbooks (Markdown)
│   ├── phishing_response.md
│   ├── ransomware_response.md
│   └── insider_threat.md
├── dashboards/                # Kibana/Grafana dashboard JSON exports
│   └── soc_overview.json
├── threat-intel/              # Threat intel utilities
│   └── mitre_mapper.py        # Map TTPs to MITRE ATT&CK framework
├── tests/                     # Unit tests
└── docs/                      # Extended documentation
```

---

## 🚀 Features

| Module | Description | Tech |
|--------|-------------|------|
| **IOC Extractor** | Regex-powered extraction of IPs, hashes, domains, CVEs from raw text | Python, `re` |
| **Log Analyzer** | Parse Windows Event Logs & Syslog, detect anomalies | Python, `pandas` |
| **Threat Enricher** | Enrich indicators with VirusTotal, AbuseIPDB, Shodan APIs | Python, `requests` |
| **Alert Triage** | Score and prioritize SIEM alerts using risk-based logic | Python |
| **Sigma Rules** | 20+ detection rules mapped to MITRE ATT&CK TTPs | Sigma YAML |
| **IR Playbooks** | Step-by-step response procedures for common incident types | Markdown |
| **MITRE Mapper** | Visualize attacker TTPs against the ATT&CK matrix | Python, `matplotlib` |

---

## ⚙️ Installation

```bash
git clone https://github.com/yourusername/soc-analyst-toolkit.git
cd soc-analyst-toolkit
pip install -r requirements.txt
```

Set up API keys (optional, for threat enrichment):

```bash
cp .env.example .env
# Edit .env with your API keys:
# VIRUSTOTAL_API_KEY=...
# ABUSEIPDB_API_KEY=...
# SHODAN_API_KEY=...
```

---

## 🔍 Quick Start

### Extract IOCs from a file or paste

```bash
python scripts/ioc_extractor.py --input logs/suspicious_email.txt
```

```
[+] Extraction complete
    IPs found:      3  →  192.168.1.105, 45.33.32.156, 198.51.100.7
    Domains found:  2  →  evil-phish[.]ru, malware-cdn[.]xyz
    MD5 hashes:     1  →  d41d8cd98f00b204e9800998ecf8427e
    CVEs found:     1  →  CVE-2023-44487
```

### Enrich a suspicious IP

```bash
python scripts/threat_enricher.py --ioc 45.33.32.156 --type ip
```

```
[+] Enrichment results for 45.33.32.156
    VirusTotal:  Malicious (12/87 engines)
    AbuseIPDB:   Confidence 94% — Category: Port Scan, Brute Force
    Shodan:      Open ports: 22, 80, 443, 3389  |  Country: NL
    Verdict:     🔴 HIGH RISK — Recommend block + escalate
```

### Run log analysis

```bash
python scripts/log_analyzer.py --source windows --file Security.evtx --detect all
```

---

## 📋 Detection Rules (Sigma)

All Sigma rules are tagged with MITRE ATT&CK technique IDs and severity levels.

| Rule | Tactic | Technique | Severity |
|------|--------|-----------|----------|
| `psexec_lateral_movement.yml` | Lateral Movement | T1021.002 | High |
| `scheduled_task_persistence.yml` | Persistence | T1053.005 | Medium |
| `lsass_dump_detection.yml` | Credential Access | T1003.001 | Critical |
| `dns_beaconing.yml` | C2 | T1071.004 | High |
| `data_staged_for_exfil.yml` | Exfiltration | T1074.001 | High |
| `new_local_admin.yml` | Privilege Escalation | T1078.003 | Medium |

Convert to your SIEM query language:

```bash
# Convert to Splunk SPL
sigmac -t splunk detection-rules/lateral_movement/psexec_lateral_movement.yml

# Convert to Elastic/KQL
sigmac -t es-qs detection-rules/persistence/scheduled_task_persistence.yml
```

---

## 📚 Incident Response Playbooks

Pre-built playbooks covering containment, eradication, and recovery:

- 🎣 **[Phishing Response](playbooks/phishing_response.md)** — Email triage, header analysis, user communication
- 🔒 **[Ransomware Response](playbooks/ransomware_response.md)** — Isolation, backup verification, recovery steps
- 🕵️ **[Insider Threat](playbooks/insider_threat.md)** — Evidence preservation, legal considerations, escalation

---

## 🗺️ MITRE ATT&CK Coverage

```bash
python threat-intel/mitre_mapper.py --input incidents/q1_2024.json --output heatmap
```

Generates a visual heatmap of TTPs observed across your incident data.

---

## 🧪 Tests

```bash
pytest tests/ -v
```

---

## 📖 Documentation

- [API Key Setup Guide](docs/api_setup.md)
- [Writing Custom Sigma Rules](docs/sigma_guide.md)
- [Integrating with Splunk / Elastic](docs/siem_integration.md)

---

## 🤝 Contributing

Pull requests welcome. Please ensure new detection rules include:
- MITRE ATT&CK mapping
- Severity level
- False positive notes
- At least one test case

---

## 📄 License

MIT License — see [LICENSE](LICENSE)

---

*Built by a SOC analyst, for SOC analysts. If this helped you catch something, ⭐ the repo.*
