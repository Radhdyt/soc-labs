# Tomcat Takeover - CyberDefenders

Category: Network Forensics. Difficulty: easy. Tools: Wireshark.

## Result

- Questions answered: 8 of 8
- Status: complete
- Achievement: [tomcat-takeover](https://cyberdefenders.org/blueteam-ctf-challenges/achievements/radityahidayat40/tomcat-takeover/)

## Scenario

Suspicious activity was detected on a web server inside the network. A PCAP was provided to investigate how the attacker gained access and maintained persistence.

## What I investigated

- Open ports on the web server (22 and 8080).
- The directory enumeration tool used against the web app (Gobuster).
- The Tomcat Manager login using default credentials.
- The malicious WAR file uploaded to gain a reverse shell.
- The reverse shell payload and the callback destination in IP:port format.
- Commands executed by the attacker and the cron job added for persistence.

## Key findings

- The attacker enumerated directories, found the Tomcat Manager panel, logged in with default credentials, and deployed a malicious WAR file.
- The reverse shell callback destination in the persistence payload was `14.0.0.120:443`; the initial shell communication ran over port 80.
- The attacker executed commands as root and added a cron job to keep a reverse shell alive.

## Lessons learned

- HTTP traffic on non-standard ports (8080) plus directory brute force is a common path to exposed admin panels.
- Default application credentials and arbitrary file upload (WAR) are high-impact findings.
- Following TCP streams for shell commands and checking for scheduled jobs shows both initial access and persistence.

## Notes

Screenshots will be added when the lab is re-run for clean evidence captures.
