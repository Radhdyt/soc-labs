# Introduction to Phishing - TryHackMe SOC Simulator

Investigation of a live phishing alert queue covering legitimate onboarding mail, fake delivery and sign-in lures, and firewall access attempts.

## Result

- Alerts closed: 5 of 5
- True positives correctly identified: 3 of 3
- False positives correctly identified: 2 of 2
- Mean time to resolve: 2 minutes
- Mean dwell time: 5 minutes

## Scenario Flow

```mermaid
flowchart LR
    A[Inbound email] --> B[Alert queue]
    B --> C[SIEM logs]
    B --> D[Documentation and playbook]
    B --> E[Threat intelligence lookup]
    C --> F[Classification]
    D --> F
    E --> F
    F --> G[Close or escalate]
```

The SIEM checks cover email logs and firewall logs.

## Tools Used

- TryHackMe SOC Simulator dashboard (alert queue, case reports)
- SIEM log search (email and firewall logs)
- TryDetectThis (URL/IP reputation checks)
- Scenario documentation and playbooks

## Alert Summary

| ID | Alert | Classification | Key evidence |
|---|---|---|---|
| 8814 | Inbound email with suspicious external link (onboarding) | False Positive | Internal HR email confirms hrconnex.thm is the legitimate third-party onboarding partner. J. Garcia was expecting the setup link. URL analysis clean. |
| 8815 | Inbound email with suspicious external link (fake Amazon delivery) | True Positive | Lookalike domain amazon.biz, generic greeting, 48-hour urgency, shortened bit.ly URL. URL analysis returned malicious. |
| 8816 | Access to blacklisted external URL blocked by firewall | True Positive | Endpoint 10.20.2.17 attempted the same bit.ly URL. Firewall blocked the connection under the Blocked Websites rule, so no page load or data submission occurred. |
| 8817 | Inbound email with suspicious external link (fake Microsoft sign-in) | True Positive, escalated | Lookalike domain m1crosoftsupport.co claims unusual sign-in activity. URL analysis returned malicious, and firewall logs show the login page was accessed with action allowed. |
| 8818 | Inbound email with suspicious external link (onboarding, second delivery) | False Positive | Same legitimate onboarding flow as 8814, confirmed by internal HR correspondence that the partner domain is expected. |

## How to Reproduce

1. Open the Introduction to Phishing scenario in the TryHackMe SOC Simulator.
2. Select Splunk as the SIEM platform and start the scenario.
3. Assign incoming alerts from the queue and open the alert details.
4. Search the SIEM for the sender domain, recipient, and every URL in the message.
5. Check firewall or proxy logs for attempts to access those URLs and record whether each connection was allowed or blocked.
6. Check the scenario documentation for confirmed business relationships.
7. Run URL/IP reputation checks, classify the alert from the combined evidence, and write the case report.

## Investigation Method

For each email alert, the same checks were applied before classification:

1. Read the full email fields in the alert and in the SIEM raw event (sender, recipient, subject, content, attachment, direction, timestamp).
2. Search the SIEM for the sender domain and any related internal correspondence that confirms or denies a legitimate business relationship.
3. Search firewall/proxy logs for attempts to access the URLs in the email and record whether the action was allowed or blocked.
4. Run the URL/IP through threat intelligence lookup.
5. Classify true positive or false positive from the combined evidence, then decide escalation from observed impact: no interaction means close with a block recommendation, successful access to a malicious login page means escalate for account verification and reset.

## Results

True positive identification rate: 100%. False positive identification rate: 100%.

![True positive results](screenshots/results-true-positives.png)

![False positive results](screenshots/results-false-positives.png)

![Identification rates](screenshots/results-identification-rates.png)

## Lessons Learned

- A clean threat intelligence verdict does not make a message benign when the content itself is a lure. A malicious verdict matters most when combined with firewall evidence.
- Blocked versus allowed is the deciding factor for escalation on external-link alerts. Blocked access ended as a low-impact true positive. Allowed access to a fake login page required escalation because credential submission could not be ruled out.
- Internal documentation settled the onboarding alerts: the same sender domain and link pattern was legitimate business mail once HR confirmed the partner relationship and the expected recipient.
- Alert severity labels alone were not reliable. Several low severity items still needed full evidence checks, and one high severity firewall alert needed no escalation because the control worked.

## Limitations and Next Steps

- This was one short introductory scenario with synthetic logs. Classifications reflect the evidence seeded in the scenario, not production alert volume or tooling.
- Next labs planned for this repository are a Wazuh home lab, Windows authentication log analysis, a standalone phishing email analysis, and Cisco Networking Basics Packet Tracer notes.
