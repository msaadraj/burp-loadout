<div align="center">

<img src="./assets/burploadout-logo.png" alt="BurpLoadout" width="420"/>

### The no-code field guide to the 21 Burp Suite extensions worth installing.
**Recon → Access Control → Injection → Productivity → APIs.** One testing playbook for bug bounty hunters and pentesters.

<br/>

[![License: MIT](https://img.shields.io/badge/License-MIT-FF6B2C?style=for-the-badge)](./LICENSE)
[![Extensions](https://img.shields.io/badge/Extensions-21-FF6B2C?style=for-the-badge)](#-master-comparison-matrix)
[![Burp Edition](https://img.shields.io/badge/Burp-Community%20%2B%20Pro-0E1015?style=for-the-badge&labelColor=FF6B2C)](#-master-comparison-matrix)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-FF6B2C?style=for-the-badge)](#-contributing)
<br/>
[![Stars](https://img.shields.io/github/stars/msaadraj/burp-loadout?style=for-the-badge&color=FF6B2C&labelColor=0E1015)](https://github.com/msaadraj/burp-loadout/stargazers)
[![Forks](https://img.shields.io/github/forks/msaadraj/burp-loadout?style=for-the-badge&color=FF6B2C&labelColor=0E1015)](https://github.com/msaadraj/burp-loadout/network/members)
[![Last Commit](https://img.shields.io/github/last-commit/msaadraj/burp-loadout?style=for-the-badge&color=FF6B2C&labelColor=0E1015)](https://github.com/msaadraj/burp-loadout/commits/main)

<br/>

[**🚀 Quick Start**](#-choose-your-track) •
[**🛡️ Safe Testing**](#%EF%B8%8F-rules-of-engagement--safe-testing) •
[**📊 Matrix**](#-master-comparison-matrix) •
[**🧭 Workflow**](#-recommended-workflow) •
[**🎓 Practice Labs**](#-learn-it-on-legal-targets) •
[**🤝 Contribute**](#-contributing)

</div>

---

## 📖 What Is This?

Most extension lists tell you *what exists*. **BurpLoadout tells you what to equip, when to use it, and how to use it safely.**

Every extension has its own dedicated guide:

| | Section | What you get |
| :-: | :-- | :-- |
| 🔎 | **What** | What the extension does, in plain English |
| 🎯 | **Where** | The exact attack surface it targets |
| ⚡ | **Why** | Its edge over default Burp tools |
| 🛠️ | **How** | Configuration steps you can follow |
| 🐞 | **Scenario** | A real-world bug bounty / pentest walkthrough |

> **No code. No fluff.** Pure practical reference, written in professional English for hunters worldwide.

---

## 🧭 Choose Your Track

<table>
<tr>
<td width="50%" valign="top">

### 🌱 Beginner Track
**New to Burp or bug bounty (first 3–6 months)**

Learn native Burp first: Proxy, Repeater, Intruder, Collaborator, DOM Invader. Then add **one** extension at a time.

👉 [Beginner Starter Pack](#-beginner-starter-pack-3)

</td>
<td width="50%" valign="top">

### 🎯 Hunter Track
**You report regularly and know the core tools**

Build a fast, repeatable loadout that covers recon, access control, fuzzing and PoC generation.

👉 [Hunter Starter Pack](#-hunter-starter-pack-6)

</td>
</tr>
</table>

---

## 🛡️ Rules of Engagement & Safe Testing

> [!WARNING]
> Extensions amplify whatever you point them at. Read this section **before** installing anything.

1. 📜 **Read the program policy every time.** Check in-scope assets, banned techniques, rate limits and whether automated scanning is allowed.
2. 🎯 **Set `Target > Scope` first.** Passive extensions can generate traffic or eat RAM across out-of-scope hosts.
3. 👥 **Never impact real users.** See the table below.
4. 🔑 **Use your own accounts** for access-control testing. Never touch another customer's data.
5. ✋ **Stop at proof.** Show the minimum impact needed, then report. No bulk data exfiltration.
6. 🗒️ **Keep logs** (Logger++ export) so you can reproduce every step for the triager.

<details>
<summary><b>⚠️ Extension-specific safety defaults (click to expand)</b></summary>

<br/>

| Extension | Risk | Safe default |
| :-- | :-- | :-- |
| **Param Miner** | Cache poisoning can affect real visitors | Keep the dynamic **cachebuster ON**. Prove impact with a unique cache key you control, never on the live homepage. |
| **HTTP Request Smuggler** | Desync can hijack other users' requests | Stop at **detection and a self-contained proof**. No capturing other users' requests unless the program explicitly allows it. |
| **Turbo Intruder** | Aggressive volume, race conditions | Respect rate limits. Use your own test accounts and objects (coupons, balances). |
| **Upload Scanner** | Uploads potentially dangerous files | Clean up test files and report their location. |
| **Collaborator Everywhere** | Injects headers into all in-scope traffic | Use only where active testing is permitted. |

</details>

---

## 🗂️ Repository Structure

| Phase | Directory | Focus |
| :-: | :-- | :-- |
| 🔎 | [`01-recon-and-discovery/`](./01-recon-and-discovery/README.md) | Hidden parameters, JS secrets/endpoints, OpenAPI specs, passive OOB leaks |
| 🔐 | [`02-access-control-and-auth/`](./02-access-control-and-auth/README.md) | IDOR/BOLA automation, multi-role matrices, JWT attacks, SAML/SSO |
| 💉 | [`03-injection-and-fuzzing/`](./03-injection-and-fuzzing/README.md) | Race conditions, WAF bypass encoding, request smuggling, scanner add-ons |
| 📝 | [`04-logging-and-productivity/`](./04-logging-and-productivity/README.md) | Regex logging, passive hints, timing analysis, PoC scripts |
| 🌐 | [`05-api-graphql-and-uploads/`](./05-api-graphql-and-uploads/README.md) | GraphQL introspection, upload bypasses, JSON-to-XML XXE conversion |
| 🧩 | [`templates/`](./templates/extension-template.md) | Contribution template used for every write-up |

---

## 🔄 Recommended Workflow

```mermaid
flowchart LR
    A[🎯 Set Scope] --> B[🔎 Recon<br/>JS Miner · Param Miner<br/>OpenAPI Parser]
    B --> C[🔐 Access Control<br/>Autorize · JWT Editor<br/>SAML Raider]
    C --> D[💉 Injection<br/>Hackvertor · Turbo Intruder<br/>Request Smuggler]
    D --> E[🌐 APIs & Uploads<br/>InQL · Upload Scanner<br/>Content Type Converter]
    E --> F[📝 Report<br/>Logger++ · Copy as<br/>Python-Requests]
    style A fill:#FF6B2C,color:#fff,stroke:#C2410C
    style F fill:#FF6B2C,color:#fff,stroke:#C2410C
```

---

## 📊 Master Comparison Matrix

**Status key:**
✅ `Active` = standard recommendation &nbsp;|&nbsp;
🕰️ `Legacy runtime` = depends on Jython 2.7 (end-of-life) &nbsp;|&nbsp;
💤 `Legacy/Optional` = overlapping or less maintained &nbsp;|&nbsp;
🔍 `Verify` = confirm runtime and Burp compatibility on the BApp Store page first

### 🔎 Recon & Discovery

| Extension | Edition | Install | Runtime | Status | Primary Use |
| :-- | :-: | :-: | :-: | :-: | :-- |
| [Param Miner](./01-recon-and-discovery/param-miner.md) | Community + Pro | BApp Store | Java | ✅ | Hidden parameters & unkeyed headers |
| [JS Miner](./01-recon-and-discovery/js-miner.md) | Community + Pro | BApp Store | Java | ✅ | Secrets, API routes, source maps, DOM sinks |
| [GAP](./01-recon-and-discovery/gap-get-all-parameters.md) | Community + Pro | BApp Store / GitHub | Jython 2.7 | 🕰️ | Custom wordlists & parameters from responses |
| [BurpJSLinkFinder](./01-recon-and-discovery/burp-js-link-finder.md) | Community + Pro | GitHub (Manual) | Jython 2.7 | 💤 | Passive endpoint extraction |
| [OpenAPI Parser](./01-recon-and-discovery/openapi-parser.md) | Community + Pro | BApp Store | Java | ✅ | Import Swagger/OpenAPI specs |
| [Collaborator Everywhere](./01-recon-and-discovery/collaborator-everywhere.md) | 🔒 **Pro only** | BApp Store | Java + Collaborator | ✅ | Passive OOB header injection |

### 🔐 Access Control & Auth

| Extension | Edition | Install | Runtime | Status | Primary Use |
| :-- | :-: | :-: | :-: | :-: | :-- |
| [Autorize](./02-access-control-and-auth/autorize.md) | Community + Pro | BApp Store | Jython 2.7 | 🕰️ | Automated IDOR/BOLA checks |
| [Auth Analyzer](./02-access-control-and-auth/auth-analyzer.md) | Community + Pro | BApp Store | Java | ✅ | Multi-role matrix, dynamic tokens |
| [JWT Editor](./02-access-control-and-auth/jwt-editor.md) | Community + Pro | BApp Store | Java | ✅ | `alg=none`, key confusion, tampering |
| [SAML Raider](./02-access-control-and-auth/saml-raider.md) | Community + Pro | BApp Store | Java | ✅ | SAML assertion manipulation & XSW |

### 💉 Injection & Fuzzing

| Extension | Edition | Install | Runtime | Status | Primary Use |
| :-- | :-: | :-: | :-: | :-: | :-- |
| [Turbo Intruder](./03-injection-and-fuzzing/turbo-intruder.md) | Community + Pro | BApp Store | Java + Python scripts | ✅ | Scripted fuzzing & races |
| [Hackvertor](./03-injection-and-fuzzing/hackvertor.md) | Community + Pro | BApp Store | Java | ✅ | Nested encoding for WAF bypass |
| [HTTP Request Smuggler](./03-injection-and-fuzzing/http-request-smuggler.md) | Community + Pro | BApp Store | Java | ✅ | CL.TE, TE.CL, TE.TE, HTTP/2 desync |
| [ActiveScan++](./03-injection-and-fuzzing/activescan-plus-plus.md) | 🔒 **Pro only** | BApp Store | Jython 2.7 + Scanner | 🕰️ | Extra active scanner checks |

### 📝 Logging & Productivity

| Extension | Edition | Install | Runtime | Status | Primary Use |
| :-- | :-: | :-: | :-: | :-: | :-- |
| [Logger++](./04-logging-and-productivity/logger-plus-plus.md) | Community + Pro | BApp Store | Java | ✅ | Full traffic logging, regex filters, export |
| [HUNT](./04-logging-and-productivity/hunt.md) | Community + Pro | GitHub (Manual) | Jython 2.7 | 💤 | Highlights high-risk parameter names |
| [Request Timer](./04-logging-and-productivity/request-timer.md) | Community + Pro | BApp Store | Java | 🔍 | Response timing for blind/timing attacks |
| [Copy as Python-Requests](./04-logging-and-productivity/copy-as-python-requests.md) | Community + Pro | BApp Store | 🔍 | 🔍 | PoC script generation |

### 🌐 Modern API & Uploads

| Extension | Edition | Install | Runtime | Status | Primary Use |
| :-- | :-: | :-: | :-: | :-: | :-- |
| [InQL](./05-api-graphql-and-uploads/inql.md) | Community + Pro | BApp Store | 🔍 | 🔍 | GraphQL introspection & query templates |
| [Upload Scanner](./05-api-graphql-and-uploads/upload-scanner.md) | Community + Pro | BApp Store | Jython 2.7 | 🕰️ | Automated upload bypass checks |
| [Content Type Converter](./05-api-graphql-and-uploads/content-type-converter.md) | Community + Pro | BApp Store | 🔍 | 🔍 | JSON-to-XML for XXE/parser bugs |

> 💡 **Maintainers:** add a *Last verified (Burp version / date)* column and direct BApp Store / GitHub URLs per row as you confirm each entry.

---

## 🎒 Starter Packs

### 🌱 Beginner Starter Pack (3)

| # | Extension | Why it comes first |
| :-: | :-- | :-- |
| 1️⃣ | **Logger++** | Full history and filtering. Teaches you to read traffic properly. |
| 2️⃣ | **Autorize** | Access control bugs are common and a great way to learn IDOR/BOLA logic. |
| 3️⃣ | **JWT Editor** | Modern apps use tokens. Understand them by editing them. |

> Add one extension at a time, and only after you can explain what it automates.

### 🎯 Hunter Starter Pack (6)

| # | Extension | Role in the loadout |
| :-: | :-- | :-- |
| 1️⃣ | **Logger++** | Traffic logging and regex filtering |
| 2️⃣ | **Autorize** *(or Auth Analyzer)* | Passive access-control testing while you browse |
| 3️⃣ | **Param Miner** | Hidden parameters and unkeyed headers |
| 4️⃣ | **Turbo Intruder** | Scripted fuzzing and custom/high-volume race attacks |
| 5️⃣ | **JWT Editor** | Token attacks for REST/SPA/mobile backends |
| 6️⃣ | **Hackvertor** | Encoded payloads and WAF bypass inside Repeater |

> [!TIP]
> **Race conditions:** Burp's native Repeater can send grouped requests in parallel (including single-packet attacks over HTTP/2). Try that first. Reach for Turbo Intruder when you need custom scripting, retries or higher volume.

---

## ⚖️ Pick One: Overlap Verdicts

| Overlap | Recommendation |
| :-- | :-- |
| **JS Miner vs BurpJSLinkFinder vs GAP** | Start with **JS Miner** (secrets, source maps, endpoints). Add **GAP** only for custom wordlists. Use BurpJSLinkFinder only if you prefer its simple endpoint list. |
| **Autorize vs Auth Analyzer** | **Autorize** for quick two-role IDOR checks. **Auth Analyzer** for multi-role matrices and dynamic tokens. You rarely need both. |
| **Turbo Intruder vs Repeater parallel send** | Native Repeater for simple races. Turbo Intruder for scripted or high-volume attacks. |

---

## 🎓 Learn It on Legal Targets

Practice every extension on intentionally vulnerable labs before touching a live program. The free [PortSwigger Web Security Academy](https://portswigger.net/web-security) covers matching topics:

| Extension | Academy topic |
| :-- | :-- |
| Param Miner | Web cache poisoning |
| Autorize / Auth Analyzer | Access control vulnerabilities |
| JWT Editor | JWT attacks |
| HTTP Request Smuggler | HTTP request smuggling |
| Turbo Intruder | Race conditions |
| Hackvertor | SQL injection / XSS / WAF bypass practice |
| Content Type Converter | XXE injection |
| InQL | GraphQL API vulnerabilities |
| Upload Scanner | File upload vulnerabilities |
| Collaborator Everywhere | SSRF / out-of-band techniques |

---

## ⚙️ Prerequisites & Setup

<details>
<summary><b>🐍 Jython 2.7 (for Python-based extensions)</b></summary>

<br/>

Required by GAP, BurpJSLinkFinder, Autorize, HUNT, ActiveScan++ and Upload Scanner (check each BApp page for others).

1. Download `jython-standalone-2.7.x.jar`.
2. Open **Extensions → Extensions settings → Python environment**.
3. Point it to the JAR and reload the extension.

> Jython 2.7 is end-of-life. These extensions work today but depend on a frozen runtime, so keep a Java-native alternative where one exists.

</details>

<details>
<summary><b>📦 Manual GitHub installs</b></summary>

<br/>

For extensions not on the BApp Store (e.g. BurpJSLinkFinder, HUNT): download the `.py` or `.jar` from the official repository and load via **Extensions → Installed → Add**.

> [!CAUTION]
> Verify the source repository and review the code before loading anything into a tool that sees all your traffic.

</details>

<details>
<summary><b>🚀 Performance tips</b></summary>

<br/>

- Set **Target → Scope** before enabling passive or active extensions.
- Run only the extensions you need for the current phase.
- Disable passive miners when you move to manual testing.

</details>

<details>
<summary><b>🧰 Quick troubleshooting</b></summary>

<br/>

| Symptom | Likely cause | Fix |
| :-- | :-- | :-- |
| Python extension fails to load | Jython path missing or wrong version | Set the standalone JAR under Python environment, then reload |
| Burp feels slow | Too many passive extensions, no scope | Set scope; disable unused extensions |
| No Collaborator results | Pro-only feature, or target blocks outbound traffic | Confirm edition and Collaborator settings |
| Autorize flags everything "Bypassed" | Dynamic content or tokens in responses | Add response-matching filters (CSRF tokens, timestamps) |

</details>

---

## 🗺️ Roadmap

Candidates for future guides (verify edition and maintenance before adding):

- [ ] **Scanning aids:** Backslash Powered Scanner, Burp Bounty, Software Vulnerability Scanner, Retire.js
- [ ] **Workflow:** Stepper, Piper, Flow
- [ ] **Native Burp features:** DOM Invader, BChecks, Repeater parallel send
- [ ] **Modern surfaces:** OAuth/OIDC flows, WebSockets, LLM/AI application testing
- [ ] **Per-extension additions:** Common Pitfalls, Pairs Well With, Reporting Tip, Safety Note

---

## 🤝 Contributing

Contributions are welcome.

1. 🍴 Fork the repo
2. 🌿 Create a branch: `git checkout -b add-extension-name`
3. 📝 Copy [`templates/extension-template.md`](./templates/extension-template.md)
4. ✅ Verify edition, install source and runtime on the official page
5. 🔁 Open a Pull Request

Every guide should include **What, Where, Why, How-to, a Real-World Scenario**, plus **Common Pitfalls**, **Pairs Well With**, **Reporting Tip** and a **Safety Note**.

---

## ⚠️ Disclaimer

> [!IMPORTANT]
> This repository is an **unofficial community guide**. It is **not affiliated with, endorsed by, or sponsored by PortSwigger**. *Burp Suite* and *Burp* are trademarks of PortSwigger Ltd.
>
> Content is for **authorized security testing and education only**. You are responsible for staying within the scope and rules of every program or engagement you test. The author accepts no liability for misuse.

---

## 📄 License

Released under the [MIT License](./LICENSE).

<div align="center">

<br/>

**If BurpLoadout helps your hunting, give it a ⭐ and share it with another hunter.**

Made by [@msaadraj](https://github.com/msaadraj) · 🧡 Happy hunting

</div>
