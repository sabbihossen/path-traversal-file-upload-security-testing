# Findings and Security Analysis

## Path Traversal

| Lab | Control weakness examined | Source-reported outcome |
|---|---|---|
| Simple case | User-controlled filename used in a file path | `/etc/passwd` returned; lab solved |
| Absolute path bypass | Absolute paths accepted despite traversal-sequence blocking | File contents returned; lab solved |
| Non-recursive filter bypass | Traversal filter removes patterns only once | Nested traversal bypass succeeded |
| Superfluous URL-decode | Repeated URL decoding changes filtered input | Double-encoded traversal succeeded |

### Security impact
Depending on the application's privileges and exposed files, path traversal can disclose configuration files, application source, credentials, or operating-system information. The actual impact depends on the accessible paths and process permissions.

## File Upload

| Lab | Control weakness examined | Source-reported outcome |
|---|---|---|
| Unrestricted upload | Inadequate validation of uploaded content | PHP web shell uploaded and executed |
| Content-Type restriction bypass | Trust in client-supplied MIME type | Modified upload accepted and shell executed |
| Upload path traversal | User-controlled upload filename/path | Shell placed in executable location and executed |
| Extension blacklist bypass | Weak extension-denylist validation | Alternative extension accepted and shell executed |

### Security impact
If an uploaded server-side script is stored in an executable location and processed by the web server, an attacker may gain code execution with the privileges of the application process.

## Defensive Controls
- Resolve and canonicalize paths, then enforce containment within a fixed storage directory.
- Reject path separators and unexpected path components where filenames are expected.
- Use a strict server-side extension allowlist combined with content inspection.
- Do not trust the request Content-Type header.
- Generate random server-side filenames and store uploads outside the web root.
- Disable execution permissions and script handlers for upload storage.
- Apply least privilege, size limits, malware scanning where appropriate, and audit logging.

## Evidence Qualification
All outcomes above are attributed to the supplied assignment PDF. The evidence was not independently re-tested during repository creation. No real-world vulnerability claim is made.
