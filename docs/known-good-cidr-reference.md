# Known-Good CIDR Reference

This document covers the prefix table used by the Phase 1 known-good pre-filter story. Each entry is independently verifiable using the source URL listed. The table is conservative by design: it only includes ranges where the provider owns the entire block at the stated prefix boundary.

## Methodology

The Phase 1 story uses `STARTS_WITH(source_ip, "prefix")` to evaluate each entry. This function anchors the match to the beginning of the IP string, which means:

- A prefix of `"20."` matches `20.0.0.0` through `20.255.255.255` and nothing else.
- A prefix of `"13.107."` matches `13.107.0.0` through `13.107.255.255` and nothing else.
- A prefix of `"8.8.8."` matches `8.8.8.0` through `8.8.8.255` and nothing else.

Every prefix in the table maps exactly to a published, provider-owned block at the /8, /16, or /24 level. No prefix is included where the provider owns only a subnet within the stated boundary.

## Phase 2 Coverage

Cloudflare, Akamai, Okta, and Zscaler do not publish contiguous /8 or /16 blocks, so they cannot be represented safely in the STARTS_WITH table. The Phase 2 story covers them using `ipinfo.io` org name matching, which is accurate regardless of CIDR alignment.

## Prefix Table

| Prefix | CIDR Range | Provider | Service | Source |
|---|---|---|---|---|
| `20.` | 20.0.0.0/8 | Microsoft | Azure global | [ARIN NET-20-0-0-0-1](https://search.arin.net/rdap/ip/20.0.0.0) |
| `40.` | 40.0.0.0/8 | Microsoft | Azure global | [ARIN NET-40-0-0-0-1](https://search.arin.net/rdap/ip/40.0.0.0) |
| `13.107.` | 13.107.0.0/16 | Microsoft | O365 and Teams | [Microsoft 365 endpoints JSON](https://endpoints.office.com/endpoints/worldwide) |
| `52.112.` | 52.112.0.0/16 | Microsoft | Teams media relay | [Microsoft 365 endpoints JSON](https://endpoints.office.com/endpoints/worldwide) |
| `52.113.` | 52.113.0.0/16 | Microsoft | Teams media relay | [Microsoft 365 endpoints JSON](https://endpoints.office.com/endpoints/worldwide) |
| `52.114.` | 52.114.0.0/16 | Microsoft | Teams media relay | [Microsoft 365 endpoints JSON](https://endpoints.office.com/endpoints/worldwide) |
| `52.115.` | 52.115.0.0/16 | Microsoft | Teams media relay | [Microsoft 365 endpoints JSON](https://endpoints.office.com/endpoints/worldwide) |
| `8.8.8.` | 8.8.8.0/24 | Google | Public DNS | [Google DNS FAQ](https://developers.google.com/speed/public-dns/faq) |
| `8.8.4.` | 8.8.4.0/24 | Google | Public DNS | [Google DNS FAQ](https://developers.google.com/speed/public-dns/faq) |
| `13.32.` | 13.32.0.0/16 | AWS | CloudFront (part of 13.32.0.0/15) | [AWS IP ranges JSON](https://ip-ranges.amazonaws.com/ip-ranges.json) |
| `13.33.` | 13.33.0.0/16 | AWS | CloudFront (part of 13.32.0.0/15) | [AWS IP ranges JSON](https://ip-ranges.amazonaws.com/ip-ranges.json) |
| `13.35.` | 13.35.0.0/16 | AWS | CloudFront | [AWS IP ranges JSON](https://ip-ranges.amazonaws.com/ip-ranges.json) |
| `54.182.` | 54.182.0.0/16 | AWS | CloudFront | [AWS IP ranges JSON](https://ip-ranges.amazonaws.com/ip-ranges.json) |
| `54.192.` | 54.192.0.0/16 | AWS | CloudFront | [AWS IP ranges JSON](https://ip-ranges.amazonaws.com/ip-ranges.json) |
| `54.230.` | 54.230.0.0/16 | AWS | CloudFront | [AWS IP ranges JSON](https://ip-ranges.amazonaws.com/ip-ranges.json) |
| `64.252.` | 64.252.0.0/16 | AWS | CloudFront | [AWS IP ranges JSON](https://ip-ranges.amazonaws.com/ip-ranges.json) |
| `99.86.` | 99.86.0.0/16 | AWS | CloudFront | [AWS IP ranges JSON](https://ip-ranges.amazonaws.com/ip-ranges.json) |
| `108.156.` | 108.156.0.0/16 | AWS | CloudFront (part of 108.156.0.0/14) | [AWS IP ranges JSON](https://ip-ranges.amazonaws.com/ip-ranges.json) |
| `108.157.` | 108.157.0.0/16 | AWS | CloudFront (part of 108.156.0.0/14) | [AWS IP ranges JSON](https://ip-ranges.amazonaws.com/ip-ranges.json) |
| `108.158.` | 108.158.0.0/16 | AWS | CloudFront (part of 108.156.0.0/14) | [AWS IP ranges JSON](https://ip-ranges.amazonaws.com/ip-ranges.json) |
| `108.159.` | 108.159.0.0/16 | AWS | CloudFront (part of 108.156.0.0/14) | [AWS IP ranges JSON](https://ip-ranges.amazonaws.com/ip-ranges.json) |
| `130.176.` | 130.176.0.0/16 | AWS | CloudFront | [AWS IP ranges JSON](https://ip-ranges.amazonaws.com/ip-ranges.json) |
| `143.204.` | 143.204.0.0/16 | AWS | CloudFront | [AWS IP ranges JSON](https://ip-ranges.amazonaws.com/ip-ranges.json) |

## How to Verify an Entry

1. Open the source URL for the provider you want to verify.
2. For AWS: download `ip-ranges.amazonaws.com/ip-ranges.json` and filter for `"service": "CLOUDFRONT"`. Confirm the listed prefix appears in the `ip_prefix` field.
3. For Microsoft: download the endpoints JSON from `endpoints.office.com/endpoints/worldwide` and confirm the listed range appears under the relevant service ID.
4. For Google DNS: the two /24 blocks (8.8.8.0/24 and 8.8.4.0/24) are documented directly in the Google Public DNS FAQ.
5. For ARIN records: the linked RDAP URLs return the registered block holder. Confirm the organization field matches the provider listed.

## How to Add an Entry

1. Identify the provider-published IP ranges document.
2. Check whether the range aligns to a /8, /16, or /24 boundary. If it does not, the entry belongs in Phase 2 only (ipinfo.io org matching).
3. Add a row to this table with the prefix, CIDR notation, provider, service description, and source URL.
4. Add the corresponding `STARTS_WITH` check to the Check Known Good CIDR agent in the Phase 1 story.
5. Add the prefix to the `org_formula` and `range_formula` output fields so matched_org and matched_range populate correctly.
6. Commit the story JSON, YAML, and this reference doc together so they stay in sync.

## Last Verified

2026-07-03
