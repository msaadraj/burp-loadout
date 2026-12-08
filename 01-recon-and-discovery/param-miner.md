# Param Miner

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Java (Built-in) |
| **Category** | Recon, Discovery & JS/Endpoint Mining |

## What It Does
Param Miner identifies hidden, unlinked query parameters, body parameters, cookies, and HTTP headers by brute-forcing thousands of candidates efficiently using binary-search-style multi-parameter packing. It is specifically engineered to detect inputs that alter server responses or trigger web cache poisoning.

## Where to Use (Attack Surface)
- **Cached endpoints** behind CDNs (Cloudflare, Akamai, CloudFront, Varnish) to find unkeyed headers or parameters.
- **Authentication, password reset, and redirect endpoints** to uncover debug flags (`debug=true`, `admin=1`) or redirect parameters (`next`, `redirect_uri`).
- **Reverse-proxied microservices** where internal headers (`X-Forwarded-Host`, `X-Original-URL`, `X-Rewrite-URL`) may be trusted.

## Why Use It
Standard Intruder parameter fuzzing sends one parameter per request, which is slow and noisy (and throttled in Community Edition). Param Miner packs dozens of parameters into a single request and uses response-diffing heuristics to pinpoint the exact parameter that changed the response—making it orders of magnitude faster and stealthier.

## How to Configure & Use
1. Install **Param Miner** from the **BApp Store**.
2. Right-click a target request in **Proxy** or **Repeater** and select **Extensions > Param Miner > Guess params**.
3. Choose the attack type:
   - **Guess GET/POST/Cookie params** for hidden application logic inputs.
   - **Guess headers** (or **Guess everything**) for cache poisoning and routing bugs.
4. Leave **Add dynamic cachebuster** enabled when testing cached pages so you do not poison live users during discovery.
5. Monitor **Extensions > Output** (in Community) or **Target > Issue activity** (in Pro) for confirmed parameter findings.

## Real-World Bug Bounty / Pentest Scenario
On a target homepage served through a CDN, you right-click `GET /` and run **Param Miner > Guess headers**. Param Miner discovers that `X-Forwarded-Host` is unkeyed by the cache and reflected inside `<script src="https://[HOST]/app.js">` in the HTML response. By sending a single request with `X-Forwarded-Host: attacker.com` without a cachebuster, you poison the CDN cache and achieve stored XSS for every visitor hitting `/`.
