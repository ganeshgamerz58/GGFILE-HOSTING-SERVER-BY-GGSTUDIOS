# GGShare architecture

This document describes the repository's main components at a high level.

## Components

| Path | Responsibility |
| --- | --- |
| `server.js` | Node.js HTTP server, shared-folder access, authentication, file operations, media responses, and server-side APIs |
| `index.html` | Browser interface for browsing shared files, media, live screen viewing, and available administration controls |
| `GGShare.cs` | Windows system-tray companion application and server process management |
| `Setup.cs` | Windows installer and uninstaller |
| `Setup.manifest` | Windows application manifest |
| `Build.bat` | Compiles the Windows app and installer using the .NET Framework compiler |
| `SETUP.md` | Platform-specific installation and operation instructions |

## Runtime overview

1. The host starts `server.js` with one shared folder (`GG_ROOT`) or a JSON array of folders (`GG_ROOTS`).
2. The server exposes the web interface and file-sharing endpoints over HTTP.
3. A browser or compatible media player connects using the host address and configured port.
4. When used, the Windows companion app helps configure and manage the server and optional tunnel connection.
5. Live desktop capture is an optional Windows feature and depends on FFmpeg and an available encoder.

## Build notes

Run `Build.bat` from the repository root on Windows. It expects the source files and assets to remain at their current root paths. Keep those paths in sync if the build process is changed.
