# 05 — Modern API, GraphQL & File Upload Surfaces

Modern web applications rely heavily on GraphQL schemas, multipart file upload pipelines, and multi-format API parsers (JSON/XML). These specialized surfaces require dedicated tooling beyond standard REST parameter testing.

## Included Extensions

| Extension | Edition | Install Source | Best For |
| :--- | :--- | :--- | :--- |
| [InQL](./inql.md) | Community + Pro | BApp Store | GraphQL introspection, query templates & schema auditing |
| [Upload Scanner](./upload-scanner.md) | Community + Pro | BApp Store | File upload bypasses (polyglots, MIME, extensions) |
| [Content Type Converter](./content-type-converter.md) | Community + Pro | BApp Store | Converting JSON requests to XML to test for XXE |

## Recommended Testing Workflow

1. **GraphQL Endpoints (`/graphql`):** Send any GraphQL request to **InQL** to dump the schema via introspection and generate ready-to-test queries/mutations.
2. **File Uploads (Avatars, Documents, Imports):** Send multipart `POST` upload requests to **Upload Scanner** to test polyglots, extension tricks, and path traversal filenames.
3. **JSON APIs:** Test whether backend parsers accept XML by converting `application/json` requests to `application/xml` using **Content Type Converter** and probing for XXE.
