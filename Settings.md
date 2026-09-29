# Settings and commands

## Settings

*For: fine-tuning.*

**The Settings page.** Pick **Global settings** (things for the whole app) or an account (things for that account)
on the left. Everyday switches show first; tick **Show advanced** for the rest. Search finds settings by name or
explanation, **Only changed** shows what you've changed, and each changed field has a link back to its default.
Hover over a setting for a plain explanation. Settings marked ⟳ need a restart.

**From the console.**

```
config myaccount            # its everyday settings and their values
config myaccount all        # every setting
set myaccount FarmCards false
set WebPort 8080            # no account = a global setting
help FarmCardsWhen          # what a setting does, its default and range
```

On/off settings take `true`/`false` (or `on`/`off`). Game lists take appIDs or store links separated by commas, or
`none`.

**The files.** Settings live in `config/nocatFarm.json` (global) and `config/<account>.json`, as plain JSON with the
same names. Edit them by hand and type `reload` if you like. Back up the `config` folder and you've backed up
everything.

### Global settings

- **Dashboard** - *Web dashboard*, *Language*; advanced: *Listen on*, *Port*, *Dashboard password*, *Stay signed in
  for*, opening the browser, refresh speed.
- **Running in the background** (Windows) - *Tray icon*, *Start with Windows*; advanced: *Start hidden*, *Minimise
  to the tray*, *Keep mini mode on top*, *Keep this PC awake*, *Close when everything's done*.
- **All accounts** - *Groups every account joins*; advanced: *Never touch these (all accounts)*.
- **Notifications** - Discord webhook, Telegram bot and Discord bot, with chips for what gets sent and a test button. See
  [Discord and Telegram](Phone-and-Notifications#discord-and-telegram).
- **Discord profile** - the *Playing nocat.farm* card on your Discord profile: its switch, what it shows and a
  preview; advanced: which accounts, the featured account, the two buttons.
- **Pop-ups** (Windows) - *Show pop-ups*; advanced: which kinds (earnings, comments, problems, trade offers).
- **Inventory prices** - *Inventory prices in* (the currency); advanced: price lookup speed and how long a price is
  trusted.
- **rep4rep account** - *Use rep4rep at all*, *API token*; advanced: *Hold commenting for (hours)*, *Register
  accounts automatically*.
- **Updates & plugins** - *Update by itself* (tell me, or install at night), and under advanced: the hours it may
  install in, *Wait after a release for*, *Notify if an update is available*, *Look for updates every*, *Remind me
  every hour*, *Load plugins*.
- **Steam connection** (all advanced) - gap between logins, reconnect, timeout, *Farm at most* (accounts farming at
  once), rate-limit cooldown, web request gap, *Connect using*, proxy.
- **Logging** (all advanced) - *Say what it's doing every* (5 minutes while playing) / *And while it's resting,
  every* (30 minutes) - 0 turns them off - *Write a log file*, *Show debug detail on screen* (the log file always
  has it), *Keep logs for* (14 days), the daily summary and its time, and the colours of `telegram` and `discord` in
  the log.

### Account settings

- **Account** - *Enabled*, *Steam account name*, *Password*, *Appear as*, *I sign into this one myself*; advanced:
  QR sign-in, *Sign in as*, *Start paused*, notes, Family View PIN, device name, authenticator secrets, its own
  proxy, clearing Steam's notifications.
- **Human mode** - *Human mode*, *Games and how often*, hours on weekdays and weekends, when it gets on and goes to
  bed, *Bank hours overnight*; advanced: hour targets, day-off chance, sittings, breaks, meals, going Away or offline
  on breaks, overnight games, how long it waits after waking or signing in before it reacts, finishing up when
  stopped.
- **What it plays** (not on human-mode accounts) - *Games to idle*, *Show a custom game name*, *Show as*; advanced:
  *Keep the name while farming*, *Play as if on*.
- **Trading cards** - *Farm trading cards*, *When to farm cards* (human mode); advanced: order, priority list,
  blacklist, refund protection, sittings, clock window, give-up time, and more.
- **Badges, boosters & selling** - *Craft badges from card sets*, *Sell duplicate cards*; advanced: booster packs,
  opening packs, how many cards to list at a time.
- **Achievements** - *Earn achievements over time*; advanced: pace, completion limit, only/never lists, grind
  spacing, the hunter, family-shared games.
- **Free stuff** - free games, free DLC, event items, the discovery queue.
- **Inventory & bans** - *Watch for bans*; advanced: *Work out what its inventory is worth* and games to leave out.
- **Trades** - donations, gifts, fair card swaps, your own accounts, *Trade by itself with*; advanced: *Decline
  everything else*, waits, sending items, *What to send*, trade link token.
- **rep4rep commenting** (only when rep4rep is on) - *Post rep4rep comments*; advanced: cap, gaps, hours.
- **Friends & messages** - *Accept friend requests*, *Reply to messages* and its text; advanced: delays, spam
  filter, group invites and joining, *Accept commands from*.
- **Staying out of the way** (advanced) - *Stand down when you play*, *Wait before resuming*.
- **Logging** (advanced) - *Report in every* / *And while resting, every* (0 = follow the global setting, -1 = keep
  this account quiet), and its colour in the log.

Human mode hides *Games to idle*, the custom game name, *Keep the name while farming*, *Farm in sittings*, *Hours a
day to farm*, *Log out when finished* and *Farm while appearing offline* on that account, and shows human-only
settings instead. rep4rep settings only show when rep4rep is on.

## Command line options

*For: shortcuts, scripts and running several copies.*

```
--path <dir>    where config/ and logs/ live (default: next to the exe)
--no-web        don't start the dashboard
--no-tray       no notification-area icon
--no-gui        no window - the console board instead (also --console)
--minimized     start hidden, straight to the tray (also --background)
--help          list these (also -h)
```

One copy runs per config folder - a second one says so and exits. To run separate sets of accounts, use separate
`--path` folders.

Environment variables (any install, not just Docker) - when set, they win at every start and are written into
`config/nocatFarm.json`:

| Variable | What it sets |
|---|---|
| `NOCATFARM_WEB_HOST` | *Listen on* (`WebHost`). |
| `NOCATFARM_WEB_PORT` | *Port* (`WebPort`, 7242 by default). |
| `NOCATFARM_WEB_PASSWORD` | *Dashboard password*. |
| `NOCATFARM_WEB_PASSWORD_FILE` | A file to read the password from (how Docker secrets arrive). Wins over the one above. |
| `NOCATFARM_HOME_ADDRESS` | Your computer's address on your wifi, like `192.168.1.20` (add `:port` if Docker publishes a different one). In Docker nocat.farm can't see it, so without this *Open on your phone* can't show the link or a QR code - it tells you what to open instead. |
| `NOCATFARM_NETLOG=1` | For troubleshooting: writes every Steam message to `netlog-<account>.txt`. |

## Commands

*For: doing anything by typing.*

`help` lists every built-in command, and `help <command>` or `help <setting>` explains one. Plugin commands are
listed by `plugins`. The dashboard's Console tab runs the same commands with the same output. Commands that show
`<account|all>` also take `all`. Aliases are shown after the name.

**[Every command, with what it does - one list](Commands).** It's made from the app's own command list, so it
always matches the version you have. It starts with every command at a glance, grouped: accounts, playing,
trading cards, trades, Steam Guard, achievements, free stuff and keys, profile and info, rep4rep, settings and
the app itself.

### Commands by Steam chat

You can message an account from Steam with commands. Put your SteamID64 in that account's *Accept commands from*
(`CommandMasters`), then send a message starting with `/` or `!` - like `/help` or `!status`. A bare command such as
`/pause` or `/status` acts on the account you messaged. Messages without `/` or `!` get the normal auto-reply.
Commands from anyone not on the list are ignored. Replies are cut at 1,900 characters. `exit` and `remove` can't be
run this way - they have to be done at the PC (or from Telegram, with `confirm`).
