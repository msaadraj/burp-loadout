# Request Timer

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Java (Built-in) |
| **Category** | Logging, Traffic Analysis & Productivity |

## What It Does
Request Timer logs exact response times (in milliseconds) for requests sent through Burp tools—including Proxy, Repeater, Intruder, and Scanner—and displays them in a sortable table for easy timing-difference analysis.

## Where to Use (Attack Surface)
- **Time-based Blind SQL Injection** (`SLEEP(5)`, `WAITFOR DELAY '0:0:5'`, `pg_sleep(5)`).
- **Time-based Blind Command Injection** (`ping -c 5 127.0.0.1`, `sleep 5`).
- **Authentication & Password Reset endpoints** to detect **timing-based user enumeration** (e.g., valid emails taking 350ms due to bcrypt/DB lookup vs. invalid emails taking 15ms).

## Why Use It
Burp Repeater only shows a single response time at the bottom-right corner for the current request, making it hard to compare 10–20 baseline vs. payload timings side by side. Request Timer records every response time in one table so anomalies stand out immediately.

## How to Configure & Use
1. Install **Request Timer** from the **BApp Store**.
2. Open the **Request Timer** tab and enable logging for the tools you are using (typically **Repeater** and **Intruder**).
3. Send 3–5 baseline requests to establish normal latency, then send your `SLEEP()` or timing payloads.
4. Sort the table by **Response Time (ms)** to verify consistent delays before concluding a blind injection.

## Real-World Bug Bounty / Pentest Scenario
Testing a search filter `GET /api/orders?sort=date` that returns identical `200 OK` responses for all inputs, you test a PostgreSQL conditional time-delay payload `(SELECT CASE WHEN (1=1) THEN pg_sleep(5) ELSE pg_sleep(0) END)`. Request Timer clearly logs `~5040 ms` for true conditions vs. `~85 ms` for false conditions, confirming a blind SQL injection.
