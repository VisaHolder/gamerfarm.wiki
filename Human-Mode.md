# Human mode

*For: accounts you want to look like a real player - usually your main.*

Turn it on per account: *Human mode*, or `set myaccount LegitMode true`. Then the account:

- plays **one game at a time**, in sittings of believable length, with a main game and a few side games
- has **different weekdays and weekends**, and now and then a **day off**
- takes **short breaks and meal breaks**, sometimes showing Away or offline
- **settles in** after signing in before starting a game. No game starts until at least 3 minutes after sign-in and
  several checks that you aren't playing on the account yourself - no setting shortens that.
- **goes to bed** at night, and can bank hours invisibly overnight (*Bank hours overnight* with *Games to idle
  overnight*)
- **answers like a person** - trades, gifts and friend requests each wait their own time, and while it sleeps they
  wait for morning (*Only react while awake*, on)
- does behind-the-scenes things (badges, free games, booster packs, selling) at any hour, but not the moment it
  signs in
- when you stop it, **finishes up for a few seconds** instead of vanishing mid-game

**What it switches off on that account:** games to idle, the custom game name, keep-name-while-farming, farm in
sittings, hours a day to farm, farm while appearing offline, and log out when finished. They're hidden while human
mode is on and come back when you turn it off.

**Setting it up.** The main settings are in front; the fine detail is behind Show advanced.

```
set myaccount GameWeights "730:70, 440:20, 550:10"   # games and their share - the first is the main game
set myaccount WeekdayHours 6                         # about 6 hours Monday to Friday
set myaccount WeekendHours 9
set myaccount DayStartHour 13                        # gets on around 1pm
set myaccount BedHour 2                              # goes to bed around 2am
```

Some days go on the main game alone (*Days on the main game only*, 25%), so side games show up in bursts. That
lowers their weekly share - the dashboard and `human` show the real weekly figure next to the one you set.

**Checking on it.**

```
human myaccount          # what it's doing today and what it played
human myaccount week     # a sample of the next seven days
human myaccount reroll   # throw today's plan away and roll a new one from the current settings
wake myaccount           # wake it up and start its day now (bedtime stays the same)
```

A day is planned once, when it wakes, so changes to its hours or main game show from tomorrow - or straight away
with `reroll`.

**Hour targets** (*Hour targets*, Show advanced). Get a game to a number of hours, optionally by a date:
`730:100@2026-12-01, 440:50` means Counter-Strike 2 to 100 hours by 1 December, TF2 to 50 whenever. Cards still
come first; after that sittings lean toward games that are behind. `hours myaccount` shows progress and the daily
pace a date needs.

**selfcheck.** `selfcheck myaccount` gives a human-mode account a score out of 100 for how real it looks from
outside - hours on the profile, games at once, a made-up game name, no daily rhythm, rep4rep comments - and names
the setting that fixes each problem. Without a name it checks every human-mode account.

**grind overrides it.** `grind myaccount 730 3` puts the account on one game for 3 hours, then back to normal. On a
human-mode account it eases in. With *Earn achievements over time* on, a grind earns achievements at the grind
spacing (*While grinding, one achievement every*, 12-24 minutes).

**Every wait is a setting** (Show advanced, human-mode accounts): *After waking, wait at least … up to* (10-90
minutes) for things people can see; *After signing in, behind-the-scenes things wait at least … up to* (5-60);
*Behind-the-scenes things wait for its day too* (off); *On a break, go Away after at least … up to* (2-10);
*Answer one trade offer at a time* (on).

## Staying out of your way

*For: accounts you also play on.*

- **Stand down when you play** (on). Start a game on the account yourself and nocat.farm stops playing on it.
- **Wait before resuming** (5 minutes). How long after you stop before it carries on. A human-mode account waits a
  random time, up to three times this.
- **I sign into this one myself** (off). Never changes the online status, so your own Steam app keeps Friends & Chat.
- **Clear Steam's notifications** (on) marks the notification tray read on every sign-in, and *Clear the new-items
  badge* (on) clears the green counter after each drop. Turn these off if you also use the account and want to see
  them.
