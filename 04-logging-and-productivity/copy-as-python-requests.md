# Copy as Python-Requests

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Java (Built-in) |
| **Category** | Logging, Traffic Analysis & Productivity |

## What It Does
Copy as Python-Requests adds a right-click context menu option in Burp Suite that converts any selected HTTP request (including headers, cookies, query strings, and JSON/form bodies) into a ready-to-run Python `requests` script on your clipboard.

## Where to Use (Attack Surface)
- **Bug bounty report writing** when triagers require a clean, reproducible CLI Proof-of-Concept (PoC) script.
- **Chaining multi-step exploits** (e.g., login -> extract CSRF/JWT -> exploit IDOR across 100 IDs) outside Burp.

## Why Use It
Burp's native **Copy as curl command** is great for single-shot tests, but `curl` commands are messy to loop or parse JSON responses in. Converting directly to Python `requests` lets you immediately script automation, pagination, or multi-step exploit chains.

## How to Configure & Use
1. Install **Copy as Python-Requests** from the **BApp Store**.
2. Right-click any request in **Proxy**, **Repeater**, or **Target**.
3. Select **Extensions > Copy as Python-Requests** (or **Copy as Python-Requests with session**).
4. Paste into your `.py` PoC file, wrap in a loop or add response parsing, and attach it to your report.

## Real-World Bug Bounty / Pentest Scenario
After confirming an unauthenticated IDOR on `GET /api/v1/invoices/10045` in Repeater, you use **Copy as Python-Requests**, paste the code into `poc.py`, and add a 3-line check demonstrating sequential invoice enumeration (`10045`–`10047`) for the bug bounty triager—making reproduction effortless and speeding up severity validation.
