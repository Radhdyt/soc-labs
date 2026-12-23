# Phishing Unfolding - TryHackMe SOC Simulator

Investigation of a live phishing attack chain that developed from a malicious invoice attachment into reverse shell access, Active Directory reconnaissance, sensitive file staging, and DNS exfiltration.

## Result

- Alerts closed: 36 of 36
- True positives correctly identified: 15 of 15
- False positives correctly identified: 21 of 21
- True positive identification rate: 100%
- False positive identification rate: 100%
- Mean time to resolve: 2 minutes

## Scenario Flow

```mermaid
flowchart TB
    A[Phishing email] --> B[ZIP opened]
    B --> C[Reverse shell]
    C --> D[Recon]
    D --> E[PowerView]
    E --> F[Share access]
    F --> G[File staging]
    G --> H[Archive]
    H --> I[DNS exfiltration]
```

## Tools Used

- TryHackMe SOC Simulator dashboard (alert queue, case reports)
- SIEM log search (email, Sysmon, PowerShell, firewall, and DNS logs)
- TryDetectThis (URL/IP reputation checks)
- Scenario documentation and playbooks

## How to Reproduce

1. Open the Phishing Unfolding scenario in the TryHackMe SOC Simulator.
2. Select Splunk as the SIEM platform and start the scenario.
3. Assign incoming alerts from the queue and open the alert details.
4. Search the SIEM by host name, user, sender domain, filename, process name, and parent PID to reconstruct the timeline.
5. Check email logs, firewall logs, Sysmon events, and PowerShell logs for each stage of the chain.
6. Run URL/IP reputation checks where an indicator is present.
7. Classify each alert from its specific evidence, write the case report, and escalate confirmed chain events to L2/IR.

## Attack Chain

1. A ZIP invoice attachment was delivered to the CEO mailbox on win-3450.
2. The attachment led to PowerShell execution and a reverse shell connection through powercat via ngrok.
3. The attacker ran host reconnaissance commands including systeminfo, whoami, whoami /priv, net user, and net localgroup.
4. PowerView.ps1 was created in the Downloads folder and executed with execution policy bypass for Active Directory enumeration.
5. The attacker mapped the financial records share on FILESRV-01, copied ClientPortfolioSummary.xlsx and InvestorPresentation2023.pptx into a local exfiltration folder, and disconnected the share.
6. The staged files were archived as exfilt8me.zip and a password file was read as BitcoinWalletPasscodes.txt.
7. PowerShell converted the staged data to Base64, split it into 30-character chunks, and sent each chunk as a subdomain query to haz4rdw4re.io using nslookup.

## Alert Summary

### True positives

- **1005** - Suspicious attachment in email. Malicious ZIP invoice delivered to the CEO mailbox on win-3450. Escalated.
- **1020** - PowerShell script created in Downloads. PowerView.ps1 was created by the reverse shell PowerShell process and later executed for AD enumeration. Escalated.
- **1022** - Network drive mapped. The attacker PowerShell session mapped the financial records share on FILESRV-01. Escalated.
- **1023** - Robocopy staging. Robocopy copied ClientPortfolioSummary.xlsx and InvestorPresentation2023.pptx from the mapped share into the local exfiltration folder. Escalated.
- **1024** - Network drive disconnected. The attacker PowerShell session disconnected the share after staging, consistent with cleanup after collection.
- **1025 to 1034** - DNS exfiltration chunks. Ten nslookup processes spawned by the same PowerShell parent sent sequential Base64 chunks from exfilt8me.zip and BitcoinWalletPasscodes.txt to haz4rdw4re.io. Escalated as one burst.

### False positives

- **External-domain email alerts 1000, 1003, 1004, 1011, 1013, 1014, 1017, 1018, and 1035** - No attachment or URL was present in the investigated events, and no recipient interaction or follow-on activity was observed.
- **Process alerts 1001, 1002, 1006, 1007, 1008, 1009, 1010, 1012, 1015, 1016, 1019, and 1021** - Legitimate Windows process relationships including TrustedInstaller, taskhostw, svchost-hosted services, WUDFHost, rdpclip, and related system activity with expected parents, paths, and arguments.

## Investigation Method

1. Read the alert fields and the matching SIEM raw event for host, user, process, parent, command line, working directory, timestamps, sender, recipient, attachment, and destination.
2. Search the SIEM by sender domain, recipient, filename, process name, parent PID, and host name to reconstruct the timeline.
3. Check firewall and proxy logs for external link access attempts and record whether each connection was allowed or blocked.
4. Run URL/IP reputation checks where an indicator is present.
5. Classify each alert from the evidence attached to that specific event. Use host context to support escalation for confirmed attack-chain events, not to relabel a benign process event by itself.
6. Write the case report with affected entities, evidence, attacker objective, impact, and recommended actions.

## Results

![True positive results](screenshots/results-true-positives.png)

![False positive results](screenshots/results-false-positives.png)

![Identification rates](screenshots/results-identification-rates.png)

## Lessons Learned

- The same legitimate tool can be benign or malicious depending on parent process, path, command line, and surrounding timeline.
- A benign process on a clean host can remain a false positive even when another host is compromised. Host context belongs in the investigation notes, while the classification follows the evidence for the alerted event.
- Threat intelligence status alone does not settle a case. Email content, user interaction, firewall action, and process lineage need to be checked together.
- Repetitive DNS chunk alerts were one exfiltration burst, but each alert still needed its own PID, chunk, timestamp, and source file recorded accurately.
- Final documentation must contain only completed values. Placeholder text and mixed language fragments weaken otherwise strong technical reports.

## Limitations

- This was a simulated scenario with synthetic logs and seeded classifications.
- Findings describe lab evidence only and are not presented as production SOC experience.
