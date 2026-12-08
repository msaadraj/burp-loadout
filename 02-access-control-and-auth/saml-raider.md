# SAML Raider

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Java (Built-in) |
| **Category** | Access Control, Auth & Token/JWT Testing |

## What It Does
SAML Raider decodes, modifies, and re-signs SAML 2.0 assertions inside Burp Proxy and Repeater, and automates **XML Signature Wrapping (XSW)** attacks (XSW1 through XSW8) as well as certificate cloning.

## Where to Use (Attack Surface)
- **Enterprise SaaS and Corporate Portals** using Single Sign-On (SSO) via Okta, Azure AD / Entra ID, Ping Identity, or ADFS.
- **Service Provider (SP) endpoints** such as `/saml/acs` or `/sso/callback` that accept Base64-encoded `SAMLResponse` POST parameters.

## Why Use It
SAML XML is URL-encoded, Base64-encoded, and sometimes deflated, making manual XML editing in Repeater tedious and prone to breaking XML structure. SAML Raider handles encoding/decoding automatically and generates complex XSW payloads in one click.

## How to Configure & Use
1. Install **SAML Raider** from the **BApp Store**.
2. Intercept the `POST` request containing `SAMLResponse=` in **Proxy** or send it to **Repeater**.
3. Open the **SAML Raider** sub-tab to inspect the decoded XML assertion, `NameID`, and `AttributeStatement` values.
4. Test signature validation flaws:
   - Click **Remove Signatures** and modify `NameID` to another user's email.
   - Use **XSW Attacks** (`XSW1`–`XSW8`) to inject a forged assertion while keeping the original signed block intact.
   - Use **SAML Raider Certificates** tab to clone the IdP certificate and re-sign modified assertions.

## Real-World Bug Bounty / Pentest Scenario
During an enterprise SSO assessment, you intercept the `SAMLResponse` POST to `/sso/acs` and send it to Repeater. Applying **XSW4** in SAML Raider duplicates the assertion, keeps the valid signature on the original block, and changes `NameID` in the unsigned cloned block to `admin@target.com`. The Service Provider validates the signature on one block and reads the identity from the other—granting full admin account takeover.
