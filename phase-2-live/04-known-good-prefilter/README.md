# Known-Good Pre-filter - Phase 2 Live

## Overview

Receives an alert payload, submits the source IP to ipinfo.io, and checks the returned `org` field against a list of known-good providers. Matched alerts close immediately. Unmatched alerts pass through to the alert enrichment story, carrying ipinfo context (org, country, hostname) for use downstream.

## Credentials Required

| Credential Name | Purpose |
|---|---|
| `ipinfo_api_key` | Authenticate against ipinfo.io. Free tier: 50,000 lookups/month at https://ipinfo.io. |

## Coverage

| Provider | org field match string |
|---|---|
| Microsoft | "Microsoft" |
| Google | "Google" |
| AWS (CloudFront and other) | "Amazon" |
| Cloudflare | "Cloudflare" |
| Akamai | "Akamai" |
| Okta | "Okta" |
| Zscaler | "Zscaler" |

To add a provider: open the Evaluate Org Match agent, add a `CONTAINS(ipinfo_lookup.body.org, "ProviderName")` check to the `is_known_good` formula, extend the `matched_org` IF chain, and update this README.

## Flow

```
Receive Alert Input (Webhook)
        |
ipinfo Lookup (HTTP)
        |
Evaluate Org Match
(is_known_good, matched_org, ipinfo context)
        |
    Is Known Good (Trigger)
       / \
    yes   no (secondary)
     |     |
  Close  Forward to
  Alert  Enrichment
```

## Sample Payload

```bash
curl -X POST "YOUR_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "alert_id": "SIEM-2024-00201",
    "rule_name": "Outbound Connection to External IP",
    "source_ip": "104.16.1.1",
    "destination_port": "443",
    "event_count": 12,
    "first_seen": "2024-06-20T08:00:00Z",
    "last_seen": "2024-06-20T08:05:00Z"
  }'
```

Expected result: ipinfo.io returns org `"AS13335 Cloudflare, Inc."`, `is_known_good = "true"`, `matched_org = "Cloudflare"`, routed to Close Alert Known Good.

## Close Alert Output

```json
{
  "alert_id": "SIEM-2024-00201",
  "source_ip": "104.16.1.1",
  "disposition": "closed_known_good",
  "closed_by": "known_good_prefilter_phase2",
  "matched_org": "Cloudflare",
  "ipinfo_org": "AS13335 Cloudflare, Inc.",
  "ipinfo_country": "US",
  "check_method": "ipinfo_org_match_v1",
  "close_reason": "Source IP org matched a known-good provider. No analyst action required.",
  "analyst_action_required": false
}
```

## Files

| File | Description |
|---|---|
| `story.json` | Tines story export (requires ipinfo_api_key credential) |
| `story.yaml` | YAML format for readability |
