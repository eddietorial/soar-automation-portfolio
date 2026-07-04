# Architecture Overview

## System Design

All three workflows share the same structural pattern across both phases:

```
Webhook Receiver
      |
      v
Field Parser / IOC Extractor
      |
      v
Intelligence Layer
(mock inline OR real API calls)
      |
      v
Score Evaluator / Result Aggregator
      |
     / \
    /   \
High   Low
Risk   Risk
  |      |
  v      v
Action  Action
Agent   Agent
```

The intelligence layer is the only component that differs between Phase 1 and Phase 2. The agents above and below it stay structurally identical, making Phase 2 stories auditable, self-contained upgrades.

## Agent Type Reference

| Agent Type | Role in These Stories |
|---|---|
| `Agents::WebhookAgent` | Entry point. Receives JSON payloads from SIEM, email gateway, or simulated alert generators. |
| `Agents::EventTransformationAgent` | Parses fields, runs inline scoring logic, builds output records. The workhorse of Phase 1. |
| `Agents::TriggerAgent` | Conditional router. Splits the event path based on numeric thresholds or regex rules. |
| `Agents::HTTPRequestAgent` | Calls external APIs. Used in Phase 2 stories only. |

## Tines Syntax Reference

Agent field references use double-bracket notation:

```
<<agent_name.field>>
<<agent_name.body.nested.field>>
```

Computed fields use the `=` prefix with Tines formula functions:

```
=IF(CONTAINS(extract_iocs.source_ip, "185."), 82, 10)
=IF(OR(CONTAINS(f1, "a"), CONTAINS(f1, "b")), "match", "no_match")
```

Credentials are referenced as:

```
<<CREDENTIAL.credential_name>>
```

## Scoring Model

Each project produces a single integer score (0-100) before the routing step:

- **Phishing Response**: `risk_score` based on attachment extensions, URL shorteners, source IP ranges, and subject keywords.
- **Alert Enrichment**: `threat_score` (Phase 1) or `enrichment_score` (Phase 2) based on AbuseIPDB confidence and Shodan vulnerability data.
- **Incident Triage**: Routes by `severity` field (Phase 1) or combines severity with `vt_malicious_count` (Phase 2).

All routing decisions use a threshold of **>= 70** for the high-risk path.


## Known-Good Pre-filter Position

The pre-filter story sits upstream of the alert enrichment pipeline. It receives the same webhook payload format and produces two exit paths:

```
Incoming Alert
      |
      v
Known-Good Pre-filter
      |
     / \
  match  no match
     |      |
  Close   Forward to
  Alert   02-alert-enrichment
```

A matched alert exits with `disposition: closed_known_good` and requires no further processing. An unmatched alert exits as a complete payload ready to submit to the Receive SIEM Alert webhook in the enrichment story.

Running the pre-filter first means AbuseIPDB and Shodan calls are never made for Microsoft, Google, and CDN traffic. For environments with high volumes of cloud-infrastructure alerts, this reduces both API costs and analyst queue depth.

## Error Handling Strategy

Phase 2 stories capture API failures and keep the flow running:

1. Both API calls branch from the same upstream agent so they execute as close to in parallel as Tines allows.
2. The Evaluate/Aggregate agent reads the HTTP status of each call alongside the response body.
3. When a call returns a non-200 status, the relevant fields fall back to empty or default values.
4. The `api_errors` field in the output records which APIs failed, giving the analyst full visibility.
5. The routing score falls to a conservative mid-range value when an API is unavailable, preserving analyst visibility on both paths.
