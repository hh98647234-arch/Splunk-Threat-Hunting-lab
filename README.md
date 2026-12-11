# Splunk-Threat-Hunting-lab
Hands-on SOC Threat Hunting Lab using Splunk Enterprise ,SPL queries, log analysis, brute force detection and automated security alerts.
## Tools and Technologies
- Splunk Enterprise
- Search processing Language (SPL)
- Windows 11
- CSV Authentication logs
- SIEM Security Monitoring
## project objectives
- Import and analyze authentication logs.
- Identify failed login attempts.
- detect potential brute force attacks.
- configure scheduled security alerts.
- investigate and verify alerts results.
## Brute force Detection Query
```spl
source="splunk_login_logs_.csv" status="failed"
| bin _time span=1m
| stats count AS failed attempts by _time, source I_IP, username
| where failed_attempts >= 5
```
## Alerts configuiration
- Alert Name: Brute force attack detection
- Alert types: Scheduled
- Trigger conditions: Number of results greater than zero
- Alert Action: Add to triggered alerts
- Testing status: Successfully verified
the alert was disabled after testing to prevent repeated alerts from historical sample logs.
## MITRE ATT&CK Mapping
- Tactic: Credential Access
- Technique: Brute force (T1110)
## Security Recommendations
- Implement multi-factor authentication.
- Monitor repeated authentication failure.
- Configure account lockout policies.
- investigate suspicious source IP addresses.
- Apply  alerts throttling and appropriate search windows.
## Skills Demonstrated
- SOC security monitorning
- SIEM log analysis
- Threat hunting
- SPL query development
- Detection engineering
- Security alerts configuration
- Alerts investigation
## Conclusion 
successfully detected simulated brute force activity and verified scheduled security alerts using splunk enterprise.
This project was conduct in a controlled educational lab using sample authentication logs.
## Project screenshots
## Brute force detection results
![Brute force detection](brute-force-detection-result.png)
## Security alert configuration
![security alerts](brute-force_alert.png)
## Sample dataset
[view authentication logs](splunk_login_logs.csv)
