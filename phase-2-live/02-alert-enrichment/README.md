# Alert Enrichment Pipeline - Phase 2 Live

## Overview

Replaces the mock geo/ASN/threat intel layer with parallel AbuseIPDB and Shodan calls. The Aggregate Enrichment Data agent reads from both API responses and produces a single enrichment record with a combined score.

## Credentials Required

| Credential Name | Purpose |
|---|---|
| `abuseipdb_api_key` | IP reputation, country, ISP, usage type |
| `shodan_api_key` | Open ports, service banners, known CVEs |

## enrichment_score Logic

| Condition | Score |
|---|---|
| AbuseIPDB confidence >= 80 | 90 |
| AbuseIPDB confidence >= 50 | 70 |
| AbuseIPDB confidence >= 25 | 50 |
| Shodan vulns field is populated | 55 |
| No conditions matched | 5 |

## Shodan Note

The Shodan host lookup endpoint (`/shodan/host/{ip}`) requires a Shodan Membership. To test without a paid key, replace the Shodan HTTP Request agent with an Event Transform agent returning empty `ports` and `vulns` fields. The enrichment score will derive entirely from AbuseIPDB and route correctly.

## Files

| File | Description |
|---|---|
| `story.json` | Tines story export (requires credentials) |
| `story.yaml` | YAML format for readability |
