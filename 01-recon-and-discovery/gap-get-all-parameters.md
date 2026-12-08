# GAP (Get All Parameters)

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | BApp Store / GitHub |
| **Runtime / Dependencies** | Jython 2.7 |
| **Category** | Recon, Discovery & JS/Endpoint Mining |

## What It Does
GAP (created by `xnl-h4ck3r`) parses selected HTTP requests, responses, and JavaScript files in Burp Suite to extract potential endpoints, parameter names, and custom target-specific words into clean lists ready for fuzzing.

## Where to Use (Attack Surface)
- **Custom-built web applications** with non-standard parameter naming conventions (e.g., `usr_idx`, `org_ref_id`) that generic wordlists miss.
- **Large APIs and monoliths** where HTML forms, JSON bodies, and JS files contain hundreds of undocumented field names.
- **Pre-fuzzing preparation** right before launching Turbo Intruder or ffuf.

## Why Use It
Generic wordlists like SecLists miss application-specific terminology. GAP mines the target's own codebase and responses to build a tailored parameter and endpoint wordlist in seconds, dramatically increasing hit rates during hidden parameter or IDOR fuzzing.

## How to Configure & Use
1. Configure **Jython 2.7** under **Extensions > Extensions settings > Python environment**.
2. Install **GAP** from the **BApp Store** (or load the `.py` file from GitHub).
3. In **Target > Site map** or **Proxy > HTTP history**, select the host or specific responses you want to analyze.
4. Right-click and choose **Extensions > GAP > Find Endpoints/Params/Words**.
5. Open the **GAP** tab to filter, copy, or export the extracted **Parameters**, **Endpoints**, and **Potential Secrets/Words** lists.

## Real-World Bug Bounty / Pentest Scenario
You are testing an enterprise HR portal where generic parameter wordlists yield nothing. Running GAP across the captured Site Map extracts 140 application-specific words and parameter names—including `emp_ssn_flag` and `override_dept_id`. Feeding that custom list into Param Miner / Turbo Intruder on the profile update endpoint uncovers a mass-assignment privilege escalation bug.
