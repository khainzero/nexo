<p align="center">
  <img src="imagenes/icono.png" width="112" alt="Nexo icon">
</p>

<h1 align="center">Nexo</h1>

<p align="center">
  Remote session manager for macOS, Windows and Linux.<br>
  SSH, RDP, VNC, SFTP, SCP, FTP/FTPS, SMB, Telnet and serial in a single window.
</p>

<p align="center">
  <a href="#downloads"><b>Downloads</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#changelog">Changelog</a> ·
  <a href="#license">License</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#installation">Installation</a> ·
  <a href="README.md">Español</a>
</p>

<p align="center">
  <img src="imagenes/principal.png" alt="Nexo main window with an SSH session open">
</p>

> The screenshots show the Spanish interface. Nexo is also available in English (Settings › General).

## What is Nexo

Nexo brings together the terminals, remote desktops and file transfers a system administrator uses every day. Sessions are organized in folders, open in tabs and can be shown side by side in split view.

It is built for real networks with equipment of every age: besides the current version of each protocol, it supports legacy versions for routers, switches, NAS devices and older servers, and always warns when a connection is not secure.

The application is native and lightweight (Rust core), with an English and Spanish interface and light or dark theme.

## Changelog

The highlights of each version. Only the current version is available for download, on [Releases](https://github.com/khainzero/nexo/releases).

### 1.0.0-beta.8.1 · December 30, 2026

Revision of beta 8, with one fix for FTP and SMB: closing a tab that is still connecting now always drops the connection at once.

### 1.0.0-beta.8 · December 30, 2026
- **Quick connection**: the lightning button connects without saving anything; the session can be saved later from its tab without dropping the connection.
- **New session list**: folders inside folders, which can be empty; sessions with an open connection are marked with their protocol color, and the list can be filtered by type, open or favorites.
- **Integrated title bar** on all three systems, with the ☰ menu and a "More" button in narrow windows. 23 more terminal themes.
- **More responsive remote desktop** when typing, scrolling and moving windows. Lower resource usage, close to none while the window is minimized.
- Remote Windows usage: works with more machines and gives the reason when it cannot be read.
- Linux: the packages also run on Ubuntu 22.04, Debian 12 and Linux Mint 21.
- Fixes: mouse button left pressed in the remote desktop, Caps Lock on Mac, connections left open after closing the tab, ports of slow devices in "Network devices", duplicate Dock icon after updating, and others.
- Known limitation: in RDP and VNC the clipboard is not yet shared with the remote computer. It is planned for the next version.

### 1.0.0-beta.7 · December 17, 2026
- **Notification bell** next to Settings: new versions, connections that drop or cannot be opened (with "Retry"), finished copies between servers, new devices on the network and nearly full server disks. Kept for 30 days on this computer.
- **New version notice when Nexo opens**, with its release notes; nothing is installed until you click "Update and restart". Nexo checks only at startup, and the setting lives only in Settings › Updates.
- When exporting the device list, the file name includes the network range.
- Fixes: the Windows portable stored in "Program Files" asks for permission to update instead of failing; remote Mac usage; long disk paths; license links in dark theme; the status bar adapts better to the window width.

### 1.0.0-beta.6 · December 15, 2026
- **Free software**: Nexo is now licensed under GPL-3.0-or-later. Every release includes its source code (`Nexo_<version>_source.zip`) and the app shows its license and those of third-party components.
- **Status bar** with the remote machine usage (CPU, memory, disk) and the connection quality (latency, frames per second, traffic) for every protocol; RDP to Windows shows usage via WinRM with the same credentials.
- **Full-screen RDP and VNC**: a button bar appears when the mouse reaches the top edge.
- Network devices: **MAC** shown and copyable, and **export** the list to JSON, CSV, TXT or PDF. Device ports now checks all ports by default.
- Folders get a right-click menu (rename, delete, new session inside); passwords easier to see while typing; Nexo icon on the `.dmg` volume.
- The Windows portable version is downloaded and updated as a `.zip`.

### 1.0.0-beta.5 · December 15, 2026
- **SSH offline mode**: if the connection drops, the tab stays open and Nexo reconnects by itself; with tmux or screen on the server, the same session is resumed. Anything typed while offline is discarded.
- **Direct copy between servers**: drag files from one panel to another, with any combination of SFTP, SCP, SMB, FTP and FTPS.
- **Encrypted clipboard history**, off by default. Anything that looks like a password is not stored.
- **Linux**: Arch package (`.pkg.tar.zst`); each format (deb, rpm, Arch, AppImage) updates in its own format.
- Fixes: FTPS with two servers on the same host, `exit` ends the session without reconnecting, dragging no longer selects text.
- First version delivered by automatic update from beta 4.

### 1.0.0-beta.4 · December 13, 2026
- **Automatic updates**: Nexo checks for new versions when it opens and lets you know from the bell; it never installs without asking; the Windows portable version updates in its own folder.
- Remote desktop and VNC reconnect by themselves when the connection is lost.
- Network devices: always finds every device and its ports (/24 in about 11 s); web pages of old routers and switches get their link.

### 1.0.0-beta.2 · December 11, 2026
- 10-step guided **tutorial**.
- Network devices: results appear as they are found, web pages with protocol and port, and services that open a pre-filled "New session".
- Faster device discovery; RDP stable when maximizing and restoring; password prompts always centered.

### 1.0.0-beta.1 · December 7, 2026
- First beta. Network devices also finds firewalled or sleeping devices, with their web page verified.
- Movable floating windows, disabled buttons that explain why, and sharp icons on Windows.

## Features

### Protocols

| Protocol | Use | Supported versions |
| --- | --- | --- |
| **SSH** | Remote shell | Current and legacy algorithms (SHA-1, CBC, 3DES, DSA and `ssh-rsa` keys) for older equipment. Password, key or keyboard-interactive. |
| **SFTP / SCP** | File transfer over SSH | Reuse the open SSH session. SCP for servers without SFTP. |
| **FTP / FTPS** | File transfer | Explicit and implicit FTPS, passive and active mode, TLS 1.0 to 1.3. |
| **RDP** | Windows remote desktop | NLA/TLS and classic RDP security. Local resources: audio, printers and a drive or folder. |
| **VNC** | macOS, Linux and Raspberry Pi remote desktop | RFB 3.3 to 3.8, VNC authentication, macOS Screen Sharing and VeNCrypt. |
| **SMB** | Windows, Samba and NAS shares | SMB 1, 2 and 3. |
| **Telnet** | Network gear and legacy systems | — |
| **Serial** | Serial console (USB-serial, RS-232) | Configurable speed, format and flow control. |

When a connection uses an insecure protocol version, the tab shows an open padlock and explains why.

### Sessions and organization

- Folders and subfolders, favorites, filters and search by name, host, user or folder.
- Quick connection, without saving the session.
- Availability indicator next to each session: green when the host responds, red when it does not.
- Import from MobaXterm, PuTTY, KiTTY, mRemoteNG, SecureCRT, Remmina, `.rdp` files, `~/.ssh/config` and CSV (Royal TS, Termius and others). Folders are kept and existing sessions are never overwritten.
- Session backup and export, without passwords.

### Terminal

- Tabs, duplicate tab and full screen.
- Split view with 2 (vertical or horizontal) or 4 panes.
- Broadcast input: keystrokes in one terminal are replicated to the selected sessions.
- Saved commands, per session or global, run with one click.
- Session recording to file, manual or automatic.
- On-connect actions: commands run when the session opens.
- Remote machine usage (CPU, memory and disk) and connection quality in the status bar, for every protocol.
- Offline mode: if the SSH connection drops, Nexo reconnects by itself and, with tmux or screen on the server, resumes the same session.
- Encrypted clipboard history (off by default) to paste into another session what was copied earlier.
- Connection diagnostics: checks name resolution, network path and port when something fails.

### Files

- Dual-pane file browser, local computer and server, with drag and drop.
- The file pane follows the terminal's working directory.
- Direct copy between two servers by dragging from one panel to the other (SFTP, SCP, SMB, FTP and FTPS, in any combination).
- Remote editing: double-click a file to open it in the local editor; on save, it is uploaded to the server.

### Advanced SSH

- Tunnels: local, remote and dynamic (SOCKS) port forwarding, with an active-tunnels indicator.
- Jump server to reach hosts only accessible from an internal network.
- SSH keys: generate (Ed25519, RSA 4096, ECDSA), import and install on the server from Settings.

### Network tools

- Devices on the network: discovery of live hosts and their services, with one-click session creation.
- Port scan, continuous ping with graph, traceroute, DNS lookups, TLS certificates, subnet calculator and MAC vendor lookup.
- Wake on LAN: power on devices on the local network, also from the session itself.

### Credentials and security

- Passwords are stored in the system keychain: macOS Keychain, Windows Credential Manager, GNOME Keyring or KWallet. Never in the sessions file.
- No password is stored unless explicitly requested.
- Keychain access is authorized once per Nexo launch.
- Settings › Passwords lists and deletes stored passwords.
- SSH host fingerprints are recorded, with a warning if they change.

## Screenshots

**Split view with broadcast input to four servers**

![Four SSH sessions in split view with broadcast input](imagenes/dividida.png)

**File transfer: local computer and server**

![File pane with the local computer on the left and the server on the right](imagenes/archivos.png)

**New session: every protocol in the same form**

![New session form](imagenes/nueva-sesion.png)

**Tunnels and jump server within the session**

![Tunnels and jump tab of an SSH session](imagenes/tuneles.png)

**Network tools**

![Network tools, subnet calculator](imagenes/red-subredes.png)

**Light theme and saved commands**

![Nexo in light theme](imagenes/claro.png)

## Downloads

Current version: **1.0.0-beta.8.1**. It is also on [Releases](https://github.com/khainzero/nexo/releases).

| System | File |
| --- | --- |
| **macOS** (Intel and Apple Silicon) | [Nexo_1.0.0-beta.8.1_universal.dmg](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.8.1/Nexo_1.0.0-beta.8.1_universal.dmg) |
| **Windows** (installer) | [Nexo_1.0.0-beta.8.1_x64-setup.exe](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.8.1/Nexo_1.0.0-beta.8.1_x64-setup.exe) |
| **Windows** (portable, no installation) | [Nexo_1.0.0-beta.8.1_x64-portable.zip](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.8.1/Nexo_1.0.0-beta.8.1_x64-portable.zip) |
| **Linux** Debian, Ubuntu and derivatives | [Nexo_1.0.0-beta.8.1_amd64.deb](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.8.1/Nexo_1.0.0-beta.8.1_amd64.deb) |
| **Linux** Fedora, RHEL, openSUSE | [Nexo-1.0.0-beta.8.1-1.x86_64.rpm](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.8.1/Nexo-1.0.0-beta.8.1-1.x86_64.rpm) |
| **Linux** Arch, Manjaro, EndeavourOS | [nexo-1.0.0beta.8.1-1-x86_64.pkg.tar.zst](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.8.1/nexo-1.0.0beta.8.1-1-x86_64.pkg.tar.zst) |
| **Linux** any distribution | [Nexo_1.0.0-beta.8.1_amd64.AppImage](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.8.1/Nexo_1.0.0-beta.8.1_amd64.AppImage) |
| **Source code** (GPL-3.0-or-later) | [Nexo_1.0.0-beta.8.1_source.zip](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.8.1/Nexo_1.0.0-beta.8.1_source.zip) |

## Requirements

- **macOS** 13 or later, Intel or Apple Silicon. It can be installed on macOS 11 and 12, but has not been tested there.
- **Windows** 10 or 11, 64-bit. The portable version requires WebView2, included in Windows 11 and up-to-date Windows 10; the installer adds it if missing.
- **Linux** 64-bit with WebKitGTK 4.1 (Ubuntu 22.04, Debian 12, Linux Mint 21, Fedora 43 or later, and Arch).

## Installation

**macOS.** Open the `.dmg` and drag Nexo to Applications. This version is not notarized by Apple, so macOS blocks it the first time. To allow it: System Settings › Privacy & Security › "Open Anyway". On macOS 15 or later, also accept local network access when prompted; without it, hosts on the network cannot be reached.

**Windows.** Run the installer, or unzip the portable `.zip` and open `Nexo-portable.exe` (it updates in its folder without changing its name). If SmartScreen shows a warning: "More info" › "Run anyway".

**Linux.** Install the package with the distribution's package manager (`sudo apt install ./Nexo_*.deb` or `sudo dnf install ./Nexo-*.rpm` or `sudo pacman -U nexo-*.pkg.tar.zst`). The AppImage needs no installation: make it executable (`chmod +x Nexo_*.AppImage`) and run it.

## Project status

Nexo is in **beta**. The features described are working and are tested on every release against real servers on macOS, Windows and Linux, but bugs are possible. Bug reports and suggestions are welcome in [Issues](https://github.com/khainzero/nexo/issues); Help › System information shows the exact version to include.

This repository publishes Nexo releases.

## License

Nexo is free software, released under the [GNU General Public License v3.0 or later](LICENSE) (`GPL-3.0-or-later`). Copyright © 2026 Khain Zero.

The source code of the published version is attached to its release as `Nexo_<version>_source.zip`. Third-party component licenses are included in the app (Help › System information) and in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
