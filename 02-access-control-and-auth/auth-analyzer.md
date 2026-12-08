# Auth Analyzer

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Java (Built-in) |
| **Category** | Access Control, Auth & Token/JWT Testing |

## What It Does
Auth Analyzer is a Java-based authorization testing engine that replays requests across **multiple user sessions simultaneously** and supports automatic parameter/token extraction (such as dynamic CSRF tokens or rotating session IDs) between requests.

## Where to Use (Attack Surface)
- **Complex enterprise apps** with 3+ privilege tiers (e.g., SuperAdmin, TenantAdmin, Auditor, Guest).
- **Applications using anti-CSRF tokens or short-lived JWTs** where static header replacement (like in Autorize) fails.
- **Horizontal & Vertical Access Control** audits requiring a clean multi-role comparison matrix.

## Why Use It
Unlike Autorize (which requires Jython and only supports one low-priv session + unauth), Auth Analyzer runs natively in Java, supports unlimited parallel sessions, and can dynamically extract fresh CSRF tokens or IDs from previous responses.

## How to Configure & Use
1. Install **Auth Analyzer** from the **BApp Store**.
2. Go to the **Auth Analyzer** tab and add **Sessions** for each role (e.g., `User_LowPriv`, `User_OtherTenant`, `Unauthenticated`).
3. Configure **Headers to Replace** (e.g., `Cookie`, `Authorization`) and optionally set **Parameters** to extract dynamic CSRF tokens from responses.
4. Set **Scope** filters under **Settings** to avoid replaying static files or logout requests.
5. Toggle **Auth Analyzer** ON and browse the application as your highest-privileged account.
6. Inspect the response table side-by-side (`Same`, `Similar`, `Different`) and export findings for your pentest report.

## Real-World Bug Bounty / Pentest Scenario
During a banking portal pentest, every state-changing request requires a rotating `X-CSRF-Token` header returned in the prior response. Autorize fails with `403 Invalid CSRF` on every replay, hiding true access control bugs. Using Auth Analyzer's dynamic parameter extraction to automatically grab and inject each role's valid CSRF token reveals that `User_LowPriv` can trigger `POST /api/transfer/schedule` for another account's ID.
