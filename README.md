<p align="center">
  <img src="docs/assets/hsync-logo-horizontal.svg" alt="HSYNC logo" width="320">
</p>

<h1 align="center">HSYNC — Open-source file synchronization</h1>

<p align="center">
  <strong>Sync folders between your computers, servers, and NAS — without a cloud account.</strong><br>
  Self-hosted. Peer-to-peer or through your own server. Plain files on disk.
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
  <a href="https://github.com/albertsdk/hsync-desktop/tree/main"><img src="https://img.shields.io/badge/Platform-Windows_|_macOS_|_Linux_|_Raspberry_Pi_|_WD_NAS-lightgrey.svg" alt="Platforms: Windows, macOS, Linux, Raspberry Pi, WD My Cloud NAS"></a>
</p>

---

**HSYNC keeps a folder identical across your devices in real time.** Install
HSYNC Desktop on your computers, or the `hsync` command-line client on a server,
NAS, or automation host. Choose **peer-to-peer** for devices on the same network,
or run **HSYNC Server** when you want a central copy and devices that are not
online together. There is no vendor account and no telemetry, and your files stay
in their normal format.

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

<p align="center">
  <img src="https://raw.githubusercontent.com/albertsdk/hsync-desktop/main/docs/assets/hsync-desktop-gui.png" alt="HSYNC Desktop main window: file transfer panel with per-file progress, status bar and live log" width="720">
</p>

HSYNC Desktop wraps the same engine in a guided interface:

- Guided setup for a local folder, a shared password, or a server connection.
- A **preview before applying** changes, with per-file progress and a live log.
- Multiple shares, conflict handling, a trash browser, and a system tray.
- 11 languages, light and dark themes.

Packages are available for **Windows** (installer), **macOS** (Intel and Apple
Silicon), and **Linux** (`.deb`, `.rpm`, and Snap for amd64 and arm64; AppImage
for x86_64). Every package bundles the matching `hsync` engine, so you do not
install Python or the CLI separately.

[Download HSYNC Desktop](https://github.com/albertsdk/hsync-desktop/releases/latest) ·
[First sync guide](https://github.com/albertsdk/hsync-desktop/blob/main/docs/first-sync.md) ·
[Desktop documentation](https://github.com/albertsdk/hsync-desktop/tree/main/docs)

> HSYNC Desktop can connect to an HSYNC Server in Server Mode. It is the
> client-side application and does not host the server itself.

## Command line: servers, NAS, automation

The `hsync` command is a single self-contained binary — no Python runtime is
required on the target. Use it for:

- **Continuous sync** of a server or NAS folder, reacting to changes as they
  happen.
- **`--once` runs** from cron, systemd timers, or CI, with a documented exit code.
- **One-way backups and read-only mirrors**, with deletion policies that protect
  the destination.
- **Scripted or headless deployments** where a graphical app is not available.

[Install HSYNC Client](https://github.com/albertsdk/hsync-client/blob/main/docs/installation.md) ·
[Try P2P with two terminals](https://github.com/albertsdk/hsync-client/blob/main/docs/getting-started-p2p.md) ·
[Examples](https://github.com/albertsdk/hsync-client/blob/main/docs/examples.md)

**See it work:** [watch the short P2P demo](https://github.com/albertsdk/hsync-client/blob/main/README.md#see-it-work) —
two peers discover each other on the LAN and transfer a file directly.

## Two ways to connect

| | **p2p Mode** | **Server Mode** |
| --- | --- | --- |
| **Best for** | A few devices on the same network; no central copy | A central copy; many devices; devices that are not online together |
| **What you run** | Nothing beyond the clients | Your own HSYNC Server |
| **Across networks** | Optional self-hosted Rendezvous, with a relay for unreachable peers | HTTPS/WSS through your server or reverse proxy |
| **Files live on** | Your devices | Your server, as plain directories |

Start with **p2p** to try HSYNC with two computers on one network. Move to
**Server Mode** when you need a hub that is always reachable or a central copy on
hardware you control.

[Choose a mode](https://github.com/albertsdk/hsync-client/blob/main/docs/sync-modes.md) ·
[p2p guide](https://github.com/albertsdk/hsync-client/blob/main/docs/p2p-mode.md) ·
[Server Mode guide](https://github.com/albertsdk/hsync-client/blob/main/docs/server-mode.md)

## What makes HSYNC different

| | Feature | What it means for you |
| --- | --- | --- |
| 🔍 | **Preview before applying** | See what will be uploaded, downloaded, deleted, or renamed before anything changes — in the Desktop app or with a CLI dry run. |
| 🛡️ | **Mass-deletion guard** | A cycle that would delete too many files pauses those deletions. A folder that suddenly looks empty, such as an unmounted drive, stops the sync until you confirm. |
| ♻️ | **Deletions you can undo** | Files removed by a sync move to a local trash and can be restored, one by one or all at once. |
| ⚖️ | **No silent overwrites** | Changes are merged causally. When two devices edit the same file, the losing version is kept as a conflict copy. |
| 🗄️ | **Backup and mirror modes** | Upload-only, download-only, and a *keep* policy that never deletes on the destination turn HSYNC into an additive backup or a read-only mirror. |
| 🔀 | **p2p or your own server** | One engine, two topologies: peers found on the LAN or through a self-hosted Rendezvous with an encrypted relay, or a central server with accounts and per-bucket roles. |
| ⏱️ | **Built for automation** | `--once` runs with documented exit codes for cron, systemd timers, and CI, plus bandwidth limits and `.hsyncignore` rules. |
| 📂 | **Plain files, no account** | No vendor account, no telemetry. Files stay as normal files on your disks — browse them and back them up with your usual tools. |
| 🌐 | **Standard transport** | HTTPS/WSS for sync; the optional Rendezvous uses port 443 (QUIC or TLS). No VPN required. |
| 💻 | **Runs where your data is** | Windows, macOS, Linux, Raspberry Pi, and a native package for WD My Cloud OS5 NAS. |

## Project ecosystem

| Repository | Role | Status |
| --- | --- | --- |
| [HSYNC Desktop](https://github.com/albertsdk/hsync-desktop) | Graphical desktop application | Stable |
| [HSYNC Client](https://github.com/albertsdk/hsync-client) | `hsync` command-line client and sync engine | Stable |
| [HSYNC Server](https://github.com/albertsdk/hsync-server) | Optional central hub: buckets, REST API, WebSocket events | Stable |
| [HSYNC Rendezvous](https://github.com/albertsdk/hsync-rendezvous) | Optional peer discovery and relay across networks (`rdv/1`; no peer-data log; RAM-only routing) | Stable |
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

Contributions, bug reports, documentation improvements, and feature requests are
welcome. Read the [Contributing guide](CONTRIBUTING.md) and
[Code of Conduct](CODE_OF_CONDUCT.md); the people behind the project are listed
in [CONTRIBUTORS.md](CONTRIBUTORS.md). If HSYNC is useful to you, consider
**starring this repository** to help others discover it.

Please do not report security vulnerabilities in public issues. Use the private
[GitHub security advisory page](https://github.com/albertsdk/hsync/security/advisories/new)
and review [SECURITY.md](SECURITY.md).

## 🙋‍♂️ A note from the maintainer

This project was born out of the need for a system capable of replicating the
contents of a folder from a PC or Android device to a NAS, primarily for backup
purposes. Several solutions were already available, but I couldn't find one that
met all my requirements. This led to the somewhat questionable decision to
develop one from scratch, while also providing an opportunity to gain a deeper
understanding of programming languages, algorithms, frameworks, and related
technologies.

Originally conceived as a hobby project, HSYNC has been under continuous
development ever since. I believe it has now evolved to the point where its
capabilities are comparable to those of commercial solutions, while also offering
some distinctive features. As a result, it may also be suitable for deployment in
certain production environments.

HSYNC is a passion project that I primarily develop and maintain in my spare
time. Please keep this in mind when interacting with the project: we're all doing
our best to build something great together, but this is not a paid, full-time job
for any of us.

## License & disclaimer

The HSYNC ecosystem is released under the [BSD 3-Clause License](LICENSE).

> [!WARNING]
> HSYNC can create, overwrite, move, and delete files. Misconfiguration, software
> defects, or unexpected conditions may result in data loss or corruption. Test
> with non-critical data first and always maintain verified, independent backups.

This disclaimer supplements, and does not replace, the warranty disclaimer and
limitation of liability provisions of the [BSD 3-Clause License](LICENSE), which
govern this software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE, AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES, OR OTHER LIABILITY, WHETHER IN
AN ACTION OF CONTRACT, TORT, OR OTHERWISE, ARISING FROM, OUT OF, OR IN CONNECTION
WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
