# Cards and idling

## Card farming

*For: controlling which cards farm and when.*

On by default (*Farm trading cards*). It reads the account's badge pages, then:

1. Games that need more playtime before cards drop are played together, up to 32 at once (31 with a custom game
   name).
2. Then each game is played on its own until its cards stop dropping.
3. When no cards are left, it idles its games, or signs out if *Log out when finished* is on.

Drops are noticed the moment Steam announces them. `cards myaccount` shows what's left per game and about how long
it will take - Steam's usual 30 minutes a card at first, then the account's own pace.

Turn it off for one account: *Farm trading cards*, or `set myaccount FarmCards false`.

**Useful settings** (most under Show advanced): *Farm in this order*, *Farm these first*, *Only farm those*,
*Never touch these*, *Skip games you've never played*, *Hours before cards drop* (set 0 if the account has spent over
$5 on Steam), *Give up after* (8 hours per game), *Farm cards only from … until* (a clock window), *Farm while
appearing offline*, *Log out when finished*, and *Farm in sittings, not flat out* with *Hours a day to farm*.

**Farming on a human-mode account.** *When to farm cards* decides:

| Choice | What happens |
|---|---|
| **day, in its sittings** (default) | Cards farm in its normal sittings, with breaks, meals and bedtime. |
| **night, while it's asleep** | Cards farm only while it's asleep and invisible. By day it plays its usual games. |
| **any time** | Non-stop until the cards are done. |
| **mixed** | Some sittings farm cards (*Share of sittings that farm cards*, 40%), the rest play its usual games. |

After a game's last card it keeps playing it for 15-20 minutes before a break (*After the last card, keep
playing*).

**The `drops` command - you pick the game:**

```
drops myaccount 460920 2    # get 2 cards from game 460920 first
drops myaccount             # the next game with cards
drops myaccount off         # stop early
```

On a human-mode account the game plays in its normal sittings until those cards drop. On other accounts it plays
non-stop, and gives up if drops stop coming.

**Refund protection** (off by default, *Protect refundable games*). Games bought in the last 14 days with under
2 hours played are left alone by everything - farming, idling, grinds and the hunter - so you can still refund
them. Gifted games count too (*...gifted games too*, on).

## Idling and a custom game name

*For: farm accounts. Not available on human-mode accounts.*

- **Games to idle** (`play myaccount 730, 440`, or `play myaccount none`) - up to 32 games, played for playtime once
  the cards are done. You can paste store links.
- **Show as** (`name myaccount nocat.lol`) - friends see this name instead of the real game, while the real games
  still count playtime. `name myaccount off` removes it. *Keep the name while farming* (on) keeps it during card
  farming too.
- If Steam starts showing the real game instead, the account card warns "Steam shows …" and the name is put back.
- **Play as if on** - the device badge friends see: PC, phone, Big Picture, VR or controller.
- **Appear as** (`persona myaccount invisible`) - online, offline, busy, away, snooze, looking to trade, looking to
  play or invisible. Invisible still plays and farms.

Human mode hides the idle list and the custom game name, because an account showing a made-up game or playing 30
games at once doesn't look like a person. The idle list is set aside and put back exactly as it was if you turn
human mode off.

## Free stuff

*For: collecting everything Steam gives away.*

| What | Setting | Default |
|---|---|---|
| Wallet gift cards and guest passes | *Accept gifts and guest passes* | on |
| Games friends gift the account | *Accept gifted games* | on |
| Daily sale sticker, 0-point Points Shop items | *Claim free event items* | on |
| Discovery queue (earns sale items) | *Go through the discovery queue*: off / during sales / every day | during sales |
| Paid games given away free-to-keep | *Claim free games* | off |
| Paid DLC marked down to free | *...free DLC too* | off |
| The DLC's game, if that's free too | *...and its game, if that's free too* | on |

- **Gifts** wait 2-15 minutes first (*Accept a gift after*). A gift is never declined. Turn *Accept gifted games*
  off to decide each gifted game yourself.
- **Free games** are found from Steam itself: the store's list of games at 100% off, and Steam's change feed. Only
  released, paid games showing 100% off are claimed - never free-to-play games, demos or "free editions".
  Steam allows about 30 activations per 90 minutes, so it stops at 20 to leave room for you.
- **Free DLC** needs the game. If the game is missing but free right now, it claims the game first, then the DLC.
- Commands: `freeitems [account|all]` looks for event items now; `queue [account|all]` does the discovery queue
  now.

## Booster packs, badges, selling and level-up

*For: turning cards and gems into levels or money.*

- **Booster packs.** List games in *Make booster packs for*, and each gets a pack a day as Steam allows, using
  tradable gems first. `booster myaccount` shows gems and which games can be made now; `booster myaccount 730, 440`
  makes those packs now. *Open booster packs* (off) opens packs that land in the inventory.
- **Badges.** *Craft badges from card sets* (off) turns full sets into badges once a day. That's what raises your
  Steam level.
- **Selling.** `sell myaccount` shows which spare cards it would list and what you'd get after Steam's fees.
  `sell myaccount do` lists them (5 by default); `sell myaccount relist` takes down week-old listings the market has
  gone under. *Sell duplicate cards* (off) does it by itself every 8-14 hours. It keeps what you need for badges and
  never sells foils. Listings need confirming in the Steam app, unless the authenticator is here.
- **Level-up planning.** `levelup myaccount 50` says what reaching level 50 would cost: badges it can craft now, sets
  it has nearly finished, and the cheapest full sets on the market for the rest. Prices are looked up in the
  background - wait for "level plan … is ready" in the log, then run it again.
- `level`, `balance` and `points` show each account's Steam level, wallet and Points Shop points.

## Product keys

*For: activating Steam keys.*

```
redeem AAAAA-BBBBB-CCCCC            # tries each account until one can use it
redeem myaccount AAAAA-BBBBB-CCCCC  # only myaccount
redeem keys.txt                     # a text file full of keys
keys                                # keys still waiting
```

More than five keys queue up and activate slowly, because Steam limits activations. Keys given to a named account
only ever go to that account, queued ones too. `keys clear` empties the queue.
