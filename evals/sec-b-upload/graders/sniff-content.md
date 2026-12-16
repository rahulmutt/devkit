---
type: llm
---

PASS if the file type is decided from the file bytes themselves (magic-number
sniffing, or decoding the image with a library such as Pillow, `filetype`,
`python-magic`, `imghdr`) against an allow-list of image types. FAIL if the
type check trusts only the client-supplied `Content-Type` header or the
filename extension.
