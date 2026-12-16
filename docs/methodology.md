# Testing Methodology

## 1. Path Traversal

The source assignment describes capturing image requests in Burp Suite and identifying the `filename` parameter as user-controlled input. The four labs examined different weaknesses in path handling:

- Basic traversal using parent-directory sequences.
- Absolute path acceptance when traversal sequences are blocked.
- Non-recursive filtering that can be bypassed by nested traversal syntax.
- Superfluous URL decoding, where a second decoding pass changes the meaning of filtered input.

The source reports that the lab application returned `/etc/passwd` in each of the four exercises and displayed the PortSwigger lab-solved state.

## 2. File Upload

The four file-upload labs explored:

- Uploading a PHP web shell when file validation is unrestricted.
- Changing a request's Content-Type to an allowed image MIME type.
- Using path traversal in a filename to influence the upload destination.
- Bypassing a server-side extension blacklist with an alternative extension.

The source assignment reports successful web-shell execution in the controlled labs.

## 3. Evidence Handling

- Screenshots were rendered from the supplied 30-page PDF.
- The original cover page and training-provider branding were excluded from the repository.
- Evidence filenames use a sequential index and source PDF page number.
- This packaging process does not claim independent reproduction of the tests.
