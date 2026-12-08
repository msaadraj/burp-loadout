# ActiveScan++

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | **Pro Only** |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Jython 2.7 + Burp Pro Scanner |
| **Category** | Injection, Fuzzing & Request Smuggling |

## What It Does
ActiveScan++ extends Burp Suite Professional's built-in active and passive scanner with additional targeted checks, including Host header attacks, XML/XXE edge cases, blind code/command injection variants, cache poisoning probes, and suspicious input transformation detection.

## Where to Use (Attack Surface)
- **Targeted active scans** on high-value endpoints during Burp Pro engagements.
- **Legacy enterprise apps** using XML parsers, reverse proxies, or custom templating engines.

## Why Use It
Burp Pro's default scanner avoids certain noisy or edge-case checks to keep scan times low. ActiveScan++ adds high-signal checks (like `X-Forwarded-Host` injection, `SuspectTransform`, and advanced shell/expression probes) directly into the Pro Scanner pipeline.

## How to Configure & Use
1. Ensure **Jython 2.7** is configured in Burp Pro.
2. Install **ActiveScan++** from the **BApp Store**.
3. Right-click an in-scope request and run **Scan > Audit selected items** (or run a standard Active Scan).
4. ActiveScan++ checks execute automatically alongside Burp's native scan checks and report findings in **Target > Issue activity**.
5. *Performance Tip:* Avoid running ActiveScan++ across thousands of low-value static URLs; focus it on dynamic endpoints.

> **Community Alternative:** Burp Community Edition has no Active Scanner API. Community users can replicate key ActiveScan++ checks manually using **Param Miner** (for Host/header injection), **Hackvertor** (for polyglot probes), and **Turbo Intruder** (for fuzzing).

## Real-World Bug Bounty / Pentest Scenario
During a Burp Pro audit of a password-reset flow (`POST /forgot-password`), ActiveScan++ injects a Collaborator-backed `Host` and `X-Forwarded-Host` header. The backend generates the password reset email link using the injected header, and ActiveScan++ flags a **Password Reset Poisoning** issue in Issue Activity.
