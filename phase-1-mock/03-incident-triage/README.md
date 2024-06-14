# Incident Auto-Triage - Phase 1 Mock

## Overview

Receives an incident payload, parses the severity and category fields, and applies deterministic triage rules to assign a response tier, SLA target, and escalation path. All logic is inline with no external dependencies.

## Flow

```
Receive Incident (Webhook)
        |
Parse Incident Fields
        |
       /|\
      / | \
critical high medium/low
  |      |      |
Escalate Assign  Queue
Tier1+  Tier 1   Tier 2
IR Lead  (60min) (8hr)
(15min)
```

## Triage Rules

| Severity | Triage Result | Assigned Tier | SLA |
|---|---|---|---|
| critical | escalate_immediately | Tier 1 + IR Lead | 15 min |
| high | assign_tier1 | Tier 1 Analyst | 60 min |
| medium | queue_for_review | Tier 2 Queue | 8 hours |
| low | queue_for_review | Tier 2 Queue | 8 hours |

## Sample Payload

```json
{
  "incident_id": "INC-2024-0089",
  "title": "Ransomware Binary Detected on Workstation",
  "severity": "critical",
  "category": "malware",
  "source_system": "CrowdStrike Falcon",
  "affected_assets": ["ws-finance-04", "ws-finance-07"],
  "reporter": "edr_automated",
  "created_at": "2024-06-15T11:05:00Z"
}
```

Expected result: routed to Triage Critical Escalate Immediately, `war_room_required: true`.

## Files

| File | Description |
|---|---|
| `story.json` | Tines story export |
| `story.yaml` | YAML format for readability |
