# 01 — Recon, Discovery & JS/Endpoint Mining

Before testing for injections or broken access control, you need full visibility into hidden parameters, undocumented API routes, JavaScript secrets, and backend routing behavior. The extensions in this category turn passive browsing and specification files into actionable attack surface.

## Included Extensions

| Extension | Edition | Install Source | Best For |
| :--- | :--- | :--- | :--- |
| [Param Miner](./param-miner.md) | Community + Pro | BApp Store | Hidden parameters & unkeyed headers |
| [JS Miner](./js-miner.md) | Community + Pro | BApp Store | Secrets, endpoints, source maps & DOM sinks |
| [GAP (Get All Parameters)](./gap-get-all-parameters.md) | Community + Pro | BApp Store / GitHub | Custom wordlists & parameter extraction |
| [BurpJSLinkFinder](./burp-js-link-finder.md) | Community + Pro | GitHub (Manual) | Passive endpoint discovery from JS files |
| [OpenAPI Parser](./openapi-parser.md) | Community + Pro | BApp Store | Turning Swagger/OpenAPI specs into requests |
| [Collaborator Everywhere](./collaborator-everywhere.md) | **Pro Only** | BApp Store | Passive OOB header injection for blind SSRF |

## Recommended Recon Workflow

1. **Set Target Scope** in Burp first so passive miners do not index third-party CDNs or analytics domains.
2. **Browse the Application** with **JS Miner** and **BurpJSLinkFinder** active to collect hidden API paths and hardcoded tokens.
3. **Import API Specs** (if `/swagger.json` or `/openapi.yaml` is exposed) using **OpenAPI Parser** to populate your Site Map.
4. **Run Param Miner** on high-value endpoints (login, redirects, cached pages) to uncover unkeyed headers and hidden query parameters.
5. **Extract Custom Wordlists** via **GAP** from all collected responses for targeted Intruder or Turbo Intruder fuzzing.
