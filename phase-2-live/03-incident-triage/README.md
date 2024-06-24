# Incident Auto-Triage - Phase 2 Live

## Overview

Adds a VirusTotal file hash lookup between incident parsing and triage routing. The verdict from VirusTotal feeds into the routing logic alongside the severity field. When VT confirms malware on a medium or low severity incident, the `severity_upgraded` field is set to `true` in the output record.

## Credentials Required

| Credential Name | Purpose |
|---|---|
| `virustotal_api_key` | Look up the file hash against all VT engines |

## vt_verdict Values

| VT Malicious Count | vt_verdict |
|---|---|
| >= 10 | confirmed_malware |
| 3-9 | suspicious |
| 0-2 | clean |
| HTTP 404 | hash_not_found |
| non-200, non-404 | api_error |

## Severity Upgrade

The `severity_upgraded` field is informational. Triage routing still uses the original severity field for path selection. Its value is intended for analyst notes or ticketing fields that track automated severity changes.

## Sample Payload

```json
{
  "incident_id": "INC-2024-0091",
  "title": "Suspicious Binary Executed on Server",
  "severity": "medium",
  "category": "malware",
  "file_hash": "44d88612fea8a8f36de82e1278abb02f",
  "source_system": "Microsoft Defender for Endpoint",
  "affected_assets": ["srv-app-02"],
  "reporter": "mde_automated",
  "created_at": "2024-06-22T14:20:00Z"
}
```

When VirusTotal returns >= 10 malicious detections, `severity_upgraded` is `true` and the event routes to Triage Critical Escalate Immediately via the Is Critical or VT Confirmed Malware trigger.

## Files

| File | Description |
|---|---|
| `story.json` | Tines story export (requires credentials) |
| `story.yaml` | YAML format for readability |
