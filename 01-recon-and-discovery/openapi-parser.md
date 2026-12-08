# OpenAPI Parser

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Java (Built-in) |
| **Category** | Recon, Discovery & JS/Endpoint Mining |

## What It Does
OpenAPI Parser ingests Swagger / OpenAPI specification files (JSON or YAML, v2 or v3) and automatically generates ready-to-send HTTP requests inside Burp Suite, complete with expected HTTP methods, paths, headers, and sample JSON bodies.

## Where to Use (Attack Surface)
- **REST API engagements** where the client provides a Swagger/OpenAPI file or exposes `/swagger.json`, `/v3/api-docs`, or `/openapi.yaml`.
- **Microservice architectures** with dozens of endpoints that are not exercised by the frontend UI.

## Why Use It
Manually reconstructing complex nested JSON payloads and headers from a Swagger UI or raw JSON spec is error-prone and slow. OpenAPI Parser populates Burp's Site Map and Repeater in one click so you can jump straight to testing BOLA/IDOR, mass assignment, and injection.

## How to Configure & Use
1. Install **OpenAPI Parser** from the **BApp Store**.
2. Open the **OpenAPI Parser** tab in Burp.
3. Load the specification either via **URL** (e.g., `https://api.target.com/v3/api-docs`) or from a **local file** provided by the client.
4. Select the endpoints you want to test and send them directly to **Repeater**, **Intruder**, or **Active Scan** (Pro).
5. Attach your session cookie or `Authorization: Bearer` header (manually in Repeater or via **Autorize** / **Session Handling Rules**).

## Real-World Bug Bounty / Pentest Scenario
On a bug bounty target, directory brute-forcing uncovers `/api/swagger.json`. Importing it into OpenAPI Parser generates 85 endpoints, including a `PATCH /api/v1/users/{id}/role` endpoint not linked anywhere in the web UI. Sending it to Repeater with a low-privileged token exposes a critical privilege escalation vulnerability.
