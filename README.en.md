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

- Folders, favorites and search by name, host, user or folder.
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
- Remote server usage (CPU, memory and disk) in a strip inside the terminal.
- Connection diagnostics: checks name resolution, network path and port when something fails.

### Files

- Dual-pane file browser, local computer and server, with drag and drop.
- The file pane follows the terminal's working directory.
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

Current version: **1.0.0-beta.1**. All versions are on [Releases](https://github.com/khainzero/nexo/releases).

| System | File |
| --- | --- |
| **macOS** (Intel and Apple Silicon) | [Nexo_1.0.0-beta.1_universal.dmg](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.1/Nexo_1.0.0-beta.1_universal.dmg) |
| **Windows** (installer) | [Nexo_1.0.0-beta.1_x64-setup.exe](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.1/Nexo_1.0.0-beta.1_x64-setup.exe) |
| **Windows** (portable, no installation) | [Nexo_1.0.0-beta.1_x64-portable.exe](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.1/Nexo_1.0.0-beta.1_x64-portable.exe) |
| **Linux** Debian, Ubuntu and derivatives | [Nexo_1.0.0-beta.1_amd64.deb](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.1/Nexo_1.0.0-beta.1_amd64.deb) |
| **Linux** Fedora, RHEL, openSUSE | [Nexo-1.0.0-beta.1-1.x86_64.rpm](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.1/Nexo-1.0.0-beta.1-1.x86_64.rpm) |
| **Linux** any distribution | [Nexo_1.0.0-beta.1_amd64.AppImage](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.1/Nexo_1.0.0-beta.1_amd64.AppImage) |

## Requirements

- **macOS** 10.15 or later, Intel or Apple Silicon.
- **Windows** 10 or 11, 64-bit. The portable version requires WebView2, included in Windows 11 and up-to-date Windows 10; the installer adds it if missing.
- **Linux** 64-bit with WebKitGTK 4.1 (Ubuntu 22.04, Debian 12, Fedora 38 or later).

## Installation

**macOS.** Open the `.dmg` and drag Nexo to Applications. This version is not notarized by Apple, so macOS blocks it the first time. To allow it: System Settings › Privacy & Security › "Open Anyway". On macOS 15 or later, also accept local network access when prompted; without it, hosts on the network cannot be reached.

**Windows.** Run the installer, or the portable `.exe` directly. If SmartScreen shows a warning: "More info" › "Run anyway".

**Linux.** Install the package with the distribution's package manager (`sudo apt install ./Nexo_*.deb` or `sudo dnf install ./Nexo-*.rpm`). The AppImage needs no installation: make it executable (`chmod +x Nexo_*.AppImage`) and run it.

## Project status

Nexo is in **beta**. The features described are working and are tested on every release against real servers on macOS, Windows and Linux, but bugs are possible. Bug reports and suggestions are welcome in [Issues](https://github.com/khainzero/nexo/issues); Help › System information shows the exact version to include.

This repository publishes Nexo releases.
