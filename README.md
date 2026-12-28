# AI Vendor Ledger

Independent, append-only public digest index tracking Terms of Service, Privacy Policies, and Data Processing Addenda (DPAs) across major AI vendors.

- **Live Ledger:** https://aivendorledger.org/
- **JSON Feed:** https://aivendorledger.org/api/latest.json
- **RSS Feed (Verified Changes):** https://aivendorledger.org/changes.xml

## Design Principles
- **Digest-only:** Records HTTP status, redirect chains, byte length, UTC timestamps, and SHA-256 hashes. No full-text republication or scraping behind logins.
- **Per-source hash chains:** Every snapshot links to the previous entry for that `canonical_key` via `prev_hash` and `row_hash`.
- **Honest error handling:** WAF blocks (`blocked_waf`) and HTTP/network errors explicitly log `sha256: null` and `changed: false` instead of false positives.
- **Machine-readable:** Pull-based JSON and RSS feeds for GRC, TPRM, Slack, Teams, or SIEM workflows.

## Disclaimer & Contact
Informational metadata and cryptographic digests only; no legal advice or vendor affiliation.  
Corrections or public source suggestions: `ops@aivendorledger.org`
