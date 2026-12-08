# Burp Suite Extensions Field Guide

A practical, no-code reference manual for **bug bounty hunters** and **web application penetration testers** covering the most impactful **Burp Suite Community Edition** and **Professional Edition** extensions.

Instead of listing dozens of rarely used plugins, this guide focuses on **21 battle-tested extensions** organized by testing phase—explaining **where** to deploy each one, **why** it outperforms default Burp tooling, **how** to configure it safely, and **real-world exploitation scenarios**.

---

## Repository Structure

| Directory | Testing Phase | Focus Areas |
| :--- | :--- | :--- |
| [`01-recon-and-discovery/`](./01-recon-and-discovery/README.md) | Recon & Attack Surface Mapping | Hidden parameters, JS secret/endpoint mining, OpenAPI specs, passive OOB leaks |
| [`02-access-control-and-auth/`](./02-access-control-and-auth/README.md) | Authorization & Session Security | IDOR/BOLA automation, multi-role matrices, JWT attacks, SAML/SSO testing |
| [`03-injection-and-fuzzing/`](./03-injection-and-fuzzing/README.md) | Fuzzing, Smuggling & Active Checks | High-speed race conditions, WAF bypass encoding, HTTP request smuggling, scanner add-ons |
| [`04-logging-and-productivity/`](./04-logging-and-productivity/README.md) | Traffic Analysis & Workflow | Regex traffic logging, passive vuln hints, timing analysis, PoC script generation |
| [`05-api-graphql-and-uploads/`](./05-api-graphql-and-uploads/README.md) | Modern API & Parser Surfaces | GraphQL introspection, file upload bypasses, JSON-to-XML XXE conversion |
| [`templates/`](./templates/extension-template.md) | Contribution Standard | Standard template used for every extension write-up |

---

## Master Comparison Matrix (Community vs. Pro)

| Extension | Category | Edition | Install Source | Runtime / Dependencies | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [Param Miner](./01-recon-and-discovery/param-miner.md) | Recon & Discovery | Community + Pro | BApp Store | Java (Built-in) | Hidden parameter & unkeyed header discovery (Cache Poisoning, SSRF) |
| [JS Miner](./01-recon-and-discovery/js-miner.md) | Recon & Discovery | Community + Pro | BApp Store | Java (Built-in) | Secrets, API routes, source maps, and DOM sinks in JS |
| [GAP](./01-recon-and-discovery/gap-get-all-parameters.md) | Recon & Discovery | Community + Pro | BApp Store / GitHub | Jython 2.7 | Custom wordlists, endpoints, and parameters from responses |
| [BurpJSLinkFinder](./01-recon-and-discovery/burp-js-link-finder.md) | Recon & Discovery | Community + Pro | GitHub (Manual) | Jython 2.7 | Passive endpoint extraction from JavaScript files |
| [OpenAPI Parser](./01-recon-and-discovery/openapi-parser.md) | Recon & Discovery | Community + Pro | BApp Store | Java (Built-in) | Importing Swagger/OpenAPI specs into Repeater/Target |
| [Collaborator Everywhere](./01-recon-and-discovery/collaborator-everywhere.md) | Recon & Discovery | **Pro Only** | BApp Store | Java + Burp Collaborator | Passive OOB header injection for blind SSRF & routing leaks |
| [Autorize](./02-access-control-and-auth/autorize.md) | Access Control & Auth | Community + Pro | BApp Store | Jython 2.7 | Automated IDOR, BOLA, and privilege escalation testing |
| [Auth Analyzer](./02-access-control-and-auth/auth-analyzer.md) | Access Control & Auth | Community + Pro | BApp Store | Java (Built-in) | Multi-role authorization matrix & dynamic token extraction |
| [JWT Editor](./02-access-control-and-auth/jwt-editor.md) | Access Control & Auth | Community + Pro | BApp Store | Java (Built-in) | JWT tampering, `alg=none`, key confusion, and brute-force |
| [SAML Raider](./02-access-control-and-auth/saml-raider.md) | Access Control & Auth | Community + Pro | BApp Store | Java (Built-in) | SAML assertion manipulation & XML Signature Wrapping (XSW) |
| [Turbo Intruder](./03-injection-and-fuzzing/turbo-intruder.md) | Injection & Fuzzing | Community + Pro | BApp Store | Java + Python scripts | High-speed fuzzing & single-packet race condition attacks |
| [Hackvertor](./03-injection-and-fuzzing/hackvertor.md) | Injection & Fuzzing | Community + Pro | BApp Store | Java (Built-in) | Dynamic nested encoding/obfuscation tags for WAF bypass |
| [HTTP Request Smuggler](./03-injection-and-fuzzing/http-request-smuggler.md) | Injection & Fuzzing | Community + Pro | BApp Store | Java (Built-in) | Detecting CL.TE, TE.CL, TE.TE, and HTTP/2 smuggling |
| [ActiveScan++](./03-injection-and-fuzzing/activescan-plus-plus.md) | Injection & Fuzzing | **Pro Only** | BApp Store | Jython 2.7 + Pro Scanner | Extending active scanner with host header, XML, & edge checks |
| [Logger++](./04-logging-and-productivity/logger-plus-plus.md) | Logging & Productivity | Community + Pro | BApp Store | Java (Built-in) | Full traffic logging, regex filtering, and CSV/JSON export |
| [HUNT](./04-logging-and-productivity/hunt.md) | Logging & Productivity | Community + Pro | GitHub (Manual) | Jython 2.7 | Highlighting high-value parameters (IDOR, SQLi, SSRF, LFI) |
| [Request Timer](./04-logging-and-productivity/request-timer.md) | Logging & Productivity | Community + Pro | BApp Store | Java (Built-in) | Measuring exact response times for blind SQLi & timing attacks |
| [Copy as Python-Requests](./04-logging-and-productivity/copy-as-python-requests.md) | Logging & Productivity | Community + Pro | BApp Store | Java (Built-in) | Instant PoC exploit script generation from Repeater/Proxy |
| [InQL](./05-api-graphql-and-uploads/inql.md) | Modern API & Uploads | Community + Pro | BApp Store | Jython 2.7 | GraphQL introspection, query templates, and schema auditing |
| [Upload Scanner](./05-api-graphql-and-uploads/upload-scanner.md) | Modern API & Uploads | Community + Pro | BApp Store | Jython 2.7 | Automated file upload bypasses (polyglots, MIME, extensions) |
| [Content Type Converter](./05-api-graphql-and-uploads/content-type-converter.md) | Modern API & Uploads | Community + Pro | BApp Store | Java (Built-in) | Converting JSON requests to XML to test for XXE & parser bugs |

---

## Day-1 Must-Have Starter Pack

If you are setting up a fresh Burp Suite profile for a new engagement or bug bounty program, install these **6 core extensions** first:

1. **Logger++** — Gives Community Edition full traffic logging and Pro users powerful regex filtering.
2. **Autorize** — Catches IDORs and broken access control passively while you browse normally.
3. **Param Miner** — Uncovers hidden parameters and cache-poisoning headers you would never see in Proxy.
4. **Turbo Intruder** — Bypasses Community Intruder throttling and enables single-packet race conditions.
5. **JWT Editor** — Essential for almost every modern REST/SPA/mobile backend.
6. **Hackvertor** — Saves hours when testing encoded payloads and WAF bypasses inside Repeater.

---

## Prerequisites & Setup Notes

- **Jython 2.7 (Standalone JAR):** Required for Python-based extensions (`Autorize`, `GAP`, `BurpJSLinkFinder`, `HUNT`, `ActiveScan++`, `InQL`, `Upload Scanner`). Download `jython-standalone-2.7.x.jar` and set the path under **Extensions > Extensions settings > Python environment**.
- **Scope Discipline:** Passive extensions (`JS Miner`, `Logger++`, `Collaborator Everywhere`, `HUNT`) can consume significant RAM or send unintended traffic if left unrestricted. Always configure **Target > Scope** before enabling passive or active extensions.
- **Manual GitHub Installs:** For extensions not on the BApp Store (like `BurpJSLinkFinder` or `HUNT`), download the `.py` or `.jar` from the official repository and load it via **Extensions > Installed > Add**.
