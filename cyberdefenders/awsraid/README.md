# AWSRaid - CyberDefenders

Category: Cloud Forensics. Difficulty: easy. Tools: Splunk.

## Result

- Questions answered: 6 of 6
- Status: complete
- Achievement: [awsraid](https://cyberdefenders.org/blueteam-ctf-challenges/achievements/radityahidayat40/awsraid/)

## Scenario

An organization hosts critical data and applications on AWS. An incident was reported involving unauthorized access to data and possible exfiltration, with unusual activity detected. The lab provides CloudTrail logs to investigate.

## What I investigated

- The first access to an S3 object by the attacker (timestamp).
- The S3 bucket containing a DWG file accessed by the attacker.
- The S3 bucket whose configuration was changed to allow public access.
- Other configuration changes and persistence mechanisms visible in CloudTrail.

## Key findings

- CloudTrail events show the sequence of S3 actions and bucket policy changes made by the attacker.
- Public-access changes and unusual S3 access can be found with SPL queries grouping events by bucket, user, and event name.

## Lessons learned

- AWS CloudTrail is the primary log source for investigating suspicious cloud activity.
- Grouping by event name, bucket, and principal makes the attacker's actions stand out of normal noise.
- Bucket configuration changes that open public access are high-signal alarms.

## Notes

Screenshots will be added when the lab is re-run for clean evidence captures.
