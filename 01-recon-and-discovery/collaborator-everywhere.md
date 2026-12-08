# Collaborator Everywhere

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | **Pro Only** |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Java (Built-in) + Burp Collaborator |
| **Category** | Recon, Discovery & JS/Endpoint Mining |

## What It Does
Collaborator Everywhere automatically injects non-destructive tracking headers (such as `X-Forwarded-For`, `X-Real-IP`, `Referer`, `User-Agent`, `True-Client-IP`, and `X-Wap-Profile`) pointing to unique Burp Collaborator payloads into in-scope Proxy traffic to detect blind out-of-band (OOB) interactions.

## Where to Use (Attack Surface)
- **Large web applications** with backend logging, analytics pipelines, reverse proxies, or SSRF-prone middleware.
- **Enterprise targets** running behind load balancers, WAFs, or internal routing proxies.

## Why Use It
Blind SSRF, backend DNS lookups, and asynchronous log-processing vulnerabilities rarely show up in HTTP responses. Collaborator Everywhere tests dozens of routing and tracking headers passively in the background without requiring manual payload injection on every request.

## How to Configure & Use
1. Install **Collaborator Everywhere** from the **BApp Store** (requires Burp Suite Pro).
2. **Critically important:** Configure **Target > Scope** before enabling it so it only modifies in-scope requests.
3. Browse the target application normally; the extension silently injects Collaborator subdomains into outgoing headers.
4. Watch **Target > Issue activity** for Collaborator DNS or HTTP callbacks, which indicate which header and endpoint triggered an outbound connection.

> **Community Alternative:** Burp Community Edition does not include Burp Collaborator. Community users can achieve similar OOB detection manually in Repeater by injecting `interactsh` (`oast.fun` / `oast.live`) domains into headers like `X-Forwarded-Host` and `Referer`.

## Real-World Bug Bounty / Pentest Scenario
While browsing a target e-commerce site with Collaborator Everywhere enabled, you receive an HTTP callback from an internal AWS IP (`10.x.x.x` NAT gateway) triggered by the `X-Wap-Profile` header on `/checkout`. Replacing the Collaborator URL with `http://169.254.169.254/latest/meta-data/` confirms a blind SSRF vulnerability in the payment microservice.
