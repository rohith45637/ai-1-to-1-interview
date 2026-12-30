# Security Policy

## Supported Versions

Security updates and dependency patches are applied on the default `main` branch.

| Version / Branch | Supported |
| :--- | :--- |
| `main` | Yes |
| Older snapshots | No |

## Reporting a Vulnerability

If you discover a security vulnerability in this repository (such as an exposed credential, authentication flaw, injection vector, or unsafe file handling), please report it privately rather than opening a public issue:

- **Contact:** `rohiithsaravanakumar@gmail.com`
- **Subject Prefix:** `[SECURITY] ai-1-to-1-interview`
- **Include:** Steps to reproduce, affected file/endpoint, and potential impact.

You can expect an initial acknowledgment within 72 hours.

## Repository Security Practices

- Store `GEMINI_API_KEY` and database credentials in `backend/.env` (never commit `.env` files; use `backend/.env.example` as a template).
- Restrict `CORS_ORIGINS` to trusted frontend origins in production instead of wildcard `*`.
- Uploaded resumes (`.pdf`, `.docx`) are validated against `MAX_UPLOAD_SIZE_MB` before parsing.
