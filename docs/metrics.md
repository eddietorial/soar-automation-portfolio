# Coverage and SLA Metrics

## Response SLA Targets

| Triage Tier | Severity | Target Response Time |
|---|---|---|
| P1 | Critical | 15 minutes |
| P2 | High | 60 minutes |
| P3 | Medium | 8 hours (480 minutes) |
| P4 | Low / Benign | Next business day |

SLA targets are embedded in the triage output payloads as `response_sla_minutes`, making them machine-readable for downstream ticketing or escalation systems.

## Detection Logic Coverage

### Phishing Response

| Indicator Type | Phase 1 Detection | Phase 2 Detection |
|---|---|---|
| URL shortener links | String match on known shortener domains | VirusTotal URL scan result |
| Suspicious file attachments | Extension pattern match (.exe, .vbs, .ps1) | Extension match + VT scan |
| High-risk source IP | Prefix match on known bad CIDR blocks | AbuseIPDB confidence score |
| Social engineering subject lines | Keyword match (urgent, suspended, verify) | Keyword match (no API covers this) |

### Alert Enrichment

| Data Point | Phase 1 Source | Phase 2 Source |
|---|---|---|
| Country | Inline prefix-to-country table | AbuseIPDB countryCode |
| ASN | Inline prefix-to-ASN table | AbuseIPDB isp field + Shodan org |
| Abuse reports | Not available | AbuseIPDB totalReports |
| Open ports | Not available | Shodan ports array |
| Known CVEs | Not available | Shodan vulns array |

### Incident Triage

| Factor | Phase 1 | Phase 2 |
|---|---|---|
| Severity routing | Direct field match | Direct field match |
| File reputation | Not available | VirusTotal malicious vendor count |
| Severity upgrade | Not available | Auto-upgrade when VT confirms malware on medium/low |

## Score Threshold Rationale

The routing threshold of 70 reflects three observable score bands:

- Scores below 40 represent events with no matching threat indicators: noise or very low-confidence signals.
- Scores between 40 and 69 represent single-indicator matches that warrant monitoring but fall below the escalation threshold.
- Scores at or above 70 represent strong indicator matches or confirmed threat intelligence hits that justify P1 or P2 treatment.

Adjusting the threshold is a one-field change in each TriggerAgent rule and has no effect on the upstream scoring logic.

## Graceful Degradation

When a Phase 2 API call fails, the enrichment score is set to 50 (midrange). This produces three consistent outcomes:

- The event surfaces in the analyst queue with a mid-range score.
- Escalation requires confirmed evidence before triggering.
- The analyst receives the alert with `api_errors` populated, making the partial data status visible in the output record.
