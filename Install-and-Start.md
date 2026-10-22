# Install and Start

You need one computer to host the game (usually the DM's laptop). Players only need a web browser.

## 1. Download

Get the installer for your system from the
[latest release](https://github.com/myarichuk/TTRPG.Codex/releases):

| System | Download | Notes |
|---|---|---|
| Windows (64-bit) | `TTRPG.Codex-<version>-win-x64-setup.exe` | Installs for your own account; no administrator password needed. |
| macOS (Apple silicon) | `TTRPG.Codex-<version>-osx-arm64.pkg` | Installs into **Applications**. |
| Linux (64-bit) | `ttrpg-codex_<version>_amd64.deb` | Then start **TTRPG.Codex** from your applications menu. |

Each download includes everything it needs, including its own copy of .NET. Nothing else to install.

Every release also has a `.zip` (Windows) or `.tar.gz` (macOS, Linux) if you prefer a portable copy:
unpack it anywhere and run `launcher/ttrpg-codex-tray`.

## 2. The "unknown publisher" warning

The installers are **not code-signed yet**, so your computer will warn you the first time:

- **Windows:** SmartScreen says "Windows protected your PC". Click **More info**, then **Run anyway**.
- **macOS:** Gatekeeper says it cannot verify the app. Right-click (or Control-click) the `.pkg`, choose
  **Open**, then **Open** again. After installing, if the app is blocked, open **System Settings →
  Privacy & Security** and choose **Open Anyway**.
- **Linux:** no warning.

The source code is public in the repository if you want to check what you are running.

## 3. Start it

Open **TTRPG.Codex** (Start menu on Windows, `Applications/TTRPG.Codex/TTRPG.Codex.app` on macOS, your
applications menu on Linux). It starts the server and opens your browser. A small icon appears in your
system tray (menu bar on a Mac): that is [[The Launcher]].

### The first time only

The launcher asks who will be playing:

![The welcome window](images/launcher-welcome.png)

- **Host a game for friends** opens the table to your Wi-Fi, starts the server and shows a **QR code**
  your players can scan with their phone cameras. See [[Hosting for Players]].
- **Just me for now** keeps it on this computer only. You can open it to players later with one click.

## 4. Make your account

Your browser opens at `http://localhost:5080`. Choose **Create an account**.

![The sign-in page](images/app-sign-in.png)

**The first account created on a fresh install becomes the server administrator**, so make yours before
anyone else can reach the page. Then follow [[Your First Campaign]].

## Updating

Install the new version over the old one. Your campaigns and your own content are kept in your user
folder (see [[Backups and Your Data]]), so an update never touches them.

## Uninstalling

Use your system's normal uninstaller. Your campaigns stay in your user folder until you delete them
yourself.
