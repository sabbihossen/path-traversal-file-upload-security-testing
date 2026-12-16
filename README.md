# Path Traversal & File Upload Security Testing

**Author:** Sheikh Sabbir Hossain  
**Email:** sabbirhossensk10@gmail.com  
**LinkedIn:** [Sheikh Sabbir Hossain](https://www.linkedin.com/in/sheikh-sabbir-hossain-661157368/)

## Project Overview

This project documents practical security testing of **Path Traversal** and **File Upload** vulnerabilities in the PortSwigger Web Security Academy lab environment. The work uses Burp Suite to inspect and modify HTTP requests and records the observed lab outcomes through screenshots extracted from the original assignment PDF.

## Scope and Lab Coverage

### Part 1 — Path Traversal
1. Apprentice — File path traversal, simple case
2. Practitioner — Traversal sequences blocked with absolute path bypass
3. Practitioner — Traversal sequences stripped non-recursively
4. Practitioner — Traversal sequences stripped with superfluous URL-decode

### Part 2 — File Upload Vulnerabilities
5. Apprentice — Remote code execution via web shell upload
6. Apprentice — Web shell upload via Content-Type restriction bypass
7. Practitioner — Web shell upload via path traversal
8. Practitioner — Web shell upload via extension blacklist bypass

The source assignment reports completion of all eight PortSwigger labs.

## Tools and Techniques
- Burp Suite — intercepting, inspecting, and modifying HTTP requests
- PortSwigger Web Security Academy — controlled training labs
- HTTP request parameter analysis
- Path normalization and traversal-filter bypass analysis
- File extension and Content-Type validation analysis
- Secure file upload and server-side execution risk assessment

## Key Observations
- User-controlled file path parameters can allow access beyond an intended directory when validation and normalization are weak.
- Blocking a single traversal representation is insufficient if absolute paths, nested filtering behavior, or repeated URL decoding are handled unsafely.
- File upload validation must not rely only on a filename extension or client-supplied Content-Type.
- Upload directories should be isolated from executable application paths, and uploaded content should not be executed by the web server.
- A strict server-side allowlist, content validation, safe filename generation, and storage isolation reduce upload risk.

## Evidence
Screenshots in [`evidence/`](evidence/) are rendered from selected pages of the supplied assignment PDF. See [`docs/evidence-index.md`](docs/evidence-index.md) for the page mapping.

## Responsible Testing and Limitations
- The documented exploitation was reported in the source assignment as being performed in authorized PortSwigger Web Security Academy labs.
- No real-world target testing is represented by this project.
- The screenshots and outcomes are source-document evidence; they have not been independently re-run or re-validated during project packaging.
- Lab hostnames and tokens are not reproduced in the documentation.
- Do not test systems without current, explicit authorization and a clearly defined scope.

## Defensive Recommendations
1. Canonicalize and validate file paths before file access; enforce a fixed base directory.
2. Use safe path-joining APIs and verify that resolved paths remain inside the intended directory.
3. Apply strict server-side file-type allowlists and inspect file content, not just extensions or MIME headers.
4. Generate storage filenames server-side and avoid trusting user-supplied paths.
5. Store uploads outside the web root or on isolated storage.
6. Disable script execution in upload directories.
7. Apply least-privilege filesystem permissions and log upload validation failures.

## Repository Structure

```text
.
├── README.md
├── docs/
│   ├── findings.md
│   ├── methodology.md
│   └── evidence-index.md
└── evidence/
    ├── README.md
    └── *.png
```
