# The Launcher

The launcher is the small app you open instead of typing commands. It starts and stops the server, opens
your browser, shows the links to give your players, and sits in your **system tray** (the menu bar on a
Mac) while you play.

![The launcher window](images/launcher-window.png)

## The window

| Control | What it does |
|---|---|
| **Start server / Stop server** | Starts or stops the table. The status line shows what it is doing. |
| **Open the table** | Opens TTRPG.Codex in your browser (available once the server is running). |
| **Quit** | Stops the server and closes the launcher for good. |
| **◇ Let players on my network join** | Turns network access on or off (see [[Hosting for Players]]). The server restarts by itself when you change it. |
| **This computer** | The address for your own browser. **Copy link** copies it. |
| **Players on your network** | The address for players on your Wi-Fi. **Copy link** copies it, **QR code** shows a code to scan. Only appears while network access is on. |
| **Players on Tailscale** | Appears when [Tailscale](https://tailscale.com) is running on your computer and network access is on. |
| **Log** | Opens the server's log file. Send it to whoever is helping you if something breaks. |
| **Campaign data** | Opens the folder where your campaigns are stored. |
| **Backups** | Opens the backups folder (see [[Backups and Your Data]]). |
| **My content** | Opens the folder for your own monsters, items and game systems (see [[Homebrew Guide]]). |
| **Can't join?** | Runs a check and tells you what to fix (see below). |
| **?** (top right) | Explains in plain words how players join. |

**Closing the window does not stop the game.** It keeps running from the tray icon. Click the tray icon to
bring the window back, and use **Quit** to stop everything.

On GNOME (Ubuntu's default desktop) there is no tray unless you install the AppIndicator extension. The
launcher notices and minimises its window instead of hiding it, so you can always find it.

## The tray menu

Right-click (Windows, Linux) or click (macOS) the tray icon:

- **Open TTRPG.Codex**: opens the table in your browser
- **Show window**
- **Stop server / Start server**
- **Copy link for players** and **Copy link for this computer**
- **How do players join?** and **Players can't join?**
- **Open log**, **Open data folder**, **Open backups folder**, **Open my content folder**
- **Quit**

## The QR code

Click **QR code** next to the players' address. A phone camera (no app needed) opens the table in the
phone's browser.

![The QR code window](images/launcher-qr.png)

## "Can't join?"

Press **Can't join?** and the launcher checks the things it can see: whether the server is running,
whether network access is on, which address players should use, and whether the server answers on it. It
tells you in plain words what to fix.

![A check with problems](images/launcher-check-problems.png)

Green means fine, yellow means look, red means fix. When everything is green it also lists the other
addresses your computer has, and any Tailscale address.

![A healthy check](images/launcher-check.png)

It cannot see your **firewall** or your **Wi-Fi router**, and it says so. See [[Troubleshooting]].

## The help window

The **?** button opens a short guide that stays in the launcher, for the moment a player is waiting.

![The help window](images/launcher-help.png)

## Settings you can change

Most things are buttons. Two extras live in a small settings file, `launcher.json`, in your data folder
(**Campaign data** opens it). Close the launcher before editing it.

```json
{
  "AllowLan": false,
  "Port": 5080,
  "OpenBrowserOnStart": true,
  "WelcomeShown": true
}
```

- `Port`: the port the table listens on (default 5080). Players' links include it.
- `OpenBrowserOnStart`: set to `false` if you do not want the browser to open every time.
- `WelcomeShown`: set to `false` to see the first-run welcome again.

## Advanced

- **Run without the launcher.** Each download also has a plain server script: `ttrpg-codex` (macOS,
  Linux) or `TTRPG.Codex.cmd` (Windows). It runs in a terminal window and prints its log there. Set
  `CODEX_URL=http://0.0.0.0:5080` first to let players on your network join.
- **Unattended first run.** Setting `CODEX_WELCOME_ANSWER=host` or `solo` answers the welcome for you.
- **Changing folders.** `CODEX_DATA_HOME` moves the launcher's data folder (campaigns, settings, logs).

## How it works (for the curious)

The launcher starts the same server you would run by hand, in the background, using the .NET runtime that
came with your download. It keeps a connection to the server open; closing that connection is how it asks
the server to stop. If the launcher is ever killed, the server notices and stops by itself too, so nothing
is left running by accident.
