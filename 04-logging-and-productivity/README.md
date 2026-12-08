# 04 — Logging, Traffic Analysis & Productivity

During long engagements, catching subtle anomalies—like a blind SQLi delay, a high-value parameter buried in traffic, or an extension-generated request that triggered a `500`—requires better observability than Burp's default HTTP History. These extensions supercharge visibility and PoC reporting.

## Included Extensions

| Extension | Edition | Install Source | Best For |
| :--- | :--- | :--- | :--- |
| [Logger++](./logger-plus-plus.md) | Community + Pro | BApp Store | Full traffic logging, regex filtering & CSV/JSON export |
| [HUNT](./hunt.md) | Community + Pro | GitHub (Manual) | Passive highlighting of IDOR, SQLi, SSRF, and LFI params |
| [Request Timer](./request-timer.md) | Community + Pro | BApp Store | Precise response timing for blind SQLi & side-channels |
| [Copy as Python-Requests](./copy-as-python-requests.md) | Community + Pro | BApp Store | Instant Python PoC script generation from Burp requests |

## Recommended Productivity Workflow

1. **Enable Logger++** scoped to your target so even extension-generated traffic (Autorize, Param Miner, Intruder) is searchable.
2. **Keep HUNT running passively** to spot high-risk parameter names (`url=`, `file=`, `template=`, `account_id=`) without manual grepping.
3. **Use Request Timer** whenever testing time-based blind SQLi or user-enumeration timing leaks.
4. **Export clean PoCs** with **Copy as Python-Requests** for bug bounty reports or pentest deliverables.
