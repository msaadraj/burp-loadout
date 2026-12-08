# 02 — Access Control, Auth & Token/JWT Testing

Broken Access Control (IDOR/BOLA, privilege escalation, and missing function-level access control) is consistently the #1 vulnerability category in bug bounty programs and enterprise pentests. These extensions automate cross-role replay and streamline token tampering.

## Included Extensions

| Extension | Edition | Install Source | Best For |
| :--- | :--- | :--- | :--- |
| [Autorize](./autorize.md) | Community + Pro | BApp Store | Automated 1-vs-1 IDOR & privilege escalation detection |
| [Auth Analyzer](./auth-analyzer.md) | Community + Pro | BApp Store | Multi-role access matrix & dynamic token extraction |
| [JWT Editor](./jwt-editor.md) | Community + Pro | BApp Store | JWT tampering, key confusion, & `alg=none` attacks |
| [SAML Raider](./saml-raider.md) | Community + Pro | BApp Store | SAML SSO assertion editing & XML Signature Wrapping |

## Recommended Testing Workflow

1. **Choose Your Replay Engine:** Use **Autorize** for quick two-user testing (Admin vs. Low-Priv/Unauth), or **Auth Analyzer** when testing 3+ roles simultaneously or handling dynamic CSRF/anti-replay tokens.
2. **Browse as High-Privilege User:** Walk through every admin/owner workflow while the extension replays requests as low-privilege and unauthenticated users in the background.
3. **Inspect Tokens:** Send any `Authorization: Bearer` JWT to **JWT Editor** to test signature verification, `alg=none`, and `kid` injection, or intercept `/sso/saml` flows with **SAML Raider**.
