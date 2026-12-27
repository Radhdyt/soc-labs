# SOC Labs

Hands-on SOC analyst labs by Raditya Hidayat, documenting alert triage, log analysis, and incident investigation work in simulated environments.

Background in QA automation at PT United Tractors Tbk. Current focus is entry level SOC work: email analysis, SIEM log review, firewall and proxy log checks, threat intelligence enrichment, process investigation, and case documentation.

## Skills and Tools

- **Alert triage:** alert queue review, true/false positive classification, escalation notes.
- **Log analysis:** email logs, firewall logs, Sysmon process events, PowerShell logs, DNS logs.
- **Process investigation:** parent-child relationships, command lines, file paths, host timelines.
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

### 02 - Phishing Unfolding

- Platform: TryHackMe SOC Simulator.
- Main skills: phishing investigation, PowerShell log analysis, host timeline reconstruction, DNS exfiltration analysis.
- Result: 36 of 36 alerts classified correctly. 15 true positives and 21 false positives.
- Status: Complete.
- Link: [02-phishing-unfolding/README.md](02-phishing-unfolding/README.md)

### CyberDefenders - Blue Team Labs

- **JetBrains** - Network Forensics. 9 of 9 questions. TeamCity compromise: brute force, CVE-2024-27198 auth bypass, rogue admin account, webshell upload via `/admin/pluginUpload.html`. Tools: Wireshark, NetworkMiner, Brim. Link: [cyberdefenders/jetbrains/README.md](cyberdefenders/jetbrains/README.md) · Proof: https://cyberdefenders.org/blueteam-ctf-challenges/achievements/radityahidayat40/jetbrains/
- **RetailBreach** - Network Forensics. 7 of 7 questions. XSS payload, admin session token, UTC timeline from Wireshark relative time, path traversal via the log viewer endpoint. Tools: Wireshark, NetworkMiner, Brim. Link: [cyberdefenders/retailbreach/README.md](cyberdefenders/retailbreach/README.md) · Proof: https://cyberdefenders.org/blueteam-ctf-challenges/achievements/radityahidayat40/retailbreach/
- **PoisonedCredentials** - Network Forensics. 5 of 5 questions. LLMNR/NBT-NS poisoning: rogue machine, compromised account, second victim, SMB host access. Tools: Wireshark. Link: [cyberdefenders/poisonedcredentials/README.md](cyberdefenders/poisonedcredentials/README.md) · Proof: https://cyberdefenders.org/blueteam-ctf-challenges/achievements/radityahidayat40/poisonedcredentials/
- **AWSRaid** - Cloud Forensics. 6 of 6 questions. Amazon S3 access and bucket configuration changes from AWS CloudTrail logs. Tools: Splunk. Link: [cyberdefenders/awsraid/README.md](cyberdefenders/awsraid/README.md) · Proof: https://cyberdefenders.org/blueteam-ctf-challenges/achievements/radityahidayat40/awsraid/
- **PsExec Hunt** - Network Forensics. 7 of 7 questions. PsExec lateral movement over SMB: pivot hostnames, account, administrative shares. Tools: Wireshark. Link: [cyberdefenders/psexec-hunt/README.md](cyberdefenders/psexec-hunt/README.md) · Proof: https://cyberdefenders.org/blueteam-ctf-challenges/achievements/radityahidayat40/psexec-hunt/
- **Tomcat Takeover** - Network Forensics. 8 of 8 questions. Tomcat Manager default credentials, malicious WAR upload, reverse shell callback, cron persistence. Tools: Wireshark. Link: [cyberdefenders/tomcat-takeover/README.md](cyberdefenders/tomcat-takeover/README.md) · Proof: https://cyberdefenders.org/blueteam-ctf-challenges/achievements/radityahidayat40/tomcat-takeover/

Planned next labs: Wazuh home lab, Windows authentication log analysis, standalone phishing email analysis.

## How Each Lab Is Documented

Each lab folder contains a README with the scenario purpose, tools used, investigation steps, evidence, findings, lessons learned, and limitations. Screenshots are included only where they support the findings.

## Repository Structure

```text
soc-labs/
├── README.md
├── 01-introduction-to-phishing/
│   ├── README.md
│   └── screenshots/
├── 02-phishing-unfolding/
│   ├── README.md
│   └── screenshots/
└── cyberdefenders/
    ├── jetbrains/README.md
    ├── retailbreach/README.md
    ├── poisonedcredentials/README.md
    ├── awsraid/README.md
    ├── psexec-hunt/README.md
    └── tomcat-takeover/README.md
```

## Notes

- All activity was performed in isolated training environments with synthetic data.
- Lab results describe simulated scenarios only and are not presented as production SOC experience.
