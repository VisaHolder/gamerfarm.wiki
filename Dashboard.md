# The dashboard and the app window

*For: anyone who wants the details of the interface.*

## Dashboard tabs

The dashboard is at `http://127.0.0.1:7242/`. Its tabs, in order:

- **Overview** - tiles for cards left, games left, cards today and inventory value; an accounts table; **Today**
  (the last 24 hours per account, with a total for all of them); **History** charts; and recent activity. The
  **Show the walkthrough again** link is here.
- **Accounts** - search by name, login, notes or game; filter chips by state; drag cards to change the order (the
  app window and console use the same order). **Import from another idler** and **+ Add account** are here. Removing an
  account asks you to type its name first.
- **rep4rep** - only shown when rep4rep is switched on.
- **Authenticator** - see [the Authenticator page](Trades#the-authenticator-page).
- **Log** - live, with search, level chips (Debug is hidden by default), an account filter, Follow and Copy.
- **Console** - the same commands as the app window, with Tab completion (commands, then account names) and
  up/down history. A bare `help` opens a searchable command list.
- **Plugins** - always there; says "off" until plugins are turned on. See [Plugins](Plugins).
- **Settings** - search, **Show advanced**, **Only changed**, a "default" link to reset any changed field, and a
  **Save N changes** button. Settings marked ⟳ need a restart.

You can open a tab by address, like `http://127.0.0.1:7242/#settings` (also `#overview`, `#accounts`,
`#rep4rep`, `#auth`, `#log`, `#console`, `#plugins`).

**Keyboard shortcuts** (not while you're typing in a box):

| Key | Goes to |
|---|---|
| `1` | Overview |
| `2` | Accounts |
| `3` | rep4rep (Overview when rep4rep is off) |
| `4` | Log |
| `5` | Console |
| `6` | Settings |
| `` ` `` | Console |
| `Esc` | Closes a dialog |

Authenticator and Plugins have no number key.

## The app window (Windows)

- **Title bar:** *mini*, *hide*, *quit*.
- **Toolbar:** *start all*, *stop all*, *dashboard*, *accounts*, *commands*, and how many accounts are signed in.
- **Accounts panel:** each account with start/stop, pause/resume, cards and profile, plus *+ add account*.
- **Command line:** type a command and press Enter. `help` opens the command list.

Closing the window (or *hide*) sends it to the tray when there's a tray icon; without one, closing quits. The
window remembers its size and position.

## Mini mode

Click *mini* (or type `mini`, or use the tray menu). The window shrinks to a small panel: one line per account with
what it's doing and a start/stop button. A farming account also shows cards left, time left and a progress bar.

The title bar has a **pin** to keep it above other windows (the *Keep mini mode on top* setting, off by default),
a button for the dashboard, and one back to the full window. It remembers where you put it, and opens in mini mode
next time if you left it that way.

<p align="center">
  <img src="https://raw.githubusercontent.com/VisaHolder/nocatfarm/main/assets/mini-mode.png" alt="Mini mode" width="680">
</p>

## Tray

Left- or right-click the icon for the menu: **Open dashboard · Hide/Show the window · Mini mode/Full window ·
Start all accounts · Stop all accounts · Exit nocatFarm**. Double-click shows the window.

*Start hidden* (setting) or `--minimized` starts straight to the tray. *Start with Windows* adds a start-up entry
for your Windows user.

## Console mode

`--no-gui` (or `--console`) runs without the window: a live board with a row per account and the last log lines
under it. Up/down arrows go through your last commands, and Esc clears the line. On Linux this is what you get.

## Using the dashboard from another device

By default the dashboard only answers this PC. To use it from your phone or another PC:

```
set WebPassword something-long-and-your-own
set WebHost 0.0.0.0
```

Then restart. Without a password it still refuses everything that isn't this PC. Five wrong passwords lock an
address out for 60 minutes. A browser stays signed in for 7 days (*Stay signed in for*). A banner warns you if the
password is short enough to guess. The layout works on a phone.

**The easy way:** press **Open on your phone** on the Overview page. It shows a QR code to scan, or tells you which
of the two settings is still missing. `dashboard` (or `/dashboard` on Telegram and Discord) gives the same links.

**If your phone just keeps loading:** Windows Firewall is blocking it - many PCs are set not to ask. *Open on your
phone* says so, with an **Allow through Windows Firewall** button: Windows asks you to confirm, and it lets in only
the dashboard's port, only on home networks. The rule is called "nocat.farm dashboard" if you ever want to remove it
in Windows' firewall settings.

**From anywhere (away from home):** turn on *Open from anywhere* (Settings → Dashboard, Show advanced). Like Jellyfin,
it asks your router to forward the dashboard's port to this PC (UPnP), finds your internet address, and gives you a
link and a QR code that work from anywhere - in *Open on your phone*, and from `/dashboard` on Telegram and Discord.
It needs a dashboard password of at least 12 characters, because anyone on the internet can reach the sign-in page
(five wrong passwords lock them out for an hour). The forward is taken away when you turn it off or close nocat.farm,
and put back when it starts. If your router has UPnP switched off, it says so - forward the port by hand and put your
address in *Public address* instead.

To turn the dashboard off completely: `set WebEnabled false` and restart. Everything keeps working from the
console.

<p align="center">
  <img src="https://raw.githubusercontent.com/VisaHolder/nocatfarm/main/assets/overview.png" alt="The web dashboard" width="880">
</p>
