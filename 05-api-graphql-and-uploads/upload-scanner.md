# Upload Scanner

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Jython 2.7 |
| **Category** | Modern API, GraphQL & File Upload Surfaces |

## What It Does
Upload Scanner automates security testing of HTTP file upload functionality by generating and sending dozens of bypass payloads—including extension tricks (`.php5`, `.phtml`, `.svg`), MIME-type mismatches, magic-byte polyglot files, path traversal filenames, and XXE/SSRF inside `.svg`, `.xlsx`, or `.pdf` uploads.

## Where to Use (Attack Surface)
- **Profile avatar / media uploaders** (testing for stored XSS via `.svg` or RCE via `.php`/`.jsp`/`.aspx`).
- **Document import / parser pipelines** (`.csv`, `.xml`, `.xlsx`, `.pdf`, `.zip`) for XXE, SSRF, or Zip Slip.

## Why Use It
Manually crafting valid JPEG/PNG polyglots, testing 30+ extension variations, and embedding XXE payloads inside `.docx` or `.svg` files takes hours. Upload Scanner automates the entire matrix and checks whether the uploaded file is reachable or executed.

## How to Configure & Use
1. Configure **Jython 2.7** and install **Upload Scanner** from the **BApp Store**.
2. Intercept a `multipart/form-data` file upload request in **Proxy**, right-click it, and select **Extensions > Upload Scanner > Send to Upload Scanner**.
3. Configure the **Download URL** (if the uploaded file is served back at a predictable URL) so Upload Scanner can verify execution/reflection.
4. Select payload modules (e.g., **Extension Bypass**, **SVG XSS/XXE**, **Polyglots**) and start the scan.

## Real-World Bug Bounty / Pentest Scenario
On a ticketing portal that only allows `.png` and `.jpg` attachments, you send the upload request to Upload Scanner. It uploads a valid `image/png` Content-Type request with a `.svg` extension containing an `<script>alert(document.domain)</script>` payload. The server fails to validate the actual file extension against the MIME type and serves the `.svg` inline, resulting in Stored XSS.
