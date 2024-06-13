# Alert Enrichment Pipeline - Phase 1 Mock

## Overview

Receives a raw SIEM alert containing a source IP and connection metadata, enriches it with mock geolocation and ASN data using Tines formula conditionals, scores the IP against an inline threat intel table, and produces a classified alert record.

## Flow

```
Receive SIEM Alert (Webhook)
        |
Parse Alert Fields
        |
Mock Geo and ASN Lookup
        |
Mock Threat Intel Score
(threat_score: 0-100)
        |
       / \
   >=70  <70
     |     |
Malicious  Clean
Alert     Alert
```

## Scoring Rules

| Condition | Threat Score |
|---|---|
| Source IP in 185.* or 194.165.* | 85 |
| Source IP in 103.* | 72 |
| Source IP in 45.33.* | 55 |
| Destination port 22, 3389, or 445 | 68 |
| No condition matched | 5 |

## Sample Payload

```json
{
  "alert_id": "SIEM-2024-00142",
  "rule_name": "Repeated SSH Authentication Failure",
  "source_ip": "185.220.101.45",
  "destination_ip": "10.0.1.55",
  "destination_port": "22",
  "protocol": "TCP",
  "event_count": 847,
  "first_seen": "2024-06-15T09:00:00Z",
  "last_seen": "2024-06-15T10:15:00Z"
}
```

Expected result: `threat_score = 85`, routed to Build Enriched Alert Malicious.

## Files

| File | Description |
|---|---|
| `story.json` | Tines story export |
| `story.yaml` | YAML format for readability |
