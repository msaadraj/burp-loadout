# Logger++

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Java (Built-in) |
| **Category** | Logging, Traffic Analysis & Productivity |

## What It Does
Logger++ is a multi-threaded HTTP traffic logger for Burp Suite that records requests and responses from **all** Burp tools (including Proxy, Repeater, Intruder, Scanner, and other extensions), with a powerful regex/expression filter engine and CSV/JSON export.

## Where to Use (Attack Surface)
- **Burp Community Edition engagements** where the native **Logger** tab is disabled.
- **Complex multi-extension workflows** (e.g., debugging what Hackvertor, Autorize, or Param Miner actually sent over the wire).
- **Compliance & pentest evidence gathering** requiring searchable request logs or CSV exports.

## Why Use It
Burp's standard **Proxy > HTTP history** only logs browser traffic—it ignores requests sent by Repeater, Intruder, and extensions. Furthermore, Burp Community disables the built-in Logger tab. Logger++ captures everything with granular filtering (e.g., `Response.Status == 500 && Tool == "Intruder"`).

## How to Configure & Use
1. Install **Logger++** from the **BApp Store**.
2. Open the **Logger++ > Options** tab and enable **Log Only In-Scope** (critical to prevent high RAM usage).
3. In **View Logs**, use the filter bar with expressions like:
   - `Response.Body CONTAINS "SQL syntax"`
   - `Request.Headers CONTAINS "Authorization"`
   - `Response.Status >= 500`
4. Use **Export > Export to CSV/JSON** to save filtered evidence for reports.

## Real-World Bug Bounty / Pentest Scenario
While running a large fuzzing job and active extensions in the background, a backend microservice throws an intermittent `500 Internal Server Error` containing a stack trace and internal database host. Searching `Response.Status == 500` in Logger++ immediately surfaces the exact extension request and payload that triggered the leak.
