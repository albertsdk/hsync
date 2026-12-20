# Security Policy

## Supported Versions

Security fixes are applied to the latest version of each project in the
HSYNC family. See the individual project's `SECURITY.md` for their
version-specific support table.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, use GitHub's private vulnerability reporting:

1. Open the **Security** tab of the relevant repository.
2. Click **Report a vulnerability** to start a private advisory.

Please include the affected project and version, steps to reproduce, the
impact, and any suggested mitigation. Allow a reasonable time for a fix
before any public disclosure. We aim to acknowledge reports within a few
days and to keep you informed of remediation progress.

## Security Model

HSYNC runs in two modes: **p2p**, where clients sync directly with each
other, and **Server Mode**, where clients sync through a self-hosted HSYNC
Server. Key security controls across the ecosystem:

- **Server Mode authentication** — all data endpoints require a Bearer API
  key, compared in constant time. WebSocket clients authenticate with an
  `auth` frame before any event is processed.
- **p2p authentication** — peers of a group share a secret (a passphrase,
  from which the client derives the group key with scrypt, or a raw group
  key); peers without it are rejected. Without a shared secret, p2p is
  read-only unless unauthenticated writes are explicitly enabled.
- **Transport security** — p2p connections are always HTTPS/WSS. P2P peers
  use persistent self-signed identities with connection-level fingerprint
  pinning (TOFU). HSYNC Server supports TLS directly or behind a reverse
  proxy.
- **Rendezvous** — the optional Rendezvous node keeps its routing table in
  RAM only and logs no peer data. When it relays traffic between peers that
  cannot reach each other, it forwards their end-to-end TLS stream and never
  sees file contents or credentials.
- **Rate limiting** — the server applies per-IP limits on uploads,
  downloads, WebSocket connections, and general endpoints, plus
  per-connection WebSocket message throttling.
- **Path-traversal protection** — bucket and filename validation reject
  unsafe paths.
- **Integrity** — SHA-256 verification on every file transfer.

For component-specific hardening recommendations, see the individual
project's `SECURITY.md`.