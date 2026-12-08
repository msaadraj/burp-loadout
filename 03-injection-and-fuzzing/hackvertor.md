# Hackvertor

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Java (Built-in) |
| **Category** | Injection, Fuzzing & Request Smuggling |

## What It Does
Hackvertor is a tag-based dynamic encoding, decoding, and payload-transformation engine inside Burp Suite. It lets you wrap parts of a request in tags (like `<@base64>`, `<@urlencode>`, `<@hex_entities>`, or `<@hmac_sha256>`) that are evaluated automatically right before the request is sent over the wire.

## Where to Use (Attack Surface)
- **WAF bypasses** for XSS, SQLi, SSTI, and Command Injection where multi-layer encoding (e.g., URL-encoded HTML entities or Unicode escapes) is needed.
- **APIs with signed or hashed parameters** where modifying a value requires recalculating an MD5/SHA256/HMAC signature on every request.
- **Repeater & Intruder** workflows where keeping payloads human-readable while sending obfuscated bytes saves time.

## Why Use It
Burp's native **Inspector / Decoder** permanently mutates your payload text, making it hard to read or iterate on nested encodings (like JSON Unicode inside Base64 inside URL encoding). Hackvertor keeps your raw payload readable in Repeater and compiles the nested encodings dynamically on send.

## How to Configure & Use
1. Install **Hackvertor** from the **BApp Store**.
2. In **Repeater** or **Intruder**, highlight the payload string you want to transform.
3. Right-click and choose **Extensions > Hackvertor > Encode** (e.g., `hex_entities`, `unicode_escape`, `base64`).
4. Nest tags as needed—for example: `<@urlencode><@base64>{"admin":true}<@/base64><@/urlencode>`.
5. Click **Send**; Hackvertor processes the tags on the fly before the request leaves Burp (check **Logger++** or **Proxy/Repeater** wire view to see the exact sent bytes).

## Real-World Bug Bounty / Pentest Scenario
A target reflects user input inside a JSON script block protected by a WAF that blocks `<script>` and `\u003c`. In Repeater, you wrap your XSS payload in `<@unicode_escape>` and `<@urlencode>` tags via Hackvertor, rapidly testing different encoding combinations without manually re-encoding each attempt. You discover the WAF fails to decode double-escaped `\u003cimg src=x onerror=alert(1)\u003e`, bypassing the filter cleanly.
