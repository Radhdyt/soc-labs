# RetailBreach - CyberDefenders

Category: Network Forensics. Difficulty: easy. Tools: Wireshark, NetworkMiner, Brim.

## Result

- Questions answered: 7 of 7
- Status: complete
- Achievement: [retailbreach](https://cyberdefenders.org/blueteam-ctf-challenges/achievements/radityahidayat40/retailbreach/)

## Scenario

ShopSphere, an online retail platform, showed unusual late-night admin logins and customer complaints about unexplained account anomalies. A PCAP was provided to find how the attackers got in and what they did.

## What I investigated

- Attacker IP address.
- The directory brute-forcing tool used to discover hidden paths.
- The XSS payload injected into the application.
- Session token captured from the traffic and whether it was still valid.
- The UTC timestamp when the admin first visited the page containing the injected script.
- The path traversal payload used to read a sensitive system file.

## Key findings

- The attacker injected an XSS payload into `reviews.php` and later captured an admin session.
- The admin request to the infected page was found by filtering `GET` requests to the page and excluding the attacker IP, then following the stream that contained the injected snippet.
- The request timestamp was calculated from Wireshark relative time plus the capture start time from Capture File Properties.
- The file read used a directory traversal payload with repeated `../` through the log viewer endpoint, returning `/etc/passwd`.

## Lessons learned

- Wireshark's relative Time column plus the capture start time gives the exact UTC time of a request when the stream only shows the server response time.
- XSS and session token theft are easy to spot by following HTTP streams that contain inline script.
- Directory traversal payloads show up as `../` sequences in HTTP requests or in parameters.

## Notes

Screenshots will be added when the lab is re-run for clean evidence captures.
