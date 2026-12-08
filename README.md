<p align="center">
  <img src="docs/assets/hsync-logo-horizontal.svg" alt="HSYNC logo" width="320">
</p>

<h1 align="center">HSYNC — Open-source File Synchronization</h1>

<p align="center">
  <strong>Your files. Your devices. Your control.</strong><br>
  Self-hosted, real-time file synchronization for computers, servers and NAS devices.
</p>

<p align="center">
  <a href="https://github.com/albertsdk/hsync-desktop/releases"><img src="https://img.shields.io/github/v/release/albertsdk/hsync-desktop" alt="Latest release"></a>
  <a href="https://github.com/albertsdk/hsync/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-BSD--3--Clause-brightgreen.svg" alt="BSD 3-Clause License"></a>
  <a href="https://github.com/albertsdk/hsync-desktop/tree/main"><img src="https://img.shields.io/badge/Platform-Linux_|_macOS_|_Windows_|_WD_My_Cloud_OS5-lightgrey.svg" alt="Platform"></a>
</p>

<p align="center">
  <a href="https://github.com/albertsdk/hsync-desktop/releases/latest">Download HSYNC Desktop</a> ·
  <a href="https://github.com/albertsdk/hsync-client/releases/latest">Download HSYNC Client</a> ·
  <a href="#getting-started">Get started</a> ·
  <a href="#documentation">Documentation</a>
</p>

---

**HSYNC** (HTTP Synchronization) is a fast, secure, **self-hosted real-time file synchronization platform** that keeps selected folders identical across your devices using standard web protocols.

Install the client on the machines that matter—laptops, desktops, home servers, NAS, or cloud VMs—point them to a folder, and every change (additions, edits, renames, or deletions) appears on the other devices within seconds. There are no third-party accounts, no tracking, and no external services in the data path: HSYNC runs entirely on hardware you own, and your files remain in their original format, directly browsable on disk.

You choose how your devices connect: through **your own central server** or directly in **peer-to-peer (P2P) mode**. Because HSYNC operates over standard HTTPS, it works reliably through firewalls and proxies where custom protocols, SSH, or VPNs are not an option.

> **Important:** HSYNC creates, modifies, moves, and deletes files as part of synchronization. Before using it with important data, test your configuration and keep verified, independent backups. Synchronization is not a substitute for backup.

## What can you do with HSYNC?

| Use case | How HSYNC helps |
| --- | --- |
| **Keep computers in sync** | Keep a folder aligned across laptops, desktops, and servers as files change. |
| **Sync with a NAS** | Use your own NAS or server as the central storage point, or connect devices directly. |
| **One-way backup workflow** | Push files one-way to a server or NAS, optionally without propagating deletions so removed source files stay safe at the destination. |
| **Publish a mirror (download-only)** | Let receiving devices download updates without ever writing changes back. |
| **Share files between devices** | Drop a file into a synced folder and let other devices receive it automatically. |
| **Work across networks** | Use Server Mode, or add an optional Rendezvous node so P2P devices can find each other over the Internet. |
| **Automate synchronization** | Run one-shot syncs from scripts, cron, or systemd timers, or keep a background service running in real time. |

For concrete setups and configuration details, see the [HSYNC Client examples](https://github.com/albertsdk/hsync-client/blob/main/docs/examples.md).

## Two ways to connect

HSYNC supports two modes. Choose the one that best fits each synchronization group.

### Server Mode — synchronize through your own hub

A self-hosted **HSYNC Server** stores the shared folders (called *buckets*) and coordinates connected devices. Clients upload changes to the server, which immediately notifies other devices so they can download the updates.

```mermaid
flowchart LR
    A["Device A<br/>HSYNC Client"] <-->|"HTTPS + WebSocket"| S["Your HSYNC Server<br/>Buckets + events"]
    B["Device B<br/>HSYNC Client"] <-->|"HTTPS + WebSocket"| S
```

**Choose Server Mode when:**

* Devices are on different networks or need to synchronize over the Internet.
* You want a central copy on hardware you control.
* Devices are not always online at the same time.
* You manage multiple devices, users, or separate folders from one hub.

[Server Mode guide](https://github.com/albertsdk/hsync-client/blob/main/docs/server-mode.md) · [HSYNC Server](https://github.com/albertsdk/hsync-server)

### p2p Mode — synchronize without a central server

In P2P mode, devices on the same local network discover each other automatically and sync directly, without a central server storing a copy of your files.

```mermaid
flowchart LR
    A["Device A<br/>HSYNC Client"] <-->|"Direct HTTPS<br/>P2P sync"| B["Device B<br/>HSYNC Client"]
    A -.->|"Peer discovery<br/>when needed"| R["Optional HSYNC<br/>Rendezvous"]
    B -.->|"Peer discovery<br/>when needed"| R
```

If your devices are on different networks, an optional self-hosted **HSYNC Rendezvous** node helps them find each other. It acts only as a meeting point, never as a file store: transfers happen directly between devices. If a direct connection is blocked by a network, the node can relay the encrypted traffic without ever being able to read your files.

**Choose p2p Mode when:**

* Devices are on the same local network and you want the fastest direct transfers.
* You prefer not to set up or maintain a central server.
* You want direct device-to-device sync (with an optional Rendezvous node across networks).

[p2p Mode guide](https://github.com/albertsdk/hsync-client/blob/main/docs/p2p-mode.md) · [Internet P2P and Rendezvous](https://github.com/albertsdk/hsync-client/blob/main/docs/p2p-rendezvous.md) · [HSYNC Rendezvous](https://github.com/albertsdk/hsync-rendezvous)

### Which mode should I choose?

| Your situation | Recommended mode |
| --- | --- |
| Devices need a central copy on your own server or NAS | Server Mode |
| Devices are often offline at different times | Server Mode |
| You manage multiple devices or users through one hub | Server Mode |
| A few devices share the same local network | p2p Mode |
| You want direct synchronization without a central file store | p2p Mode |
| P2P devices are on different networks | p2p Mode + optional Rendezvous |

## Choose your HSYNC interface

The **HSYNC Client** is the core synchronization engine. Desktop and Android apps build on it to give you a graphical interface, and all of them can sync together in the same group.

| Component | What it is | Platform & Status |
| --- | --- | --- |
| [HSYNC Desktop](https://github.com/albertsdk/hsync-desktop) | Graphical app to set up connections, start/stop sync, watch transfers, and manage conflicts. | Windows, macOS, Linux · ✅ Stable |
| [HSYNC Client](https://github.com/albertsdk/hsync-client) | Command-line tool (`hsync`) and sync engine. Ideal for scripts, servers, and NAS devices. | Windows, macOS, Linux, WD My Cloud OS5 · ✅ Stable |
| [HSYNC Android](https://github.com/albertsdk/hsync-android) | Mobile app for synchronizing device folders. | Android (SDK 33+) · 🚧 In development |

### HSYNC Desktop

Prefer a graphical interface? HSYNC Desktop lets you control everything without using the command line.

<p align="center">
  <img src="https://raw.githubusercontent.com/albertsdk/hsync-desktop/main/docs/assets/hsync-desktop-gui.png" alt="HSYNC Desktop main window: file transfer panel with per-file progress, status bar and live log" width="720">
</p>

[Download HSYNC Desktop](https://github.com/albertsdk/hsync-desktop/releases/latest) · [Desktop documentation](https://github.com/albertsdk/hsync-desktop/tree/main/docs)

### See P2P synchronization in action

Two devices discovering each other on the local network and synchronizing a file directly:

## Getting started

### I want a graphical application

1. Open the [HSYNC Desktop releases](https://github.com/albertsdk/hsync-desktop/releases/latest) and download the installer for your operating system.
2. Install and launch HSYNC Desktop.
3. Follow the setup guide for [Windows](https://github.com/albertsdk/hsync-desktop/blob/main/docs/getting-started-windows.md), [macOS](https://github.com/albertsdk/hsync-desktop/blob/main/docs/getting-started-macos.md), or [Linux](https://github.com/albertsdk/hsync-desktop/blob/main/docs/getting-started.md).

### I want the command-line client

1. Install it via the [HSYNC Client installation guide](https://github.com/albertsdk/hsync-client/blob/main/docs/installation.md).
2. Follow the walkthrough for [p2p Mode](https://github.com/albertsdk/hsync-client/blob/main/docs/getting-started-p2p.md) or [Server Mode](https://github.com/albertsdk/hsync-client/blob/main/docs/getting-started-server.md).
3. Check the [examples](https://github.com/albertsdk/hsync-client/blob/main/docs/examples.md) for backups, read-only mirrors, NAS setups, and automation.

### I want to run my own synchronization server

1. Visit the [HSYNC Server repository](https://github.com/albertsdk/hsync-server).
2. Install it with Docker or natively using the [Getting Started guide](https://github.com/albertsdk/hsync-server/blob/main/docs/getting-started.md).
3. For Internet-facing setups, read the [production deployment guide](https://github.com/albertsdk/hsync-server/blob/main/docs/deployment.md).

## Features at a glance

### Synchronization & reliability

* **Real-time or scheduled:** syncs automatically as soon as files are saved, or runs on demand from scripts.
* **Flexible directions:** bidirectional, upload-only, or download-only for a mirror that never writes back, plus a dry-run preview mode to see changes before applying them.
* **Deletions stay deleted:** a file deleted on one device won't silently reappear from another, with configurable deletion and conflict policies.
* **Ignore patterns:** exclude temporary or unwanted files using `.hsyncignore`.
* **Smart, resilient transfers:** resumes interrupted uploads, transfers only changed parts of large files (delta transfer), uses fast Zstandard compression, and verifies every file with SHA-256 integrity checks.
* **Bandwidth control:** set upload and download speed limits when needed.

### Privacy, security & operations

* **Encrypted everywhere:** all network traffic is protected with TLS encryption.
* **Verified device identity:** each device has a unique cryptographic identity and verifies peers on first connection, rejecting unrecognized changes.
* **Access control:** isolated buckets with API-key authentication in Server Mode, and optional shared group keys to keep P2P groups private on shared networks.
* **Ready for servers & automation:** Docker-ready deployment, structured logging, Prometheus metrics, and rate limiting.

## How HSYNC compares

| Tool | Protocol | HTTP-Native | Real-Time Sync | Plain Files on Disk | Architecture |
| --- | --- | --- | --- | --- | --- |
| **HSYNC** | HTTP / HTTPS | ✅ | ✅ | ✅ | Central Server & P2P |
| **Syncthing** | Custom (BEP) | ❌ | ✅ | ✅ | P2P |
| **Nextcloud** | WebDAV (HTTP) | ✅ | ⚠️ ¹ | ✅ | Client-Server |
| **Seafile** | HTTP / HTTPS | ✅ | ⚠️ ¹ | ❌ ² | Client-Server |
| **rsync** | SSH / Daemon | ❌ | ❌ | ✅ | Client-Server |
| **Rclone** | S3, SFTP, etc. | ⚠️ ³ | ❌ | ⚠️ ⁴ | Client-Server |

> **¹** Relies on desktop client polling/watching rather than native WebSocket push events.<br>
> **²** Stores files in a proprietary internal format that cannot be browsed directly on disk without the server.<br>
> **³** HTTP backend is read-only; syncing requires other protocols.<br>
> **⁴** Encrypted backends store files in an opaque format.

## Project ecosystem

HSYNC is organized into focused repositories that share the same open protocol and data model:

| Repository | Role | Status |
| --- | --- | --- |
| [HSYNC Desktop](https://github.com/albertsdk/hsync-desktop) | Graphical desktop application | ✅ Stable |
| [HSYNC Client](https://github.com/albertsdk/hsync-client) | Synchronization engine and command-line client | ✅ Stable |
| [HSYNC Server](https://github.com/albertsdk/hsync-server) | Optional central hub, bucket storage, REST API, and WebSocket events | ✅ Stable |
| [HSYNC Rendezvous](https://github.com/albertsdk/hsync-rendezvous) | Optional peer-discovery and relay node for P2P across networks (no-log, RAM-only) | ✅ Stable |
| [HSYNC Common](https://github.com/albertsdk/hsync-common) | Shared library, data models, and versioned protocol definitions | ✅ Stable |
| [HSYNC WD My Cloud OS5](https://github.com/albertsdk/hsync-wd-os5) | Installer and NAS web UI for WD My Cloud OS5 | ✅ Stable |
| [HSYNC Android](https://github.com/albertsdk/hsync-android) | Android mobile application | 🚧 In development |

## Documentation

* **Desktop application:** [HSYNC Desktop docs](https://github.com/albertsdk/hsync-desktop/tree/main/docs)
* **Client installation & usage:** [HSYNC Client docs](https://github.com/albertsdk/hsync-client/tree/main/docs)
* **Server installation & deployment:** [HSYNC Server docs](https://github.com/albertsdk/hsync-server/tree/main/docs)
* **P2P connectivity:** [p2p Mode](https://github.com/albertsdk/hsync-client/blob/main/docs/p2p-mode.md) and [P2P Rendezvous](https://github.com/albertsdk/hsync-client/blob/main/docs/p2p-rendezvous.md)
* **Shared protocol:** [HSYNC Common protocol docs](https://github.com/albertsdk/hsync-common/tree/main/docs)
* **Rendezvous service:** [HSYNC Rendezvous docs](https://github.com/albertsdk/hsync-rendezvous/tree/main/docs)

## Contributing & Security

Contributions, bug reports, documentation improvements, and feature requests are welcome. Read the [Contributing guide](CONTRIBUTING.md) and [Code of Conduct](CODE_OF_CONDUCT.md) to get started; the people behind the project are listed in [CONTRIBUTORS.md](CONTRIBUTORS.md). If HSYNC is useful to you, consider **starring this repository** to help others discover it.

Please do not report security vulnerabilities in public issues. Use the private [GitHub security advisory page](https://github.com/albertsdk/hsync/security/advisories/new) and review [SECURITY.md](SECURITY.md).

## 🙋‍♂️ A note from the maintainer

This project was born out of the need for a system capable of replicating the contents of a folder from a PC or Android device to a NAS, primarily for backup purposes. Several solutions were already available, but I couldn't find one that met all my requirements. This led to the somewhat questionable decision to develop one from scratch, while also providing an opportunity to gain a deeper understanding of programming languages, algorithms, frameworks, and related technologies.

Originally conceived as a hobby project, HSYNC has been under continuous development ever since. I believe it has now evolved to the point where its capabilities are comparable to those of commercial solutions, while also offering some distinctive features. As a result, it may also be suitable for deployment in certain production environments.

HSYNC is a passion project that I primarily develop and maintain in my spare time. Please keep this in mind when interacting with the project: we're all doing our best to build something great together, but this is not a paid, full-time job for any of us.

## License & Disclaimer

The HSYNC ecosystem is released under the [BSD 3-Clause License](LICENSE).

> [!WARNING]
> HSYNC can create, overwrite, move, and delete files. Misconfiguration, software defects, or unexpected conditions may result in data loss or corruption. Test with non-critical data first and always maintain verified, independent backups.

This disclaimer supplements, and does not replace, the warranty disclaimer and limitation of liability provisions of the [BSD 3-Clause License](LICENSE), which govern this software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES, OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT, OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
