# SOC Labs

Hands-on SOC analyst labs by Raditya Hidayat, documenting alert triage, log analysis, and incident investigation work in simulated environments.

Background in QA automation at PT United Tractors Tbk. Current focus is entry level SOC work: email analysis, SIEM log review, firewall log checks, threat intelligence enrichment, and case documentation.

## Skills and Tools

- **Alert triage:** alert queue review, true/false positive classification, escalation notes.
- **Log analysis:** email logs, firewall logs, Sysmon process events, PowerShell logs.
- **Threat intelligence:** VirusTotal, urlscan.io, TryDetectThis.
- **Frameworks:** MITRE ATT&CK basics.
- **Scripting and QA:** Python, Selenium WebDriver, NUnit.

## Labs

### 01 - Introduction to Phishing

- Platform: TryHackMe SOC Simulator.
- Main skills: email triage, firewall logs, threat intel.
- Result: 5 of 5 alerts classified correctly.
- Status: Complete.
- Link: [01-introduction-to-phishing/README.md](01-introduction-to-phishing/README.md)

Planned next labs: Wazuh home lab, Windows authentication log analysis, phishing email analysis, and Cisco Networking Basics Packet Tracer notes.

## How Each Lab Is Documented

Each lab folder contains a README with the scenario purpose, tools used, investigation steps, evidence, findings, lessons learned, and limitations. Screenshots are included only where they support the findings.

## Repository Structure

```text
soc-labs/
├── README.md
└── 01-introduction-to-phishing/
    ├── README.md
    └── screenshots/
```

## Notes

- All activity was performed in isolated training environments with synthetic data.
- Lab results describe simulated scenarios only and are not presented as production SOC experience.
