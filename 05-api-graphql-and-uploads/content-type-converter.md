# Content Type Converter

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Java (Built-in) |
| **Category** | Modern API, GraphQL & File Upload Surfaces |

## What It Does
Content Type Converter adds a right-click menu option in Burp Suite to instantly convert an HTTP request body between `application/json`, `application/xml`, and `application/x-www-form-urlencoded` while updating the `Content-Type` header automatically.

## Where to Use (Attack Surface)
- **JSON REST APIs** built on frameworks (like Java Spring, .NET, or Express with multiple body-parsers) that may still accept XML behind the scenes.
- **WAF bypasses** where security rules only inspect JSON keys but miss equivalent XML or form-encoded payloads.

## Why Use It
Many developers only test their API with `application/json`, unaware that the underlying framework automatically deserializes `application/xml` if the `Content-Type` header is changed. Manually rewriting nested JSON into valid XML in Repeater is tedious; Content Type Converter does it in one click.

## How to Configure & Use
1. Install **Content Type Converter** from the **BApp Store**.
2. Send an `application/json` `POST`/`PUT` request to **Repeater**.
3. Right-click inside the request body and select **Extensions > Content Type Converter > Convert to XML** (or **Convert to JSON**).
4. Send the converted request to see if the server parses XML (`200 OK` or XML parser error).
5. If XML is accepted, inject a `<!DOCTYPE foo [ <!ENTITY xxe SYSTEM "file:///etc/passwd"> ]>` payload to test for **XXE**.

## Real-World Bug Bounty / Pentest Scenario
A `POST /api/v1/profile/update` endpoint normally accepts `{"name": "saad"}` with `Content-Type: application/json`. Using Content Type Converter to switch it to `application/xml` returns a `200 OK` and reflects `<name>saad</name>` in the response. Injecting an external DTD entity into the XML payload reads `/etc/passwd` via classic XXE.
