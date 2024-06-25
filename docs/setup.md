# Setup Guide

## Prerequisites

- A Tines account (free tier works for all Phase 1 stories and Phase 2 testing)
- API keys for Phase 2 stories (see sections below)
- A tool for sending test webhooks: curl, Postman, or Insomnia

## Importing a Story

1. Log in to Tines.
2. Click "New Story" in your Stories list.
3. In the story editor, open the options menu and select "Import".
4. Upload the `story.json` file from the project folder you want to test.
5. Tines will create all agents and links automatically.
6. Click the WebhookAgent to copy your webhook URL.

Both `story.json` and `story.yaml` contain identical story data. Tines imports from JSON. The YAML file is included for readability and version control diffs.

## Sending a Test Payload

### Phishing Response

```bash
curl -X POST "YOUR_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "sender_email": "billing@paypa1-secure.com",
    "subject": "Your account has been suspended - verify now",
    "urls": ["https://bit.ly/3xFakeLink", "https://paypa1-secure.com/login"],
    "source_ip": "185.220.101.45",
    "attachments": ["invoice.pdf.exe"],
    "received_at": "2024-06-15T10:22:00Z"
  }'
```

### Alert Enrichment

```bash
curl -X POST "YOUR_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "alert_id": "SIEM-2024-00142",
    "rule_name": "Repeated SSH Authentication Failure",
    "source_ip": "185.220.101.45",
    "destination_ip": "10.0.1.55",
    "destination_port": "22",
    "protocol": "TCP",
    "event_count": 847,
    "first_seen": "2024-06-15T09:00:00Z",
    "last_seen": "2024-06-15T10:15:00Z"
  }'
```

### Incident Triage

```bash
curl -X POST "YOUR_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "incident_id": "INC-2024-0089",
    "title": "Ransomware Binary Detected on Workstation",
    "severity": "critical",
    "category": "malware",
    "file_hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "source_system": "CrowdStrike Falcon",
    "affected_assets": ["ws-finance-04", "ws-finance-07"],
    "reporter": "edr_automated",
    "created_at": "2024-06-15T11:05:00Z"
  }'
```

## Adding API Credentials (Phase 2)

Tines stores credentials under Settings > Credentials. Stories reference them as `<<CREDENTIAL.name>>`.

### VirusTotal

1. Sign up at https://www.virustotal.com and navigate to your API key page.
2. In Tines: Settings > Credentials > New Credential.
3. Name: `virustotal_api_key`, Type: Text, Value: your API key.
4. The free tier allows 4 lookups per minute. Phase 2 stories make 1 call per event.

### AbuseIPDB

1. Sign up at https://www.abuseipdb.com and generate an API key.
2. In Tines: Settings > Credentials > New Credential.
3. Name: `abuseipdb_api_key`, Type: Text, Value: your API key.
4. The free tier allows 1,000 checks per day.

### Shodan

1. Sign up at https://www.shodan.io.
2. In Tines: Settings > Credentials > New Credential.
3. Name: `shodan_api_key`, Type: Text, Value: your API key.
4. The host lookup endpoint (`/shodan/host/{ip}`) requires a Shodan Membership ($49/year). To test the enrichment story without a paid key, replace the Shodan HTTP Request agent with an Event Transform agent returning empty `ports` and `vulns` fields. The enrichment score will derive entirely from AbuseIPDB and route correctly.

## Webhook Secret

Each WebhookAgent has a `secret` field set to `REPLACE_WITH_WEBHOOK_SECRET`. Replace this with a random string and append it as a query parameter when testing: `?secret=YOUR_SECRET`.
