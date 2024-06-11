# Phishing Response Automation - Phase 1 Mock

## Overview

Receives a phishing alert, extracts the sender address, subject line, URLs, source IP, and attachment names, scores them against inline heuristics using Tines formula syntax, and routes the event to either a quarantine action or a benign disposition record.

## Flow

```
Receive Phishing Alert (Webhook)
        |
Extract IOCs
        |
Mock Score IOCs
(risk_score: 0-100)
        |
       / \
   >=70  <70
     |     |
Flag as  Flag as
Phishing  Benign
     |
Mock Quarantine Action
```

## Scoring Rules

| Indicator | Score |
|---|---|
| .exe, .vbs, or .ps1 attachment | 92 |
| Source IP in 185.*, 45.33.*, or 194.165.* | 82 |
| URL containing bit.ly, tinyurl.com, or rb.gy | 76 |
| Subject contains "urgent", "verify your account", or "suspended" | 62 |
| No indicators matched | 10 |

## Sample Payload

```json
{
  "sender_email": "billing@paypa1-secure.com",
  "subject": "Your account has been suspended - verify now",
  "urls": ["https://bit.ly/3xFakeLink"],
  "source_ip": "185.220.101.45",
  "attachments": ["invoice.pdf"],
  "received_at": "2024-06-15T10:22:00Z"
}
```

Expected result: `risk_score = 82`, routed to Flag as Phishing.

## Output Fields

```json
{
  "verdict": "phishing",
  "confidence": "high",
  "sender_email": "billing@paypa1-secure.com",
  "risk_score": 82,
  "rationale": "known_suspicious_cidr",
  "recommended_action": "quarantine",
  "alert_tier": "P1",
  "sla_minutes": 15
}
```

## Files

| File | Description |
|---|---|
| `story.json` | Tines story export (import this into Tines) |
| `story.yaml` | Same story in YAML format for readability |
