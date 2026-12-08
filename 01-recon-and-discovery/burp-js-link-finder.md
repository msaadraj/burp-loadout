# BurpJSLinkFinder

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | GitHub (Manual) |
| **Runtime / Dependencies** | Jython 2.7 |
| **Category** | Recon, Discovery & JS/Endpoint Mining |

## What It Does
BurpJSLinkFinder is a lightweight passive extension that scans JavaScript files in Burp Proxy traffic using regex patterns (adapted from LinkFinder) to extract relative paths, API endpoints, and full URLs.

## Where to Use (Attack Surface)
- **Modern web apps and SPAs** where most backend routes are only referenced inside minified JS files rather than HTML `<a href>` tags.
- **Admin panels and legacy portals** whose routes are hidden from standard user navigation but still bundled in shared JS files.

## Why Use It
Burp's built-in spidering/crawling often misses routes constructed dynamically inside JavaScript. BurpJSLinkFinder passively extracts every path string as you browse, giving you a clean list of endpoints to test even in Burp Community Edition.

## How to Configure & Use
1. Ensure **Jython 2.7** is configured in Burp's Python environment settings.
2. Download `BurpJSLinkFinder.py` from its official GitHub repository.
3. Go to **Extensions > Installed > Add**, set **Extension type** to **Python**, and select the `.py` file.
4. Browse the target application with **In-Scope** filtering enabled.
5. Review discovered endpoints in the **BurpJSLinkFinder** tab and send promising API paths to **Repeater** for authorization testing.

## Real-World Bug Bounty / Pentest Scenario
During a pentest of a fintech web app, standard browsing only reveals `/api/v1/user/profile`. BurpJSLinkFinder parses `vendor.bundle.js` and surfaces `/api/v1/admin/audit-logs` and `/api/v1/internal/kyc-approve`. Testing those routes in Repeater with a standard user's session token reveals missing role-based access control.
