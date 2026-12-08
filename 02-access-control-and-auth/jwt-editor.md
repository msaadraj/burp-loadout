# JWT Editor

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Java (Built-in) |
| **Category** | Access Control, Auth & Token/JWT Testing |

## What It Does
JWT Editor integrates directly into Burp Proxy and Repeater to decode, edit, re-sign, and attack JSON Web Tokens (JWTs) and JSON Web Encryption (JWE) tokens, featuring built-in attack presets for `alg=none`, HMAC key confusion, and embedded JWK injection.

## Where to Use (Attack Surface)
- **REST APIs, SPAs, and Mobile Backends** using `Authorization: Bearer <JWT>` or JWT session cookies.
- **OAuth / OIDC flows** passing ID tokens or access tokens between services.

## Why Use It
Manually base64-decoding, editing JSON, and re-signing tokens in external scripts breaks flow during live testing. JWT Editor adds a dedicated **JSON Web Token** tab directly inside Repeater and includes one-click cryptographic attack vectors.

## How to Configure & Use
1. Install **JWT Editor** from the **BApp Store**.
2. Capture a request containing a JWT and send it to **Repeater**.
3. Open the **JSON Web Token** sub-tab in the request editor to view decoded Header and Payload claims.
4. Use the **Attack** button to test common misconfigurations:
   - **Embedded JWK Attack** (CVE-2018-0114)
   - **Sign with `none` algorithm**
   - **HMAC Key Confusion** (RS256 to HS256 using the server's public key imported into the **JWT Editor Keys** tab)
5. Edit claims (e.g., `"role": "admin"`, `"sub": "1"`) and click **Sign** or **Send** to test server validation.

## Real-World Bug Bounty / Pentest Scenario
On an API using RS256 JWTs, you fetch the public key from `/.well-known/jwks.json` and import it into the **JWT Editor Keys** tab. In Repeater, you change the payload claim `"user_id": 482` to `"user_id": 1`, run the **HMAC Key Confusion** attack (converting `RS256` to `HS256` signed with the public key), and the backend accepts the forged admin token.
