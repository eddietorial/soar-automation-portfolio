# SOAR Automation Portfolio

Three Security Orchestration, Automation, and Response (SOAR) workflows built in Tines, organized into two phases. Phase 1 runs entirely offline using deterministic inline logic. Phase 2 connects the same story structures to real threat intelligence APIs.

## Repository Structure

```
soar-automation-portfolio/
├── docs/
│   ├── architecture.md     # System design and data flow
│   ├── setup.md            # Import and credential setup guide
│   └── metrics.md          # Detection coverage and SLA targets
├── phase-1-mock/
│   ├── 01-phishing-response/
│   ├── 02-alert-enrichment/
│   └── 03-incident-triage/
└── phase-2-live/
    ├── 01-phishing-response/
    ├── 02-alert-enrichment/
    └── 03-incident-triage/
```

## Projects

| # | Project | Phase 1 Logic | Phase 2 APIs |
|---|---------|--------------|--------------|
| 1 | Phishing Response Automation | Inline IOC scoring, quarantine mock | VirusTotal URL scan, AbuseIPDB IP check |
| 2 | Alert Enrichment Pipeline | Inline geo/ASN/threat intel | AbuseIPDB reputation, Shodan host lookup |
| 3 | Incident Auto-Triage | Deterministic severity routing | VirusTotal file hash classification |
| 4 | Known-Good Pre-filter | STARTS_WITH aligned CIDR table | ipinfo.io org name matching |

## Design Principles

- Each story is self-contained and importable as a standalone Tines JSON export.
- Phase 1 stories use only Event Transform and Trigger agents. They run with no credentials and no network access.
- Phase 2 stories add HTTP Request agents pointing to real APIs. The Evaluate and Aggregate agents handle API failures gracefully; the flow continues with whatever data is available.
- Agent references use Tines double-bracket syntax: `<<agent_name.field>>`.
- Conditional scoring uses Tines formula syntax: `=IF(CONTAINS(...), value, fallback)`.
- Risk and enrichment scores are integers on a 0-100 scale. The routing threshold is 70 across all three projects, keeping the decision logic auditable in one place.

## Quickstart

1. Open Tines and navigate to your Stories list.
2. Click "New Story" then "Import".
3. Upload the `story.json` file from any project folder.
4. For Phase 1 stories: send a test webhook payload (see each project README for a sample).
5. For Phase 2 stories: add the required credentials first (see `docs/setup.md`).

## Author

[eddietorial](https://github.com/eddietorial)

## License

MIT
