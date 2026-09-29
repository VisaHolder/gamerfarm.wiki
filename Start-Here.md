# Start here

*For: everyone. Install it, add an account, and learn the few things most people change. No experience needed.*

The app works the same way as this wiki: the first-run walkthrough offers **Easy** or **Advanced**, and the Settings
page shows the everyday switches first, with a **Show advanced** box for the rest.

## Words to know

| Word | What it means |
|---|---|
| **Trading cards** | Many Steam games drop a few collectible cards while you play them - usually about half the full set. You can sell them, trade them, or turn a full set into a badge. |
| **Farming cards** | Letting a game "play" until all its free cards have dropped. |
| **Idling** | Telling Steam you're playing a game when nobody is. The game doesn't really run, but the playtime counts. |
| **appID** | A game's number. It's in the game's Steam store link: `store.steampowered.com/app/`**`730`**`/...` is Counter-Strike 2. You can paste the whole link wherever an appID is asked for. |
| **Human mode** | Makes an account play like a person - one game at a time, breaks, bedtime - instead of running around the clock. |
| **Badge** | What a full set of cards turns into. Badges raise your Steam level. |
| **Steam Guard** | The extra code Steam asks for when you sign in, from your email or the Steam app on your phone. |
| **Authenticator / maFile** | The Steam app's Steam Guard, stored as a file. A `.maFile` comes from tools like Steam Desktop Authenticator or ArchiSteamFarm. With it, nocat.farm can type Steam Guard codes and confirm trades by itself. You don't need one. |
| **SteamID64** | A long number that identifies a Steam account, like `76561198000000000`. Some trade settings ask for it. |
| **Dashboard** | nocat.farm's web page. It runs on your own PC and opens in your browser. |
| **Console** | Where you type commands. It's in the app window and on the dashboard's Console tab. |
| **ArchiSteamFarm (ASF)** | Another card farming program. nocat.farm can bring your accounts across from it. |

## 1. Install and run

**On Windows** there are two downloads on the [latest release](https://github.com/VisaHolder/nocatfarm/releases/latest).
They are the same app - pick how you want it:

- **The setup, `nocat.farm-v…-setup.exe` (recommended).** One screen: it installs to
  `%LOCALAPPDATA%\Programs\nocat.farm` (no admin needed, so it can keep updating itself), adds a Start menu entry,
  a desktop shortcut and "start with Windows" if you want them, and puts an uninstaller in *Settings → Apps*.
  - **Coming from another idler?** Pick ArchiSteamFarm, Idle Master or "another idler" and the dashboard's setup
    opens straight on bringing your accounts over (see [Coming from another idler](Accounts#coming-from-another-idler)). It
    finds ASF by itself if it's on your Desktop, in Documents or Downloads.
  - **Already have a portable nocat.farm?** It offers to **move it here** - accounts, settings and history come
    along, the old copy is closed first and its folder is left alone.
  - **Already installed?** Running a newer setup offers **update** (or **reinstall**) and **uninstall**. Your
    accounts and settings stay as they are.
  - Uninstalling asks whether to keep your accounts and settings, in case you install it again.
- **The portable zip, `nocat.farm-v….zip`.** Right-click → **Extract All…**, open the folder, run
  **`nocatFarm.exe`**. Nothing is installed; everything - settings, logs, login tokens - stays in that folder.

(The files ending `_linux-x64` and `_linux-arm64` are for Linux.)

Nothing else to install either way. A small window opens, and the dashboard opens in your browser at
`http://127.0.0.1:7242/`.

Unattended install (for scripts): `nocat.farm-v…-setup.exe /VERYSILENT /DIR="C:\nocat.farm" /STARTUP=no /DESKTOP=no
/MOVE=no /PORT=7300`.

On Linux or a server, see [Linux and Docker](Linux-Docker-and-VPS).

## 2. The first-run setup

The first time, the dashboard walks you through a short setup. You can skip it any time, and replay it later from
the Overview page (**Show the walkthrough again**).

A bar along the top shows how far you are, and every step has **Back**, and **Skip** where it makes sense.

1. **Language.** Pick yours. It changes straight away.
2. **Easy or Advanced.**
   - *Easy* (the default) asks a few plain questions: your phone, keeping it up to date, then the account. About
     two minutes.
   - *Advanced* adds opening it from anywhere, notifications (Discord and Telegram), the update hours, and at the
     end opens all of the account's settings. For people who've used ArchiSteamFarm or another idler.
3. **Your phone.** *Yes, set it up* opens the dashboard to your wifi: you pick a dashboard password, then scan the
   QR code with your phone. If Windows Firewall is blocking it, the button to let it through is right there.
   *Not now* keeps it on this PC only.
4. **From anywhere** (Advanced). The same, away from home - your router forwards the port, like Jellyfin. It needs a
   password of at least 12 characters.
5. **Notifications** (Advanced). Connect Telegram or Discord, and pick whether you're told when an update installs.
6. **Keep it up to date.** One switch: it installs new versions at night, while your accounts sleep. Advanced also
   sets the hours and how often it looks. (On Linux and Docker it tells you when there's a new version instead.)
7. **What kind of account is it?**
   - **My main - I play on it.** It's added in human mode, so it acts like a person. You can also tick
     *I also sign into it from my own Steam app* - then nocat.farm never changes your online status, so it never
     kicks you off Friends & Chat.
   - **A spare or farm account.** Robot mode: it farms cards and idles games around the clock, at full speed.

   You can change this later with the **Human mode** switch in the account's settings.
8. **Add the account.**
   - Type the **Steam account name** (what you type to sign in to Steam - not your display name or email).
   - The **password** is optional. Leave it empty and you're asked once when it signs in.
   - In Advanced you can tick **Sign in with a QR code** instead. You scan a code with the Steam app on your
     phone, and nothing is typed at all.
   - **Using another idler?** If the setup finds one with accounts in it (ArchiSteamFarm, Idle Master, HourBoostr,
     Steam Game Idler...), it lists those accounts instead. Tick the ones to bring, tick **Human mode** on the ones you
     play on yourself, and press **Import them**. *Coming from another idler? Import from it* under the form picks a
     different one. Close the other idler first, so two programs aren't signed in to the same account.
9. **Sign in.** The Steam Guard code, password or QR code is asked for right there in the setup.
10. **Pick its games** (optional). A human-mode account shows its most-played games: tap a main game and a few side
    games. Advanced also asks for its daily routine (hours a day, when it gets on, bedtime). A farm account can
    pick games to idle and a custom game name. **Skip - use the defaults** is always there.

After the first sign-in, nocat.farm keeps a Steam login token, so it signs itself in from then on. No password is
stored unless you type one into the settings.

## 3. What it does by itself

With no setup at all, every account:

- **farms its trading cards**, one game after another, and tells you roughly how long is left
- **idles the games you gave it** once the cards are done (if you gave it any)
- **stands down when you play.** Start a game yourself on that account and it stops. It carries on a few minutes
  after you finish.
- **accepts gifts** - Steam wallet gift cards, guest passes, and games friends gift it
- **accepts donations** - trade offers where you give nothing away
- **collects free event items** - the daily sticker during a Steam sale, and anything free in the Points Shop
- **goes through the discovery queue during Steam sales**, which earns sale items and badge progress
- **watches for bans** and tells you straight away if one appears
- **joins the nocat.farm Steam group** (you can change or clear this - see [Steam groups](Phone-and-Notifications#steam-groups))
- **clears Steam's notification counters**
- **writes a daily summary** in the log at 09:30
- **checks for updates** every 2 hours, and tells you what's new. It only installs one by itself if you turn on
  *Update by itself*.

These are **off** until you turn them on: human mode (unless you picked "My main"), claiming free games, earning
achievements, selling cards, crafting badges, fair card swaps, Discord and Telegram, rep4rep and plugins.

## 4. Finding your way around

**The dashboard** is where you do almost everything. Its tabs:

- **Overview** - every account at a glance, today's cards, and history charts.
- **Accounts** - one card per account: what it's doing, and Start, Pause, Stop, Cards and Settings buttons.
  **+ Add account** is here.
- **rep4rep** - only there if you turn rep4rep on. Most people never see it.
- **Authenticator** - Steam Guard codes and trade confirmations, for accounts with an authenticator.
- **Log** - what happened, in plain words.
- **Console** - type commands.
- **Plugins** - add-ons (off unless you turn them on).
- **Settings** - every switch. Pick **Global settings** or an account on the left.

**The app window** (Windows) shows the log, a command line, and buttons to start or stop everything, open the
dashboard and list your accounts. Click **mini** to shrink it to a small panel with one line per account.

**The tray icon** by the clock has a menu: open the dashboard, show or hide the window, mini mode, start or stop
all accounts, and exit. Closing the window keeps nocat.farm running in the tray.

## 5. Things most people change

All of these are in **Settings** - pick the account on the left. Or type the command shown.

1. **Games to idle** (farm accounts). *What it plays → Games to idle*, or type `play myaccount 730, 440`. These play
   after the cards are done.
2. **A custom game name** (farm accounts). *What it plays → Show as*, or `name myaccount nocat.lol`. Your friends see
   that name instead of the real game, while the real games still count playtime.
3. **Human mode.** *Human mode → Human mode*. Then set **Games and how often** - for example `730:70, 440:30` means
   70% Counter-Strike 2, 30% Team Fortress 2 - and the hours it plays and its bedtime.
4. **Claim free games.** *Free stuff → Claim free games*. Paid games that Steam gives away free-to-keep
   are added to the account.
5. **I sign into this one myself.** *Account → I sign into this one myself*. Turn it on for any account you also
   use in your own Steam app.
6. **Notifications on your phone.** *Global settings → Notifications*: paste a Discord webhook, or connect a
   Telegram bot. See [Discord and Telegram](Phone-and-Notifications#discord-and-telegram).
7. **Start with Windows.** *Global settings → Running in the background → Start with Windows*.

Everyday switches show first. Tick **Show advanced** at the top of Settings for timings, limits and the rest.
Hover over any setting (or type `help <setting>`) to see what it does.

## 6. Everyday commands

Type these in the app window or the dashboard's Console tab. Use the name you gave the account.

| Command | What it does |
|---|---|
| `status` | What every account is doing right now. |
| `start myaccount` · `stop myaccount` | Sign an account in or out. `all` works too. |
| `pause myaccount 60` | Stop playing for 60 minutes, then carry on by itself. `resume myaccount` ends it early. |
| `cards` | Cards left to farm, and about how long it'll take. |
| `play myaccount 730, 440` | Idle these games. |
| `name myaccount nocat.lol` | Show this name instead of the real game. `name myaccount off` removes it. |
| `offers` | Trade offers waiting on your accounts. |
| `update` | Check for a new version. |
| `help` | Every command. `help <command>` or `help <setting>` explains one. |

`tutorial` shows a getting-started checklist that ticks off what you've done.

## 7. Updating

**Windows:** when a new version is out, the dashboard shows an **Update** button. Click it (or type
`update accept`). nocat.farm downloads the new version, signs your accounts out one by one, swaps the files and
restarts. Your accounts, settings, logs and plugins are kept.

**Update by itself (Windows):** set *Update by itself* to **install at night** (Settings → Global settings → Updates &
plugins). It then installs a new version on its own:
- only between the hours you pick (3 to 6 in the morning unless you change it),
- only after the version has been out for a while (2 hours unless you change it), so a bad release can be fixed first,
- only while no human-mode account is awake and nobody is playing on any of your accounts,
- not while a trade offer or a gift is still waiting its turn - it waits for those first.

*Look for updates every* sets how often it checks (2 hours unless you change it).

**Skip a version:** `update skip` - no more reminders about that version, and it never installs by itself. The next
version after it is announced as usual, and `update accept` still installs the skipped one.

**If a new version won't start**, it's put back by itself: the new version has to run for half a minute first. If it
crashes, or hasn't started after three minutes, the old files go back, the old version starts again, it says so in the
log, and that version is skipped.

**What's new:** the message that a new version is out lists what changed, and so does the log after updating.

**Install messages on Telegram and Discord** (*Send install progress*, off unless you turn it on): "Downloaded 1.4.6 -
installing it now", then "Install complete - now on 1.4.6" with what's new - or that it failed or was undone, and why.

**Linux and Docker:** it tells you when a new version is out, but you update it yourself. See
[Updating on Linux](Linux-Docker-and-VPS#from-the-zip) and [Updating in Docker](Linux-Docker-and-VPS#docker).

## 8. If something looks wrong

- **Check the Log tab first.** It says what happened in plain words.
- **"Steam Guard code needed" / it asks for a password.** Type the answer in the bar at the top of the dashboard,
  or at the `?` prompt in the app window. `answer <text>` works too.
- **An account stopped trying to sign in.** After 3 failed sign-ins in a row it stops, to protect your internet
  connection from Steam's limits. Check the password, then `start myaccount`.
- **"Rate-limited" or "too many logins".** Steam slows down a PC that asks too much (usually after lots of
  restarts). It waits it out by itself.
- **Steam kicks you off Friends & Chat.** Turn on *I sign into this one myself* for that account.
- **Friends see the real game, not your custom name.** The account card warns "Steam shows …" and nocat.farm puts
  the name back by itself. On a human-mode account there is no custom name - that's on purpose.
- **Nothing is farming.** Type `cards myaccount`. If there are no cards left, it idles its games (if any).
  If it says it's waiting, human mode may have it asleep or on a break - `human myaccount` shows its day.
- **The settings page looks short.** Tick **Show advanced**.
- **Still stuck?** Open an [issue](https://github.com/VisaHolder/nocatfarm/issues) and paste the log lines.
