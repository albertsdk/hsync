<p align="center">
  <img src="docs/assets/hsync-social-preview.png" alt="HSYNC — Self-hosted, real-time file sync. Peer-to-peer or through your own server. Plain files on disk. No cloud account. Windows, macOS, Linux, Raspberry Pi, NAS. Screenshot of the HSYNC Desktop main window.">
</p>

<p align="center">
  <a href="https://github.com/albertsdk/hsync-desktop/releases/latest">Download HSYNC Desktop</a> ·
  <a href="https://github.com/albertsdk/hsync-client/releases/latest">Install the CLI</a> ·
  <a href="#start-here">Get started</a> ·
  <a href="#documentation">Documentation</a>
</p>

<p align="center">
  <a href="https://github.com/albertsdk/hsync-desktop/releases"><img src="https://img.shields.io/github/v/release/albertsdk/hsync-desktop?label=desktop" alt="Latest Desktop release"></a>
  <a href="https://github.com/albertsdk/hsync-client/releases"><img src="https://img.shields.io/github/v/release/albertsdk/hsync-client?label=cli" alt="Latest CLI release"></a>
  <a href="https://github.com/albertsdk/hsync/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-BSD--3--Clause-brightgreen.svg" alt="BSD 3-Clause License"></a>
</p>

---

**HSYNC keeps a folder identical across your devices in real time.** Install
HSYNC Desktop on your computers, or the `hsync` command-line client on a server,
NAS, or automation host. Choose **peer-to-peer** for devices on the same network,
or run **HSYNC Server** when you want a central copy and devices that are not
online together.

> [!TIP]
> **Try it with a test folder first.** HSYNC propagates additions, edits, renames,
> and deletions. It is not a backup: keep an independent, verified backup of
> anything important.

## Start here

| I want to… | Start with |
| --- | --- |
| Use a graphical app on Windows, macOS, or Linux | [HSYNC Desktop](#desktop-the-easiest-way-to-start) |
| Run the CLI on a server, NAS, or in scripts | [HSYNC Client](#command-line-servers-nas-automation) |
| Keep a central copy, or sync devices that are not online together | [HSYNC Server](https://github.com/albertsdk/hsync-server) |
| Sync across networks without a central file store | [p2p + optional Rendezvous](https://github.com/albertsdk/hsync-client/blob/main/docs/p2p-rendezvous.md) |
| Use a WD My Cloud OS5 NAS | [HSYNC WD My Cloud OS5](https://github.com/albertsdk/hsync-wd-os5) |

## Desktop: the easiest way to start

HSYNC Desktop has a guided setup, per-file progress, a live log, system tray
integration, multiple shares, 11 languages, and light and dark themes.

Packages are available for **Windows** (installer), **macOS** (Intel and Apple
silicon), and **Linux** (`.deb`, `.rpm`, AppImage, Snap, or a standalone binary).
Every package bundles the `hsync` engine, so you do not install Python or the
CLI separately. Desktop connects to an HSYNC Server but does not host one.

[Download HSYNC Desktop](https://github.com/albertsdk/hsync-desktop/releases/latest) ·
[First sync guide](https://github.com/albertsdk/hsync-desktop/blob/main/docs/first-sync.md) ·
[Desktop documentation](https://github.com/albertsdk/hsync-desktop/tree/main/docs)

## Command line: servers, NAS, automation

The `hsync` command is a single self-contained binary; no Python runtime is
required. Use it for continuous sync, `--once` runs from cron, systemd timers,
or CI (with documented exit codes), one-way backups and read-only mirrors, and
headless deployments.

[Install HSYNC Client](https://github.com/albertsdk/hsync-client/blob/main/docs/installation.md) ·
[Try P2P with two terminals](https://github.com/albertsdk/hsync-client/blob/main/docs/getting-started-p2p.md) ·
[Examples](https://github.com/albertsdk/hsync-client/blob/main/docs/examples.md) ·
[Short p2p demo](https://github.com/albertsdk/hsync-client/blob/main/README.md#see-it-work)

## Two ways to connect

| | **p2p Mode** | **Server Mode** |
| --- | --- | --- |
| **Best for** | A few devices on the same network; no central copy | A central copy; many devices; devices that are not online together |
| **What you run** | Nothing beyond the clients | Your own HSYNC Server |
| **Across networks** | Optional self-hosted Rendezvous, with a relay for unreachable peers | HTTPS/WSS through your server or reverse proxy |
| **Files live on** | Your devices | Your server, as plain directories |

Start with **p2p** to try HSYNC with two computers on one network. Move to
**Server Mode** when you need an always-reachable hub or a central copy.

[Choose a mode](https://github.com/albertsdk/hsync-client/blob/main/docs/sync-modes.md) ·
[p2p guide](https://github.com/albertsdk/hsync-client/blob/main/docs/p2p-mode.md) ·
[Server Mode guide](https://github.com/albertsdk/hsync-client/blob/main/docs/server-mode.md)

## What makes HSYNC different

- 🎬 **Large files start before they are finished.** With early transfer, a
  recording or a long export is copied while it is still being written, and
  appears on the other devices only when complete. Off by default: enable it on
  every device that should
  [send or receive early](https://github.com/albertsdk/hsync-client/blob/main/docs/configuration.md#early-transfer-of-large-files).
- 🔍 **Preview before applying.** See what will be uploaded, downloaded, deleted,
  or renamed first, in Desktop or with a CLI dry run.
- 🛡️ **Mass-deletion guard.** A cycle that would delete too many files pauses
  those deletions; a folder that suddenly looks empty (an unmounted drive) stops
  the sync until you confirm.
- ♻️ **Deletions you can undo.** Files removed by a sync go to a local trash and
  can be restored.
- ⚖️ **No silent overwrites.** When two devices edit the same file, the losing
  version is kept as a conflict copy.
- 🗄️ **Backup and mirror modes.** Upload-only, download-only, and a *keep*
  policy that never deletes on the destination.
- 🔀 **p2p or your own server.** Peers found on the LAN or through a
  self-hosted Rendezvous with an encrypted relay, or a central server with
  accounts and per-bucket roles.
- 🧩 **Less load on one device, only the changes.** In p2p a file can come from
  any device that already has it, not only from the coordinating one, and a large
  file that changed sends only its changed parts.
- 🔗 **Temporary sharing.** From Desktop, share a folder for one session with an
  invite, without setting up a permanent sync. See
  [Share a folder temporarily](https://github.com/albertsdk/hsync-desktop/blob/main/docs/temporary-sharing.md).
- ⏱️ **Built for automation.** `--once` runs, bandwidth limits, and
  `.hsyncignore` rules.
- 📂 **Plain files, no account.** No vendor account and no telemetry.
- 🌐 **Standard transport.** HTTPS/WSS for sync; the optional Rendezvous uses
  port 443 (QUIC or TLS). No VPN required.
- 💻 **Runs where your data is.** Windows, macOS, Linux, Raspberry Pi, and WD My
  Cloud OS5 NAS.

## Project ecosystem

| Repository | Role | Status |
| --- | --- | --- |
| [HSYNC Desktop](https://github.com/albertsdk/hsync-desktop) | Graphical desktop application | Stable |
| [HSYNC Client](https://github.com/albertsdk/hsync-client) | `hsync` command-line client and sync engine | Stable |
| [HSYNC Server](https://github.com/albertsdk/hsync-server) | Optional central hub: buckets, REST API, WebSocket events | Stable |
| [HSYNC Rendezvous](https://github.com/albertsdk/hsync-rendezvous) | Optional peer discovery and relay across networks | Stable |
| [HSYNC Common](https://github.com/albertsdk/hsync-common) | Shared library, data models, and versioned protocol | Stable |
| [HSYNC WD My Cloud OS5](https://github.com/albertsdk/hsync-wd-os5) | NAS package and web UI for WD My Cloud OS5 | Stable |
| HSYNC Android | Android application (repository not yet public) | In development |

## Documentation

- **Desktop:** [documentation](https://github.com/albertsdk/hsync-desktop/tree/main/docs) ·
  [first sync](https://github.com/albertsdk/hsync-desktop/blob/main/docs/first-sync.md)
- **Client:** [documentation](https://github.com/albertsdk/hsync-client/tree/main/docs) ·
  [installation](https://github.com/albertsdk/hsync-client/blob/main/docs/installation.md) ·
  [examples](https://github.com/albertsdk/hsync-client/blob/main/docs/examples.md)
- **Server:** [documentation](https://github.com/albertsdk/hsync-server/tree/main/docs) ·
  [getting started](https://github.com/albertsdk/hsync-server/blob/main/docs/getting-started.md) ·
  [deployment](https://github.com/albertsdk/hsync-server/blob/main/docs/deployment.md)
- **Rendezvous:** [documentation](https://github.com/albertsdk/hsync-rendezvous/tree/main/docs)
- **WD My Cloud OS5:** [installation](https://github.com/albertsdk/hsync-wd-os5/blob/main/docs/installation.md)
- **Protocol:** [shared specification and fixtures](https://github.com/albertsdk/hsync-common/tree/main/docs)

## Contributing & security

Contributions, bug reports, and feature requests are welcome. Read the
[Contributing guide](CONTRIBUTING.md) and [Code of Conduct](CODE_OF_CONDUCT.md);
the people behind the project are listed in [CONTRIBUTORS.md](CONTRIBUTORS.md).

Do not report security vulnerabilities in public issues. Use the private
[GitHub security advisory page](https://github.com/albertsdk/hsync/security/advisories/new)
and see [SECURITY.md](SECURITY.md).

## A note from the maintainer

HSYNC started from a personal need: replicating a folder from a PC or an Android
device to a NAS, mainly for backup. None of the tools I tried met all my
requirements, so I built one, and used it to learn the languages, algorithms,
and frameworks involved along the way. What began as a hobby has grown into a
complete ecosystem under continuous development.

HSYNC is developed in spare time. Please keep that in mind when you open an
issue or a pull request.

## License & disclaimer

The HSYNC ecosystem is released under the [BSD 3-Clause License](LICENSE).

> [!WARNING]
> HSYNC can create, overwrite, move, and delete files. Misconfiguration, software
> defects, or unexpected conditions may result in data loss or corruption. Test
> with non-critical data first and always maintain verified, independent backups.

This disclaimer supplements, and does not replace, the warranty disclaimer and
limitation of liability of the [BSD 3-Clause License](LICENSE): the software is
provided "as is", without warranty of any kind.
