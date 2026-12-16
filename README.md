# GGShare by GGSTUDIOS

A self-hosted file-sharing server for Windows and other Node.js platforms. Share folders over your local network or the internet, browse and download files from a mobile-friendly web interface, stream media, and optionally share your Windows desktop live.

**Your files stay on the host machine.** GGShare does not require uploading your library to a third-party cloud storage provider.

> **Project status:** The repository currently has no published GitHub Releases. Build the Windows application from source using the instructions below.

## Contents

- [Highlights](#highlights)
- [Requirements](#requirements)
- [Get started on Windows](#get-started-on-windows)
- [Access from other devices](#access-from-other-devices)
- [Run the server directly](#run-the-server-directly)
- [Documentation](#documentation)
- [Repository layout](#repository-layout)
- [Security](#security)
- [Build and contribute](#build-and-contribute)
- [License](#license)

## Highlights

### File sharing
- Share one or multiple folders from a host device.
- Browse, search, and download files through a responsive web interface.
- Download folders as ZIP archives.
- Upload, create folders, rename, and delete files when authenticated as an administrator.
- Recycle-bin support and expiring share links.
- Stream audio and video with HTTP range support; compatible with browsers and VLC.

### Live desktop sharing on Windows
- Share the Windows desktop through the web interface.
- Supports CPU encoding and available NVIDIA, Intel, or AMD hardware encoders.
- Configure stream bitrate and frame rate.

### Network access
- Open the server on the local machine or other devices on the same network.
- Optional internet access through Cloudflare Tunnel or ngrok.
- Cloudflare quick tunnels can provide temporary public links; named tunnels and ngrok static domains can provide stable links.

### Windows companion app
- System-tray application with optional Windows startup.
- Installer and uninstaller.
- Encrypted storage for supported credentials using Windows DPAPI.
- Admin controls for server operations and sharing settings.

## Requirements

| Component | Purpose |
| --- | --- |
| Windows 10 or 11 | Windows companion app and desktop sharing |
| [Node.js LTS](https://nodejs.org/) | Runs the file server |
| [FFmpeg](https://ffmpeg.org/) | Optional desktop streaming support |
| [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/) | Optional Cloudflare Tunnel |
| [ngrok](https://ngrok.com/) 3.20+ | Optional stable public link |

The installer can offer to install supported dependencies through Windows Package Manager (winget). See the [complete setup guide](SETUP.md).

## Get started on Windows

1. Download this repository using **Code → Download ZIP**, or clone it:
   ```powershell
   git clone https://github.com/ganeshgamerz58/GGFILE-HOSTING-SERVER-BY-GGSTUDIOS.git
   ```
2. Extract the archive if you downloaded ZIP.
3. Run `Build.bat`. It uses the .NET Framework C# compiler included with supported Windows installations.
4. When the build completes, run `GGShare-Setup.exe`.
5. Launch GGShare, add the folders you want to share, and set both a **Viewer password** and an **Admin password**.
6. Start the server and open the local link shown by the app.

If Windows SmartScreen displays a warning for a locally built, unsigned executable, verify that you built it from this repository before deciding whether to run it.

## Access from other devices

- **Same device:** open the local address displayed by GGShare.
- **Same Wi-Fi/LAN:** open the LAN address displayed by GGShare from another device.
- **Internet:** configure Cloudflare Tunnel or ngrok in the app.

Do not expose a server to the public internet without setting strong, unique viewer and administrator passwords. Review the [security guide](docs/SECURITY.md) before enabling remote access.

## Run the server directly

The server can run without the Windows tray application on platforms with Node.js. Desktop capture is Windows-only.

Share one folder:

```bash
GG_ROOT=/path/to/folder node server.js
```

Share multiple folders and set passwords:

```bash
GG_ROOTS='["/data/media","/data/documents"]' \
GG_PORT=8080 \
GG_VIEW='replace-with-a-strong-viewer-password' \
GG_ADMIN='replace-with-a-strong-admin-password' \
node server.js
```

On Windows Command Prompt, set environment variables with `set NAME=value` before running `node server.js`.

| Variable | Description | Default |
| --- | --- | --- |
| `GG_ROOT` | Single folder to share | Not set |
| `GG_ROOTS` | JSON array of folders to share | Not set |
| `GG_PORT` | HTTP server port | `8080` |
| `GG_VIEW` | Viewer password | Not set |
| `GG_ADMIN` | Administrator password | Not set |
| `GG_RO` | Set to `1` for read-only mode | Off |
| `GG_UI` | Path to the web interface HTML | Beside `server.js` |
| `GG_ENC`, `GG_BR`, `GG_FPS`, `GG_FFMPEG` | Desktop-stream encoder settings | See source/setup guide |

With no passwords configured, anyone who can reach the server may be able to access its features. Configure authentication before sharing a network or public link.

## Documentation

| Guide | Description |
| --- | --- |
| [Setup guide](SETUP.md) | Step-by-step setup for Windows, Linux, macOS, Android/Termux, and Docker |
| [Architecture](docs/ARCHITECTURE.md) | Main components and how they fit together |
| [Security guide](docs/SECURITY.md) | Passwords, remote access, and safe sharing practices |
| [Versioning](docs/VERSIONING.md) | Version and release policy |
| [Changelog](CHANGELOG.md) | Project change history |
| [Contributing](CONTRIBUTING.md) | How to report issues and propose changes |

## Repository layout

```text
.
├── .github/                 # Issue templates and contribution workflows
├── assets/                  # Project screenshots and visual assets
├── docs/                    # Additional technical documentation
├── Build.bat                # Builds the Windows app and installer
├── GGShare.cs               # Windows system-tray application
├── Setup.cs                 # Windows installer / uninstaller
├── Setup.manifest           # Installer manifest
├── app.ico                  # Windows application icon
├── index.html               # Browser interface
├── server.js                # Node.js file server and APIs
├── SETUP.md                 # Cross-platform setup instructions
├── CHANGELOG.md             # Change history
├── CONTRIBUTING.md          # Contribution guide
└── LICENSE                  # MIT license
```

The build-related source files remain at the repository root because the current `Build.bat` expects those paths.

## Security

GGShare can expose personal files and provide administrative file operations. Share only directories you intend to expose, use strong unique passwords, and understand the tunnel provider and network configuration you choose. The local server uses HTTP; a configured Cloudflare or ngrok tunnel provides the public HTTPS endpoint.

Read [docs/SECURITY.md](docs/SECURITY.md) before enabling internet access. Only share content you own or have permission to distribute.

## Build and contribute

To build the Windows application, run `Build.bat` from the repository root on Windows. For changes, please read [CONTRIBUTING.md](CONTRIBUTING.md), test the affected workflows, and include clear reproduction steps for bug reports.

## License

GGShare is distributed under the [MIT License](LICENSE).
