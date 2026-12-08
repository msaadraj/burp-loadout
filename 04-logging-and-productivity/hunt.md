# HUNT

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | GitHub (Manual) |
| **Runtime / Dependencies** | Jython 2.7 |
| **Category** | Logging, Traffic Analysis & Productivity |

## What It Does
HUNT (by Bugcrowd's Jason Haddix and collaborators) passively inspects HTTP traffic and highlights parameter names commonly associated with specific vulnerability classes—such as **IDOR**, **SSRF**, **SQLi**, **LFI/Path Traversal**, **SSTI**, and **Open Redirect**.

## Where to Use (Attack Surface)
- **Large, unfamiliar web applications** with hundreds of endpoints and parameters.
- **Initial triage phase** when deciding which endpoints deserve deep manual testing in Repeater.

## Why Use It
On a massive target, you cannot manually test every parameter on every endpoint. HUNT acts as a triage radar—automatically flagging suspicious parameter names (like `dest=`, `uri=`, `file=`, `sort=`, `user_id=`) in Burp's Issues / HUNT tab so you focus on high-probability targets first.

## How to Configure & Use
1. Ensure **Jython 2.7** is configured in Burp.
2. Download `HUNT.py` (or the Burp Suite version from the official `bugcrowd/HUNT` GitHub repository).
3. Load it via **Extensions > Installed > Add** (Type: **Python**).
4. Keep **Target > Scope** configured and browse the application normally.
5. Open the **HUNT** tab (or **Target > Issue activity** in Pro) to view parameters grouped by potential vulnerability class, then send flagged requests to **Repeater**.

## Real-World Bug Bounty / Pentest Scenario
While mapping a sprawling enterprise logistics portal, HUNT flags a `GET /reports/download?template=monthly_summary.pdf` request under its **LFI / Path Traversal** bucket because of the `template` parameter. Sending it to Repeater and testing `../../../../etc/passwd` confirms an arbitrary file read vulnerability within minutes of starting the engagement.
