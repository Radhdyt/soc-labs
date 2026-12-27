# JetBrains - CyberDefenders

Category: Network Forensics. Difficulty: easy. Tools: Wireshark, NetworkMiner, Brim.

## Result

- Questions answered: 9 of 9
- Status: complete
- Achievement: [jetbrains](https://cyberdefenders.org/blueteam-ctf-challenges/achievements/radityahidayat40/jetbrains/)

## Scenario

A TeamCity web server was compromised: the attacker gained access, uploaded a malicious plugin containing a webshell, and used the server as a launch point for further activity. The lab provides a PCAP of the attack to reconstruct the timeline.

## What I investigated

- Attacker IP and targeted server IP (separating external attacker from internal/container addresses).
- Brute-force POST requests against the TeamCity login page.
- The authentication bypass request that exploited CVE-2024-27198.
- The rogue admin account created through the REST API.
- The malicious plugin upload to `/admin/pluginUpload.html`, the uploaded ZIP, and the webshell JSP inside it.
- Commands executed through the webshell and the first execution time.

## Key findings

- Attacker: external host performing brute force followed by an auth bypass.
- Exploit endpoint: `/hax?jsp=/app/rest/server;.jsp`.
- Webshell uploaded as a TeamCity plugin archive via `POST /admin/pluginUpload.html`.
- Follow-up requests hit the deployed webshell URL with a `cmd` parameter.

## Lessons learned

- On busy captures, protocol filters (`http.request.method == "POST"`) plus the scenario context narrow down the interesting stream quickly.
- File uploads stand out: multipart body with a `filename=` field is a strong signal for webshell delivery.
- Public IP, NAT IP, and container IP can all appear for the same server; identify roles by who initiates and who responds.

## Notes

Screenshots will be added when the lab is re-run for clean evidence captures.
