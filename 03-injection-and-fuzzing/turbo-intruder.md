# Turbo Intruder

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Java (Built-in) + Built-in Python Scripts |
| **Category** | Injection, Fuzzing & Request Smuggling |

## What It Does
Turbo Intruder is a high-speed HTTP fuzzing engine written by James Kettle that uses a custom HTTP stack to send tens of thousands of requests per second, and supports **single-packet attacks** (HTTP/2) and **last-byte sync** (HTTP/1.1) for reliable race condition exploitation.

## Where to Use (Attack Surface)
- **Financial & e-commerce logic:** Promo/coupon redemption, wallet transfers, gift card claiming, and vote/like limits.
- **Rate-limit & brute-force targets:** 4–6 digit OTPs, password reset PINs, and invite codes (especially in Community Edition where Intruder is throttled).
- **Large directory/parameter fuzzing** directly from inside Burp without switching to CLI tools.

## Why Use It
Burp Community's native Intruder is intentionally rate-limited to ~1 request per second, and even Burp Pro's Intruder cannot synchronize 20–30 requests into a single TCP packet to win sub-millisecond race windows. Turbo Intruder solves both problems.

## How to Configure & Use
1. Install **Turbo Intruder** from the **BApp Store**.
2. Right-click a target request and select **Extensions > Turbo Intruder > Send to turbo intruder**.
3. Place `%s` at the injection point (or leave it unchanged if running a race condition).
4. Select a built-in script from the dropdown:
   - `examples/race-single-packet-attack.py` for HTTP/2 race conditions.
   - `examples/basic.py` or `examples/wordlist.py` for high-speed brute-forcing.
5. Click **Attack** and filter results by **Status** or **Length** to spot anomalies.

## Real-World Bug Bounty / Pentest Scenario
On an e-commerce checkout endpoint `POST /api/coupons/apply`, sending 20 concurrent requests via standard Intruder triggers a `409 Coupon already used` on 19 of them. Using Turbo Intruder's `race-single-packet-attack.py` queues 25 `POST` requests into a single HTTP/2 TCP packet, causing all 25 threads to pass the balance/usage check simultaneously and apply a $50 discount multiple times.
