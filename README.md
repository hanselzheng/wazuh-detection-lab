# Wazuh Detection Lab: Web Attack Detection with Custom Decoders

Home lab simulating a monitored web server: Wazuh SIEM detects attacks from a
Kali machine using custom log decoders and rules mapped to MITRE ATT&CK.

## Architecture
```mermaid
flowchart LR
  K[Kali attacker<br>192.168.56.30] -->|HTTP / SSH attacks| A[Wazuh Agent<br>192.168.56.20]
  A -->|events TCP 1514| M[Wazuh Manager<br>decoders + rules]
  M --> I[Indexer] --> D[Dashboard]
```

## What it detects
| Rule | Detection | ATT&CK |
|---|---|---|
| 100201 | Attack tool user agents (sqlmap, nikto, gobuster) | T1595.002 |
| 100202 | Path traversal | T1190 |
| 100203 | SQL injection | T1190 |
| 100205 | Directory scanning (10+ 404s / 60 s) | T1595.003 |
| 100210 | SSH brute force (6+ failures / 60 s) | T1110.001 |

## Results
- All 5 detections fired against real Kali tooling (evidence in docs/screenshots)
- Time from attack to alert: ~X seconds

## How it works
Short explanation of the log pipeline and the decoder design (link to docs/).

## Repository contents
## Reproduce it
Link to docs/build-guide.md.

## Skills demonstrated
SIEM engineering, log parsing (regex decoders), detection engineering,
MITRE ATT&CK mapping, Linux administration, virtual networking.

## Roadmap
- [ ] Automated rule tests in GitHub Actions
- [ ] Active response to block attacking IPs

## Disclaimer
Isolated home lab for learning. Weak passwords and attack tools are intentional.
