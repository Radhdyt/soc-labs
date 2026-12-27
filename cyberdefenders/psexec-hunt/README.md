# PsExec Hunt - CyberDefenders

Category: Network Forensics. Difficulty: easy. Tools: Wireshark.

## Result

- Questions answered: 7 of 7
- Status: complete
- Achievement: [psexec-hunt](https://cyberdefenders.org/blueteam-ctf-challenges/achievements/radityahidayat40/psexec-hunt/)

## Scenario

An IDS alert flagged suspicious lateral movement involving PsExec. A PCAP was provided to investigate the scope of the movement across the network.

## What I investigated

- The hostname of the machine the attacker first pivoted to.
- The username used for authentication.
- The network share used by PsExec to install its service on the target.
- The network share used for communication between the two machines.
- The hostname of the second machine targeted for further pivoting.

## Key findings

- SMB traffic reveals PsExec service creation and the administrative share used to drop and run the service binary.
- The attacker used a valid account to authenticate and then moved from the first target to a second host.

## Lessons learned

- PsExec lateral movement is visible in SMB traffic: tree connect requests, service binary writes, and named pipes.
- Hostnames and usernames can be extracted from SMB session setup and related traffic.
- Following the chain from first pivot to second target reconstructs the attacker's path.

## Notes

Screenshots will be added when the lab is re-run for clean evidence captures.
