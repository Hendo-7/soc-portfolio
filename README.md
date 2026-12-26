# SSH authentication triage

A defensive home-lab case study: use Ubuntu OpenSSH logs to distinguish an expected sign-in from a failed authentication attempt and decide when an analyst should escalate.

**Status:** Lab plan. Findings will be added after the test is run and the evidence is reviewed.

## Collect evidence

1. Record the UTC time of a successful SSH login from your phone to your own Ubuntu host.
2. Generate one controlled authentication failure on the same host with a test account. Record its UTC time separately.
3. On Ubuntu, inspect the logs for the matching time window. Use the SSH service unit reported by your system.

~~~sh
sudo journalctl -u ssh.service --utc   --since 'YYYY-MM-DD HH:MM:SS UTC' --until 'YYYY-MM-DD HH:MM:SS UTC'
~~~

Keep only the fields needed for the case: timestamp, authentication outcome, account alias, source label, and method if logged. Replace usernames, hostnames, and IP addresses with consistent placeholders before committing excerpts. Do not commit raw logs, credentials, or keys.

## Evidence timeline

| UTC time | Expected test event | Sanitized evidence | What the evidence supports |
| --- | --- | --- | --- |
| Pending | Expected sign-in | Pending | Pending |
| Pending | Controlled failure | Pending | Pending |

## Decide whether to escalate

A lone authentication failure does not prove compromise. A successful authentication shows the server accepted credentials, but not who used them or what they did next. Look for corroboration: repeated failures followed by an unexpected success, a privileged account connecting from an unfamiliar source, or unusual activity after sign-in. Verify the expected account and connection context before escalating.

**Final deliverable:** A short incident note with the timeline, a disposition, the evidence behind it, and one limitation or next check.


## Related work

- [SOC Analysis Labs](https://github.com/Hendo-7/soc-analysis-labs): reproducible synthetic investigation exercises and Linux lab setup.
- [CySA+ practical coursework](https://github.com/Hendo-7/soc-analysis-labs/blob/main/cysa-coursework.md): network and phishing analysis, Windows hardening, vulnerability management, risk assessment, incident response, digital forensics, reporting and SOC metrics (Chapters 1–12).
