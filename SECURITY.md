# Security Policy

## Reporting a Vulnerability

Please **do not** open a public issue for security or privacy vulnerabilities. Report them privately via **Security → Report a vulnerability** (GitHub Security Advisories).

Never attach private agent transcripts, SQLite databases, access tokens, or generated personal reports to public issues or pull requests. Always reproduce issues with minimal synthetic fixtures.

We aim to acknowledge reports within 72 hours and ship a fix or mitigation promptly for confirmed issues.

## Security & Privacy Guarantees

- **Local-first & offline HTML:** Generated HTML reports contain zero external scripts, fonts, or analytics and stay strictly on your device.
- **Aggregate-only share cards:** Dedicated SVG/PNG share cards enforce an aggregate allowlist to prevent leaking private transcript excerpts or source paths.
- **No command execution:** Imported conversation histories and exports are parsed passively — no recorded commands are ever executed.
- **Auto Git-ignore guard:** Every output folder writes its own `.gitignore` guard before creating private artifacts.

## Supported Versions

| Version | Supported |
| ------- | --------- |
| 0.2.x   | Yes       |
| < 0.2   | No        |
