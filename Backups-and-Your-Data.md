# Backups and Your Data

Everything is stored **on the computer that runs TTRPG.Codex**. There is no cloud copy, which is good for
privacy and means **you** are responsible for backups. They take a minute.

## Where things are

The launcher's buttons (**Campaign data**, **Backups**, **My content**) open these folders for you:

| What | Windows | macOS | Linux |
|---|---|---|---|
| Everything (the data folder) | `%LOCALAPPDATA%\TTRPG.Codex` | `~/Library/Application Support/TTRPG.Codex` | `~/.local/share/ttrpg-codex` |
| Campaigns, characters, accounts | `RavenData` inside it | same | same |
| Launcher settings | `launcher.json` inside it | same | same |
| Server logs | `logs` inside it | same | same |
| Your own packs and systems | `content` inside it | same | same |

Updating or reinstalling TTRPG.Codex never touches this folder.

## Back up a campaign (the easy way)

Open the campaign, then **Settings → Backup → Export campaign**. You get one file with the whole
campaign: characters, sessions, lore, notes and homebrew. Keep it somewhere safe.

![Backup and delete in the campaign settings](images/app-campaign-settings.png)

**Import campaign** restores such a file, including after the campaign was deleted. If the file is a
backup of a *different* campaign (say, one you deleted), tick the box under it to restore that one instead
of overwriting this one.

Export before you:

- delete a campaign,
- try something risky (a big rules change), or
- move to a new computer.

## Back up everything

Quit the launcher (so nothing is writing), then copy the whole **data folder** above somewhere safe. To
restore on the same or a new computer: install TTRPG.Codex, quit it, copy the folder back, and start it
again. Your accounts, campaigns and your own content come with it.

## The "Backups" folder

The server tries to make a **daily backup** into `RavenData/Backups`. That feature depends on the
database's licence: with the free licence that ships with TTRPG.Codex it is **not available**, so this
folder may stay empty. Do not rely on it. Use **Export campaign** or copy the data folder.

## Moving to a new computer

1. On the old computer, quit the launcher and copy the **data folder**.
2. On the new one, install TTRPG.Codex and quit the launcher.
3. Copy the folder to the same place (see the table), start it, and check your campaigns are there.
4. Players use your new address, so send them a fresh link ([[Hosting for Players]]).

## Deleting your data

Delete the data folder. That removes every campaign and every account on this computer. There is nothing
stored anywhere else.
