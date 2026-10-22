# Hosting for Players

TTRPG.Codex runs **on your computer**. Your players open it in their web browser, so they install
nothing. This page explains the three ways to get them connected.

| Where are your players? | Use | Effort |
|---|---|---|
| In the same room, on your Wi-Fi | **Network access + QR code** | One click |
| At home, on their own Wi-Fi | **Tailscale** | Everyone installs a free app once |
| Anywhere | Same as above (Tailscale) | |

## Same room, same Wi-Fi

1. In the [launcher](The-Launcher), tick **Let players on my network join**. (If you chose *Host a game
   for friends* on the first run, it is already on.)
2. Next to **Players on your network**, click **QR code**. Players point their phone camera at it. Or
   click **Copy link** and send them the address.
3. In your campaign, copy the **invite link** from the Overview page and send it too. They sign in or
   create an account, and they are in.

![The launcher with network access on](images/launcher-window.png)

Your players' phones, tablets or laptops must be on the **same Wi-Fi** as your computer (not mobile data,
and not a separate "guest" network).

The first time you do this, your computer may ask whether to allow TTRPG.Codex on the network. Choose
**private** or **home** networks.

### Why the invite link matters

The invite link on the campaign Overview page uses the address players can reach, not "localhost". The
launcher passes that address to the server for you, so you can copy it straight from the page.

## Players somewhere else: Tailscale

Your computer is not on the open internet, so players elsewhere need a private route to it. The easiest
free one is **[Tailscale](https://tailscale.com)**:

1. You and each player install Tailscale and sign in (a few minutes; free for small groups).
2. In Tailscale, **share your computer** with each player.
3. Turn on **Let players on my network join**. A **Players on Tailscale** link appears in the launcher:
   copy it and send it to them. They open it in their browser while Tailscale is running.

Nothing is public: only people you shared the computer with can reach it.

## Things that make it go wrong

- **Your computer goes to sleep.** Players are disconnected. Keep it awake and plugged in while you play.
- **Guest or café Wi-Fi.** These often stop devices from seeing each other. Use your normal Wi-Fi.
- **The address changes.** Restarting your computer or joining another network can change it. Copy the new
  link from the launcher and send it again.
- **Firewall.** If your computer asked about network access and you said no, change it in your firewall
  settings.

Press **Can't join?** in the launcher: it checks what it can and tells you what to fix. More in
[[Troubleshooting]].

## Is it safe?

- Only people who have your link can reach the table, and only while the launcher is running.
- Players create accounts that exist only on your computer.
- Turn **Let players on my network join** off when you are not playing and the table is closed to
  everyone but you.
- Do not put the table on the open internet without thinking it through. Anyone who can reach it could try
  to sign in. Tailscale keeps it private.

## Alternatives, for the adventurous

- **A tunnel service** (Cloudflare Tunnel, ngrok, and similar) can give the table a public web address.
  That puts your computer on the internet, so use a strong password and read the service's terms. These
  are not built in.
- **A server you rent.** TTRPG.Codex is a normal web application and can run on a small cloud machine, but
  that is outside this guide.
