# Phase 1 - Offline Mock Setup

All three stories in this phase run with no external API calls and no credentials. Intelligence is implemented as deterministic inline logic using Tines Event Transform agents and Tines formula syntax.

## Stories

| Folder | Story | Entry Agent Type |
|---|---|---|
| `01-phishing-response/` | Phishing Response Automation | WebhookAgent |
| `02-alert-enrichment/` | Alert Enrichment Pipeline | WebhookAgent |
| `03-incident-triage/` | Incident Auto-Triage | WebhookAgent |

## How Mock Scoring Works

Each story assigns a risk or threat score inside a single Event Transform agent. The scoring rules use nested `=IF(CONTAINS(...))` Tines formula expressions:

- A source IP starting with `185.` scores 82 (a CIDR range associated with VPS and bulletproof hosting infrastructure commonly seen in threat actor campaigns).
- An attachment with a `.ps1` or `.vbs` extension scores 92 (a high-confidence indicator of script-based malware delivery).
- A subject line containing "urgent" or "verify your account" scores 62 (below the routing threshold; social engineering signals alone fall short of the escalation cutoff).

Scores are integers on a 0-100 scale. Events scoring >= 70 route to the high-risk action agent. Events below 70 route to the benign or monitoring path.

## Limitations

- The mock IP-to-country and IP-to-ASN tables cover a small set of representative CIDR prefixes. They approximate a subset of real geo-IP coverage.
- String matching on subjects and URLs will produce false negatives for novel phrasing. This is expected behavior for a mock intelligence layer.
- No deduplication or rate limiting is implemented at this stage.
