# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in StackPin (including the macOS app, ScreenCaptureKit portal handling, Accessibility click-replay boundary, Ed25519 license verification, or `smolkapps.com/stackpin/`), please report it privately rather than opening a public GitHub issue.

- **Email:** [support@smolkapps.com](mailto:support@smolkapps.com) (Subject: `[Security] StackPin Vulnerability Report`)
- **GitHub Private Reporting:** Use the **Security → Advisories → Report a vulnerability** workflow on this repository if enabled.

Please include:
1. Affected version (`StackPin --version` or DMG filename) and macOS version / CPU architecture.
2. Clear reproduction steps or proof-of-concept.
3. Expected vs. actual security boundary behavior.

You will receive an acknowledgment within 72 hours. Once verified and remediated, fixes will be documented in [CHANGELOG.md](./CHANGELOG.md).

## Scope Notes

- StackPin operates with System Integrity Protection (SIP) fully enabled and does not inject code into other processes.
- `ScreenCaptureKit` portal frames stay on-device in GPU memory (`IOSurface`) and are never transmitted or written to disk during normal operation.
- Pro license certificates (`license.json`) are signed with Ed25519 and bound to local hardware identifiers; update policy and revocation feed checks are strictly consent-gated.
