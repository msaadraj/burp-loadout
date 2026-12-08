# Autorize

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Jython 2.7 |
| **Category** | Access Control, Auth & Token/JWT Testing |

## What It Does
Autorize automatically replays every in-scope HTTP request you make as a high-privileged user using a low-privileged user's session (and optionally with no authentication at all), then compares response lengths and status codes to flag Broken Access Control and IDORs.

## Where to Use (Attack Surface)
- **Multi-role web apps and SaaS platforms** (Admin, Manager, Member, Read-Only).
- **REST/GraphQL APIs** with object IDs (`/api/users/1042/invoices`) to catch horizontal IDOR/BOLA.
- **Admin dashboards** to uncover missing function-level authorization checks.

## Why Use It
Manually copying every request to Repeater, swapping cookies/tokens, and comparing responses for dozens of endpoints is slow and leads to missed endpoints. Autorize tests authorization passively in real time as you click through the application.

## How to Configure & Use
1. Configure **Jython 2.7** and install **Autorize** from the **BApp Store**.
2. Open a second browser/incognito session logged in as a **low-privileged user**, copy their `Cookie` or `Authorization: Bearer` header, and paste it into Autorize's **Temporary headers** box.
3. Enable **Check unauthenticated** if you also want to test unauth access.
4. Set **Interception Filters** to **Scope only** (or exclude static assets like `.js`, `.css`, `.png`).
5. Click **Autorize is off** to toggle it **ON**, then browse the app as your **high-privileged user**.
6. Review results color-coded in the table:
   - **Red (`Bypassed!`):** Low-priv/unauth response matched high-priv response—likely vulnerability.
   - **Yellow (`Is enforced?`):** Partial match—inspect manually in Repeater.
   - **Green (`Enforced!`):** Properly blocked (`401`/`403`).

## Real-World Bug Bounty / Pentest Scenario
You log into a B2B SaaS app as an Organization Admin (`Org A`) and browse the billing, user invite, and API key management pages while Autorize replays every request with a basic Member's token from `Org B`. Autorize highlights `POST /api/v1/org/102/webhooks` in **Red (`Bypassed!`)**, revealing that the endpoint never validates organization membership—allowing any user to hijack webhooks across tenants.
