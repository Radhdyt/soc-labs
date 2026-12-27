# PoisonedCredentials - CyberDefenders

Category: Network Forensics. Difficulty: easy. Tools: Wireshark.

## Result

- Questions answered: 5 of 5
- Status: complete
- Achievement: [poisonedcredentials](https://cyberdefenders.org/blueteam-ctf-challenges/achievements/radityahidayat40/poisonedcredentials/)

## Scenario

The security team noticed suspicious network activity and suspected LLMNR and NBT-NS poisoning inside the network. The lab provides a PCAP to identify the rogue machine, the compromised accounts, and the affected systems.

## What I investigated

- The mistyped query made by a legitimate machine.
- The IP address of the rogue machine answering poisoned name-resolution requests.
- The second machine that received poisoned responses.
- The username tied to the compromised account.
- The hostname of the machine the attacker accessed over SMB.

## Key findings

- LLMNR/NBT-NS queries for nonexistent names were answered by a rogue host, which tricked victims into authenticating to it.
- Captured authentication traffic revealed the username used by a victim machine.
- The attacker then used SMB to reach another host.

## Lessons learned

- LLMNR and NBT-NS poisoning is a credential-access technique that still works on networks where multicast name resolution is enabled.
- Filtering LLMNR/NBT-NS traffic and comparing query/response pairs quickly reveals the rogue responder.
- SMB traffic after poisoning can reveal which host the attacker moved to.

## Notes

Screenshots will be added when the lab is re-run for clean evidence captures.
