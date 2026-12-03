<p align="center">
  <img src="branding/full-logo.png" alt="Script Deck" width="440">
</p>

<p align="center">
  <b>A visual, tile-based front end for the Unraid User Scripts plugin.</b><br>
  Every script becomes a tile with its own icon, title and live status. One click runs it with live output, and everything about it can be edited&nbsp;in&nbsp;place.
</p>

<p align="center">
  <img alt="Works with User Scripts" src="https://img.shields.io/badge/works%20with-User%20Scripts-d45e0b">
  <img alt="Unraid 6.12+" src="https://img.shields.io/badge/Unraid-6.12%2B-f15a2c">
  <img alt="User Scripts plugin changed" src="https://img.shields.io/badge/User%20Scripts%20plugin%20changed-no-2ea043">
  <img alt="Installs offline" src="https://img.shields.io/badge/boot-no%20internet%20needed-555">
  <img alt="License MIT" src="https://img.shields.io/badge/license-MIT-blue">
</p>

<p align="center">
  <a href="https://www.buymeacoffee.com/hernandito" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="122" height="34"></a>
</p>

---

<p align="center">
  <img src="screenshots/script-deck.png" alt="Script Deck: scripts as tiles, grouped by category, each with its last run and schedule" width="900">
</p>

## What it is

Script Deck is a new page for the **User Scripts** plugin. User Scripts shows your scripts as a long table of names and buttons; Script Deck shows them as a deck of tiles you can actually tell apart:

- **Visual.** Each script gets an icon (an emoji, a Docker container's or plugin's icon, a built-in icon, or your own image), a formatted title with colours and line breaks, and a tile colour.
- **Informative.** Every tile shows at a glance how its last run went (✓ ok, ⚠ warnings, ✗ failed, ■ stopped), how long it took, and when it runs next.
- **Hands-on.** Run, watch, edit, schedule, add and delete scripts without leaving the page.

It works **on top of** User Scripts: your scripts, their schedules and their logs stay where User Scripts keeps them, and its own page keeps working, one click away under **Classic page**.

**Support:** [GitHub issues](https://github.com/hernandito/script.deck/issues)

## Features

- **Tiles grouped by category.** Categories are shared with *User Scripts Enhanced* when it is installed. Name them like `Backups - Daily - Appdata` and they nest into an outline up to three levels deep. Pin favourites to the top, collapse any section, drag tiles into the order you like, and find any script with the search box (press **/**).
- **Run with live output.** **▶** opens a run window that streams the script's output as it runs, formatted (colours, bold, emoji) or plain. Closing the window stops the script, like Unraid's own window; **Run in background** doesn't. Scripts that ask a question first (User Scripts' `#argumentDescription`) get it as buttons or a text box before they start.
- **Knows how a run ended.** User Scripts only records that a script *finished*. Script Deck reads the script's last words, so a backup that printed `RESULT: FAILED` or *finished with errors* shows a red **✗**, not a green tick. See [Show success or failure](#show-success-or-failure).
- **Run history that survives reboots.** The last 60 runs of every script are kept in appdata, each with its full output, searchable and downloadable. Scripts that print hundreds of thousands of lines (big rsync jobs) are handled without slowing the page.
- **Edit everything in place:**
  - **Card:** title (bold, italic, colours, line breaks, emoji), description, icon, icon and tile colours, category, pin, *ask before running*.
  - **Schedule:** User Scripts' presets, or a friendly builder (every few minutes or hours, daily, chosen weekdays, monthly) that writes the cron line for you and previews the next runs.
  - **Script:** edit the script itself; the previous version is kept as a one-step backup.
- **Add and delete scripts.** **+ New** creates a script and opens it ready to write. Deleting removes it from User Scripts, its schedule and its category, but keeps it: **⚙ › Deleted scripts** restores any of the last 30, schedule and all.
- **Manage categories** from **⚙**: add, rename, reorder, delete. Deleting a category keeps its scripts.
- **Plugin tiles.** If the *Appdata Backup* plugin is installed, a tile shows its last good backup and how long it took, and opens the plugin's page.

<p align="left">
  <img src="screenshots/run-window.png" alt="The run window streaming a script's output live" width="900"><br>
  <sub><b>Live script output</b></sub><br>
</p>
<p>&nbsp;</p>

<p align="left">
  <img src="screenshots/details.png" alt="A script's details: last and next run, recent runs and the latest output" width="792"><br>
  <sub><b>View script's status</b></sub><br>
</p>
<p>&nbsp;</p>

<table>
  <tr>
    <td align="left" valign="top" width="50%">
      <img src="screenshots/edit-card.png" alt="Editing a tile: formatted title, icon picker, colours and category"><br>
      <sub><b>Edit Script Card</b></sub>
    </td>
    <td align="left" valign="top" width="50%">
      <img src="screenshots/schedule.png" alt="The schedule builder with a preview of the next runs"><br>
      <sub><b>Adjust script schedule</b></sub>
    </td>
  </tr>
</table>

## Show success or failure

Any script can tell Script Deck how it went. End its output with one line:

```bash
echo "RESULT: OK"        # green ✓
echo "RESULT: WARNING"   # orange ⚠
echo "RESULT: FAILED"    # red ✗
```

Without such a line, Script Deck looks for plain failure messages near the end of the output (*finished with errors*, `rsync error:`, a line starting with *failed*). If it finds none, the run is shown as finished (✓).

## How it works

```
Settings › Utilities › Script Deck
  ├─ tiles, categories, status   read from User Scripts' own files and run logs
  ├─ Run / Stop                  ──▶ the same launcher and stop as User Scripts' own buttons
  ├─ Edit / Schedule / New       ──▶ written to User Scripts' files, so its page shows the same
  ├─ Categories                  ──▶ User Scripts Enhanced's file (when installed)
  └─ Classic page                ──▶ User Scripts' original page, untouched
```

- **User Scripts does the running.** Scripts start and stop through the same mechanism as User Scripts' own **Run** buttons, so its page, its logs and its schedule stay in sync.
- **The User Scripts plugin itself is never modified.** Script Deck only adds its own page. Remove Script Deck and User Scripts is exactly as before, with your scripts, schedules and categories intact.
- **Light on the server.** Each script's log is indexed once and then only read as it grows; the page never wakes a sleeping disk.

## Install

Script Deck is a standard Unraid plugin. It needs the **User Scripts** plugin (from Community Applications).

**Plugins → Install Plugin**, paste:

```
https://raw.githubusercontent.com/hernandito/script.deck/main/script.deck.plg
```

Then open **Settings → Utilities → Script Deck**. There is nothing to configure. The plugin is a single self-contained file, so the server needs no internet at boot. Requires Unraid **6.12+**.

**Where things are kept** (all survive reboots and upgrades):

| What | Where |
|------|-------|
| Tile looks, pins, layout, uploaded icons | `/boot/config/plugins/script.deck/` |
| Deleted scripts (restorable) | `/boot/config/plugins/script.deck/deleted/` |
| Run history (last 60 runs per script) | `/mnt/user/appdata/script.deck/history/` |
| Scripts, names, schedules | User Scripts' own files, as always |
| Categories | User Scripts Enhanced's file, when it is installed |

## Files

| File | Role |
|------|------|
| `src/…/script.deck/ScriptDeck.page` | the page under Settings › Utilities |
| `src/…/script.deck/assets/deck.js` | the tiles, run window, details and editors |
| `src/…/script.deck/assets/deck.css` | all styles |
| `src/…/script.deck/include/api.php` | run, stop, save, schedule, categories, add/delete |
| `src/…/script.deck/include/lib.php` | reads User Scripts' files, logs, schedules and history |
| `src/…/script.deck/include/archive.php` | saves finished runs to history (every 10 minutes and at shutdown) |
| `script.deck.plg` | the plugin manifest, built by `build.sh` |
| `build.sh` | packs `src/` into the single self-contained `.plg` |
| `branding/` | logo and icon masters |
| `screenshots/` | the images in this README |
| `LICENSE` | MIT license |

## Maintainers

Edit files under `src/`, add release notes to `CHANGES.md`, then build: `bash build.sh 2026.12.03` (any new version string). Push, and **Plugins › Check for updates** offers the new version.

## Also by hernandito

[Plugin Deck](https://github.com/hernandito/plugin.deck) · [Black Box](https://github.com/hernandito/Black.Box) · [unCommander](https://github.com/hernandito/unCommander) · [Drive Placement](https://github.com/hernandito/Drive.Placement) · [Quick Favorites](https://github.com/hernandito/quick.favorites)

## License

[MIT](LICENSE) © 2026 hernandito
