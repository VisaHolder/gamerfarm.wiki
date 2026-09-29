# Phone and notifications

## Discord and Telegram

*For: notifications on your phone and control from anywhere.*

Set up under **Settings → Global settings → Notifications**. The dashboard has step-by-step guides for both.

In the log, lines from Telegram and Discord are marked `telegram` and `discord`. Their colours are under the
same section with **Show advanced** ticked (*Telegram's colour in the log*, *Discord's colour in the log*), from the
same palette as each account's *Colour in the log*.

**Discord notifications** (a webhook - it only posts):

1. In Discord: Server Settings → Integrations → Webhooks → New Webhook → Copy Webhook URL.
2. Paste it into **Discord webhook** and save.

**Discord commands** (your own bot - optional, separate from the webhook):

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) and sign in.
2. Press **New Application**, name it `nocat.farm`, tick the box and press **Create**.
3. Open **Bot** on the left, press **Reset Token** and copy the token.
4. Paste it into **Discord bot token** and press **Save**. A few seconds later the dashboard says the bot is online and
   shows **Add the bot to your server**.
5. Open that link and add the bot to a server you own (a new, empty one is fine).
6. Press **Connect Discord**. It shows a one-time code (it works once, for 10 minutes). In Discord, type
   `/connect` and the code - in the server, or in a private chat with the bot (click the bot in the member list and
   send it a message). The bot answers "Connected."

From then on only your Discord account is obeyed; anyone else gets a private "not allowed". In a server the answers
are only shown to you (they can hold Steam Guard codes). To connect a different Discord account, press
**Connect Discord** again, or clear *Discord owner* (Show advanced). *Take commands from Discord* (on) switches the bot
off without removing the token.

**Telegram** (notifications and commands):

1. In Telegram, message **@BotFather**, send `/newbot`, and copy the token it gives you.
2. Paste it into **Telegram bot token** and press **Save**.
3. Press **Connect Telegram**. It opens your bot with a private link - press **Start** there. The dashboard then says
   "Telegram is connected."

Only your own connected chat is listened to. Type `notify test` (or press *Send a test message*) to check both.
`notify` shows what's set up and what gets sent.

**What gets sent** - ten switches (Show advanced):

| Switch | Default |
|---|---|
| Send card drops and badges | on |
| Send free games, items and gifts | on |
| Send trades | on |
| Send problems that need you | on |
| Send updates (a new version is out) | on |
| Send install progress (installing, installed, failed) | off |
| Send the daily summary | on |
| Send profile comments | off |
| Send achievements | off |
| Send rep4rep comments | off |

**Telegram commands** (*Take commands from Telegram*, on):

- `/status` - a summary of every account, the last 24 hours, and the version
- `/help` - the command list
- `/console` - console mode: type commands without the `/`. Send `/console` again to leave.
- Any other command with `/` in front, like `/cards`, `/offers`, `/trade accept myaccount 4`, `/2fa myaccount`.
- `/remove <account>` and `/exit` need `confirm` on the end - `/remove farm1 confirm`, `/exit confirm` - because
  nocat.farm can't be started again from Telegram.

**Discord commands** (*Take commands from Discord*, on) - pick them from the `/` menu:

- `/status` - a summary of every account, the last 24 hours, and the version
- `/dashboard` - the dashboard's links (this PC, same wifi, from anywhere)
- `/cards`, `/human`, `/offers`, `/confirmations`, `/2fa`, `/stats`, `/update` - the everyday ones. Each has an
  optional `args` box for what goes after it: `/human args: week`, `/offers args: kylro`, `/update args: accept`.
- `/nocat command: ...` - any console command, like `/nocat command: pause kylro 30` or
  `/nocat command: trade accept myaccount 4`
- `/help` - the command list
- `/connect code: ...` - connect your Discord account (see above)
- `remove` and `exit` need `confirm` on the end, as on Telegram: `/nocat command: remove farm1 confirm`.

`notify` says whether the bot is online, under which name, and which Discord account it's connected to.

**Pop-ups on Windows.** *Show pop-ups* turns them on or off. Four kinds, each with its own switch (Show advanced):
*Pop up when you earn* (cards, credited comments), *Pop up for comments* (on your profiles), *Pop up for problems*
(Steam Guard needed, failed sign-ins, comment bans, bans) and *Pop up for trade offers*.

**Discord profile card** (*Global settings → Discord profile*, **off**). While nocat.farm is open, your Discord profile
shows *Playing nocat.farm*, with what it's doing and today's cards. It needs the Discord app open on the same PC,
and Discord's Activity Privacy letting it share what you play. Nothing goes over the internet for this. Options
(Show advanced):

- *Accounts it shows* - empty means every account not in human mode; `all`, or names separated by commas
- *Featured account* - whose Steam avatar sits on the logo
- *Show account names*, *Show accounts online*, *Show an account's avatar*, *Show how long it's been running* (all on)
- *Button 1* and *Button 2* - `github` (a Get nocat.farm button), an account name (a link to its Steam profile),
  `Label | https://link`, or empty. Discord doesn't show your own buttons to you; other people see them.

## Daily summary

*For: a once-a-day look at what every account did.*

*Daily summary in the log* (on) writes a summary at 09:30 (*Summary time · hour* and *· minute*): per account, hours
banked, cards and rep4rep comments in the last 24 hours, plus a running total and a line for all accounts together.
If the PC was off at that time, it's written on the next start. With *Send the daily summary* on, it goes to
Discord/Telegram too. `stats` shows the same 24-hour figures any time, then cards and comments by hour.

## Steam groups

*For: getting all your accounts into a group - or keeping them out.*

- **Groups every account joins** (*Global settings → All accounts*). It starts with the nocat.farm group. Paste group
  links or short names, separated by commas. **Clear the box to stop joining it.**
- **Join the shared groups** (per account, Show advanced, on). Turn it off to keep one account out.
- **Also join these groups** (per account) - groups only that account joins.
- **Accept group invites** (off) - join groups the account is invited to.

Each account joins at its own random time, minutes apart. Only open groups work; ones that need approval or an
invite are skipped, and the log says why. `joingroup <account|all> <link>` joins one now.
