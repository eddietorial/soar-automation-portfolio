# Known-Good Pre-filter - Phase 1 Mock

## Overview

Receives an alert payload and evaluates the source IP against a curated table of known-good infrastructure prefixes. Alerts from matched ranges close immediately with a `closed_known_good` disposition. Alerts from unmatched IPs pass through to the alert enrichment story.

This story runs with no credentials and no network access. All checks are inline using `STARTS_WITH` on aligned CIDR prefix boundaries.

## Flow

```
Receive Alert Input (Webhook)
        |
Check Known Good CIDR
(is_known_good, matched_org, matched_range)
        |
    Is Known Good (Trigger)
       / \
    yes   no (secondary)
     |     |
  Close  Forward to
  Alert  Enrichment
```

The trigger primary path fires on a known-good match. The secondary path fires on no match and passes the alert payload to the next story.

## Coverage

| Provider | Ranges | Basis |
|---|---|---|
| Microsoft Azure | 20.0.0.0/8, 40.0.0.0/8 | Full /8 blocks, ARIN verified |
| Microsoft O365 and Teams | 13.107.0.0/16, 52.112-115.0.0/16 | Microsoft 365 endpoints JSON |
| Google Public DNS | 8.8.8.0/24, 8.8.4.0/24 | Google DNS FAQ |
| AWS CloudFront | 13 /16 blocks derived from 13.32.0.0/15, 13.35.0.0/16, and others | AWS IP ranges JSON |

Cloudflare, Akamai, Okta, and Zscaler are covered in Phase 2 via ipinfo.io. Their published ranges do not align to /8 or /16 boundaries, making STARTS_WITH unsafe for them.

See `docs/known-good-cidr-reference.md` for the full table with source URLs and verification steps.

## Sample Payload

```bash
curl -X POST "YOUR_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "alert_id": "SIEM-2024-00201",
    "rule_name": "Outbound Connection to External IP",
    "source_ip": "20.1.2.3",
    "destination_port": "443",
    "event_count": 12,
    "first_seen": "2024-06-20T08:00:00Z",
    "last_seen": "2024-06-20T08:05:00Z"
  }'
```

Expected result: `is_known_good = "true"`, `matched_org = "Microsoft"`, `matched_range = "20.0.0.0/8"`, routed to Close Alert Known Good.

## Close Alert Output

```json
{
  "alert_id": "SIEM-2024-00201",
  "source_ip": "20.1.2.3",
  "disposition": "closed_known_good",
  "closed_by": "known_good_prefilter_phase1",
  "matched_org": "Microsoft",
  "matched_range": "20.0.0.0/8",
  "check_method": "starts_with_cidr_table_v1",
  "close_reason": "Source IP matched a known-good infrastructure range. No analyst action required.",
  "analyst_action_required": false
}
```

## Files

| File | Description |
|---|---|
| `story.json` | Tines story export (import this into Tines) |
| `story.yaml` | Same story in YAML format for readability |
