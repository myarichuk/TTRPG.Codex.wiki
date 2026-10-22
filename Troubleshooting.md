# Troubleshooting

## Players cannot join

Press **Can't join?** in the [launcher](The-Launcher). It checks what it can and says what to fix. Then:

- **"Network access is off."** Tick **Let players on my network join**.
- **The phone says it cannot connect.** Is the phone on the **same Wi-Fi** (not mobile data, not a guest
  network)? Guest and café Wi-Fi often stop devices from seeing each other.
- **Your computer asked about the network and you said no.** Open your firewall settings and allow
  TTRPG.Codex on **private** networks.
- **It worked yesterday.** Your computer's address may have changed. Copy the link from the launcher again
  (the **QR code** always shows the current one).
- **Your computer went to sleep.** Keep it awake and plugged in while you play.
- **Players are far away.** Use [Tailscale](Hosting-for-Players); the address on your home Wi-Fi only works
  at home.

## The server will not start

The launcher says **The server would not start**. Press **Log** and look at the end.

- **"Another program is using port 5080."** Another copy of TTRPG.Codex is already running (maybe from a
  terminal), or another program uses the port. Close it and press **Start server**. **Can't join?** names
  the port.
- **Something about a database or a lock.** Only one TTRPG.Codex can use a data folder at a time. Make
  sure no other copy is running, then start again.
- **Nothing in the log.** Send the log (and what you did) as an issue, see below.

## The browser says it cannot connect, on my own computer

Check the launcher status: it should say **The table is ready**. The first start can take a minute while the
database prepares itself. If it says stopped, press **Start server**.

## "Windows protected your PC" / "cannot be opened because the developer cannot be verified"

The installers are not signed yet. See [[Install and Start]] for the two clicks that get past it.

## The launcher has no tray icon

- **GNOME** (the default Ubuntu desktop) has no tray unless you install the *AppIndicator* extension. The
  launcher shows a normal window instead; closing the window minimises it.
- Other Linux desktops (KDE, XFCE, Cinnamon) show the icon. If yours does not, look for a "system tray"
  or "status notifier" panel item.

## My homebrew does not show up

- Did you **restart the server** (Stop, then Start)? Packs are read at start.
- Is the folder in **My content**, with a `manifest.yaml` whose `systemId` matches a loaded system?
- Check **About & licences → Content warnings** and the launcher's **Log** (search for "skipped"). See
  the [[Homebrew Guide]]'s common mistakes.

## The AI button says no provider is set up

Add one under **AI settings** (click your name in the header). See [[AI Helpers]].

## I changed something and nothing seems to happen

After **Save changes** on a character sheet, a message appears right under the top plate: "Saved." or what
is wrong. If you see nothing at all, reload the page and try again; if it keeps happening, report it.

## Reporting a problem

Open an issue at <https://github.com/myarichuk/TTRPG.Codex/issues> with:

1. What you did and what you expected.
2. What happened instead (a screenshot helps).
3. The launcher's **Log** (press **Log**, copy the end of it). Remove anything private first.
4. Your system (Windows, macOS or Linux) and the version you installed (it is in the installer's file name).
