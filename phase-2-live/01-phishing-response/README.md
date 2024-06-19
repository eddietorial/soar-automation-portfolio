# Phishing Response Automation - Phase 2 Live

## Overview

Same flow as the Phase 1 mock. The inline scoring layer is replaced by real API calls to VirusTotal (URL scan) and AbuseIPDB (IP reputation check). Both calls branch from the Extract IOCs agent and converge at Evaluate API Results.

## Credentials Required

| Credential Name | Purpose |
|---|---|
| `virustotal_api_key` | Submit the primary URL for scanning |
| `abuseipdb_api_key` | Check the source IP for abuse reports |

## combined_risk_score Logic

| Condition | Score |
|---|---|
| AbuseIPDB confidence >= 75 | 90 |
| AbuseIPDB confidence >= 40 | 65 |
| VirusTotal returned non-200 | 50 (degraded) |
| No conditions matched | 10 |

## Error Handling

- `api_errors` lists any failed API calls as a comma-separated string.
- An AbuseIPDB non-200 response removes that signal from the score without stopping the flow.
- A VirusTotal non-200 response sets the score to 50 so the event surfaces for analyst review.

## Sample Payload

```json
{
  "sender_email": "support@dropbox-verify.net",
  "subject": "Action required: verify your Dropbox account",
  "urls": ["https://bit.ly/3xFakeLink", "https://dropbox-verify.net/auth"],
  "source_ip": "185.220.101.45",
  "attachments": [],
  "received_at": "2024-06-22T08:31:00Z"
}
```

## Files

| File | Description |
|---|---|
| `story.json` | Tines story export (requires credentials) |
| `story.yaml` | YAML format for readability |
