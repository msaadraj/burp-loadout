# HTTP Request Smuggler

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Java (Built-in) |
| **Category** | Injection, Fuzzing & Request Smuggling |

## What It Does
HTTP Request Smuggler automates the detection and exploitation of HTTP/1.1 (`CL.TE`, `TE.CL`, `TE.TE`) and HTTP/2 (`H2.CL`, `H2.TE`, `H2.CRLF`) desynchronization / request smuggling vulnerabilities between front-end proxies/CDNs and back-end servers.

## Where to Use (Attack Surface)
- **Reverse-proxied infrastructure** (Cloudflare, AWS ALB, Nginx, HAProxy, Varnish, Akamai) sitting in front of back-end app servers.
- **Login, redirect, and static/dynamic routes** where poisoning the next user's request or bypassing front-end path blocks (`/admin`) is high impact.

## Why Use It
Request smuggling relies on subtle timing differences, malformed `Transfer-Encoding` obfuscations, and strict socket-level framing that Burp Repeater's default HTTP/1.1 auto-`Content-Length` normalization breaks. HTTP Request Smuggler handles raw framing and timing-based desync probes automatically.

## How to Configure & Use
1. Install **HTTP Request Smuggler** from the **BApp Store**.
2. Right-click a target request in **Proxy** or **Repeater** and choose **Extensions > HTTP Request Smuggler > Smuggle probe**.
3. Start with **Default** or **HTTP/2** probe options depending on the target protocol.
4. Watch **Extensions > Output** (Community) or **Target > Issue activity** (Pro) for desync alerts (e.g., `Possible HTTP Request Smuggling: CL.TE`).
5. When a potential desync is flagged, right-click the finding and send it to **Repeater** (with **Update Content-Length** disabled in Repeater's request settings) or **Turbo Intruder** to confirm and exploit.

## Real-World Bug Bounty / Pentest Scenario
Probing the root `POST /` endpoint of a target behind an enterprise reverse proxy, HTTP Request Smuggler flags an `H2.TE` desynchronization. Using the generated Repeater PoC, you smuggle a partial `GET /admin` prefix that hijacks the subsequent victim's request—capturing their `Authorization` and `Cookie` headers inside an application error/profile log.
