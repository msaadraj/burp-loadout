# 03 — Injection, Fuzzing & Request Smuggling

Default Burp Intruder is heavily throttled in Community Edition and lacks single-packet race condition capabilities, while standard encoding menus struggle against modern WAFs. These extensions unlock high-speed fuzzing, dynamic payload obfuscation, HTTP smuggling, and deeper active checks.

## Included Extensions

| Extension | Edition | Install Source | Best For |
| :--- | :--- | :--- | :--- |
| [Turbo Intruder](./turbo-intruder.md) | Community + Pro | BApp Store | High-speed fuzzing & race condition attacks |
| [Hackvertor](./hackvertor.md) | Community + Pro | BApp Store | Nested encoding/obfuscation tags for WAF bypass |
| [HTTP Request Smuggler](./http-request-smuggler.md) | Community + Pro | BApp Store | Detecting CL.TE, TE.CL, and HTTP/2 smuggling |
| [ActiveScan++](./activescan-plus-plus.md) | **Pro Only** | BApp Store | Host header, XML, & edge-case active scanner checks |

## Recommended Testing Workflow

1. **Test Race Conditions & High-Speed Fuzzing** on coupons, OTPs, and balance transfers using **Turbo Intruder** (`single-packet attack`).
2. **Bypass WAFs & Input Filters** in Repeater by wrapping payloads in **Hackvertor** tags (e.g., `<@hex_entities>`, `<@unicode_escape>`).
3. **Probe Reverse Proxies & CDNs** with **HTTP Request Smuggler** on critical endpoints.
4. **Augment Pro Scans** with **ActiveScan++** when running targeted active audits.
