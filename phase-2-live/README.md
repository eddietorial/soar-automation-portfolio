# Phase 2 - Live API Integration

Phase 2 upgrades the mock intelligence layer with real API calls to VirusTotal, AbuseIPDB, and Shodan. The story structure, field names, and output schema are kept identical to Phase 1, so downstream consumers remain compatible without modification.

## Prerequisites

Add the following credentials to your Tines tenant before importing any Phase 2 story:

| Credential Name | Used In | Minimum Plan |
|---|---|---|
| `virustotal_api_key` | Phishing Response, Incident Triage | Free (4 req/min) |
| `abuseipdb_api_key` | Phishing Response, Alert Enrichment | Free (1,000 req/day) |
| `shodan_api_key` | Alert Enrichment | Membership ($49/year) |

See `docs/setup.md` for step-by-step credential setup instructions.

## What Changed from Phase 1

| Component | Phase 1 | Phase 2 |
|---|---|---|
| Intelligence source | Inline Tines formula conditionals | HTTP Request agents calling real APIs |
| Credential requirement | None | 2-3 per story |
| Score derivation | Hardcoded pattern matches | API response fields (confidence, malicious count) |
| Error handling | Not applicable | api_errors field, score set to 50 on failure |
| API parallelism | Not applicable | Both API calls branch from the same upstream agent |

## Error Handling

Each Phase 2 story reads the HTTP status code of every API call alongside the response body. When an API call returns a non-200 status, the Evaluate or Aggregate agent records the failure in `api_errors`, falls back the score contribution to a neutral value, and continues routing on whatever data is available.

A VirusTotal outage keeps the phishing story active at a degraded score. A Shodan API error preserves the alert routing path using AbuseIPDB data alone.

## Stories

| Folder | Story | APIs Used |
|---|---|---|
| `01-phishing-response/` | Phishing Response Automation | VirusTotal (URL), AbuseIPDB (IP) |
| `02-alert-enrichment/` | Alert Enrichment Pipeline | AbuseIPDB (IP), Shodan (host) |
| `03-incident-triage/` | Incident Auto-Triage | VirusTotal (file hash) |
