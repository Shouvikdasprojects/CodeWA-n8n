# Security Policy

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues.

Instead, report them privately using one of these channels:

- **GitHub Security Advisories** — [Open a private advisory](https://github.com/Shouvikdasprojects/CodeWA-n8n/security/advisories/new)
- **Email** — **shouvikdaswork@gmail.com**

Include as much detail as possible:

- Affected node or credential file and package version
- Impact and reproduction steps or proof of concept
- CodeWA server version and n8n version used

## Security Best Practices

- Never hardcode API keys or webhook secrets in workflow JSON exports.
- Always configure a strong 16+ character HMAC webhook secret (`X-OpenWA-Signature` verification).
- Keep dependencies updated and avoid unresolved expressions in security-sensitive fields.

## Response

We aim to acknowledge reports within **48 hours** and coordinate a fix or advisory promptly.
