# JS Miner

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Java (Built-in) |
| **Category** | Recon, Discovery & JS/Endpoint Mining |

## What It Does
JS Miner passively inspects JavaScript, JSON, and HTML responses passing through Burp to detect hardcoded secrets (API keys, AWS credentials, tokens), exposed `.map` source map files, hidden API endpoints, and potential DOM-based XSS sinks.

## Where to Use (Attack Surface)
- **Single Page Applications (SPAs)** built with React, Angular, Vue, or Next.js that bundle backend routes and config objects into client-side JS.
- **Public marketing sites and portals** that accidentally ship `.js.map` files or staging API keys.
- **Third-party integrations** where OAuth client secrets or cloud storage keys are embedded in frontend scripts.

## Why Use It
Burp Community does not include an automated passive scanner for JS secrets or source maps, and even Burp Pro's default passive checks miss many modern API key formats and frontend route patterns. JS Miner runs in pure Java (no Jython required) and aggregates findings cleanly in one dedicated tab.

## How to Configure & Use
1. Install **JS Miner** from the **BApp Store**.
2. Set your **Target > Scope** strictly to your engagement domains to avoid scanning external CDN libraries (like Google Analytics or jQuery).
3. Browse through the application normally so Proxy captures all JS bundles.
4. Open the **JS Miner** tab (or **Target > Issues** in Pro) to review categorized findings:
   - **Secrets / Credentials**
   - **Endpoints / URLs**
   - **Source Maps**
   - **DOM Sinks / Subdomains**

## Real-World Bug Bounty / Pentest Scenario
While browsing a React-based SaaS dashboard, JS Miner flags a `.js.map` reference and extracts an internal endpoint `/api/v2/internal/export-users` along with a hardcoded Algolia Admin API key inside `main.chunk.js`. Using the extracted route in Repeater reveals an unauthenticated data export endpoint, turning passive recon into a critical finding.
