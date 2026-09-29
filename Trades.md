# Trades

*For: moving items between your accounts and answering offers.*

**What happens by itself:**

- **Donations** - offers where the account gives nothing - are accepted (*Accept donations*, on).
- **Your own accounts** can trade with it by themselves, if you set that up (below).
- **Fair card swaps** are accepted only if you turn them on (*Accept fair card swaps*, off).
- **Everything else waits for you.** With *Decline everything else* (off) it's declined instead.

Each offer waits 2-15 minutes before it's answered (*Wait at least / And at most*). No Steam Web API key is needed.

**Trade alerts.** Every new offer is announced once - in the log, as a pop-up (*Pop up for trade offers*) and on
Discord/Telegram - with a short number:

```
new trade offer 4 from SomeGuy: you get 1 item(s): ..., you give 3 item(s): ... - waiting for you - trade accept myaccount 4 or trade decline myaccount 4
```

Accepted, declined, needs-confirming and gone (cancelled, answered elsewhere or expired) are announced too.

```
offers myaccount                  # every live offer, with the same numbers
trade accept myaccount 4          # accept offer 4
trade decline myaccount 4         # decline it (or: all)
trade cancel myaccount <offer id> # take back an offer this account sent that hasn't gone through (or: all)
```

Accepting one that sends items out also confirms it, when the account's authenticator is in nocat.farm.

**Trade by itself with** (`AutoTradeWith`). Which accounts it trades with without asking you, and which way. Account
names or SteamID64s, separated by commas:

- `farm1` or `farm1:both` - both ways (the default)
- `farm1:from` - only accept what farm1 sends
- `farm1:to` - let farm1 take items

Example: `farm1, alt:to`. Left empty, it means the accounts in *Your own accounts*, both ways, when *Accept anything
from your own accounts* is on.

**Sending items.**

```
send farm1                       # farm1's items to the first account in "Your own accounts"
send farm1 to myaccount          # farm1's trading cards to myaccount
send all to myaccount cards foils
```

Types: `cards`, `foils`, `backgrounds`, `emoticons`, `boosters`, `gems`, `all`. Without types, `send` uses the
account's *What to send* setting (trading cards by default), and `send … to` sends trading cards. `all` means
everything tradable, including game items like CS2 skins. Types you type in the command are sent as asked; the
automatic sends below always use *What to send*.

- *Send items every* (0 = off) sends on a timer. *Send items when farming finishes* sends once when the cards run
  out.
- Between accounts that aren't Steam friends, Steam needs the other account's trade link token. It's read by itself
  when that account is signed in here; otherwise set *Their trade link token*.
- Offers the account sends confirm themselves when its authenticator is here. Otherwise confirm them in the Steam
  app.

**Matching cards between your accounts.** `match` shows swaps of spare cards between your own accounts that help
both finish sets. `match do` sends them, and the other account accepts them by itself.

**Fair card swaps** (*Accept fair card swaps*, off). One-for-one card swaps from anyone, like the ones card-swapping
sites send. Accepted only when every item is an ordinary trading card from the same game, one for one, and the swap
never sets your sets back: every card given away must still have more copies afterwards than any card coming in had
before. Swaps that would sit in a trade hold are left alone. A swap with someone else is accepted, but its
confirmation waits for you in the Steam app (or the Authenticator page). Swaps between accounts in your nocat.farm
(the ones `match` sends) are always judged this way and accepted by themselves, even with the setting off.
`fairswap myaccount <offer id>` tells you whether an offer passes, and why not - it never accepts or declines.

**Banned games.** Items from games the account is banned in can't be traded. Ban watch adds those games to
*...but not these games* by itself; you can add them too.

## The Authenticator page

*For: accounts whose maFile is in `config/authenticators`, or whose secrets are in their settings.*

The dashboard's **Authenticator** tab shows, per account:

- the **Steam Guard code**, with a ring counting down its 30 seconds, and a Copy button
- **confirmations** waiting - trades (with the items on both sides), market listings, account changes - each with
  **Confirm** and **Deny**. *Select all* then *Confirm* or *Deny* does several at once. It refreshes every 30 seconds.

The same from the console or Telegram:

```
2fa myaccount           # its Steam Guard code (2fa alone lists every account's)
confirmations myaccount # what's waiting, numbered
confirm myaccount 2     # confirm number 2 (or: all)
deny myaccount 1        # deny number 1
```

An account with no authenticator here shows a note saying where to put its maFile.

## Ban watch

*For: everyone - it's on by default.*

*Watch for bans* (on) checks each account's bans every few hours - VAC, game bans, trade ban, community ban - and
tells you straight away when a new one appears: a log line, a pop-up and Discord/Telegram. It only looks; it never
changes anything. Games the account is banned in are left out of trades by themselves. `bans [account|all]` checks
now.

## Inventory value

*For: seeing what your items are worth.*

```
value                    # every account, by game, and the change in the last 24 hours
value myaccount refresh  # read that account's inventory again
```

Priced at the Steam market's median, in *Inventory prices in* (US dollar by default - match it to your Steam store).
Inventories are re-read every 6 hours; prices are looked up slowly so Steam doesn't refuse, so the first valuation of
a big inventory can take hours. Turn *Work out what its inventory is worth* off on accounts that only hold a few
cards. Games listed in *...but not these games* are left out.

## History charts

*For: seeing how things went over time.*

On the Overview page, under Today: **Cards dropped**, **Hours banked**, **Hours by game**, **Inventory value**, and
**rep4rep comments** (when rep4rep is on). Pick 7, 30 or 90 days, and all accounts (*Whole fleet*) or one. A line
compares this week with last week. Daily totals are kept for about 400 days in `config/state/history/`.
