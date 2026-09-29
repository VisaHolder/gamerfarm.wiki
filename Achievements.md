# Achievements and the hunter

*For: earning achievements slowly and believably.*

```
cheevo myaccount 440                  # its achievements, easiest first, with how rare each is
cheevo myaccount 440 unlock all       # all the ones that can be set, now
cheevo myaccount 440 unlock ACH_NAME  # just one
cheevo myaccount 440 lock ACH_NAME    # put one back
```

Unlocking a whole list at once shows on the profile forever, with one timestamp. **Earn achievements over time**
(`UnlockAchievements`, off) is the gentle way: easiest first, only in a game the account is actually playing,
roughly one per hour of play. It never finishes more than 90% of a game (*Finish no more than*), rare achievements
only open up as playtime builds, and milestones wait for the achievements they depend on. *How fast* makes the gaps
longer or shorter. *Never in these games* keeps it out of games you pick.

The order is one a real player could have earned, in every game: mostly easiest first (now and then the second
easiest, so it isn't a perfect robot order), and never out of sequence. "10 kills" waits for "5 kills" - the number
can be in the name or only in the description - "Chapter Two" waits for "Chapter One" (and "Act II" for "Act I"),
"beat it on Hard" waits for "beat it on Normal", and "finish the game" or "the final mission" wait for every chapter,
mission and act before them.

It also knows how long each game really takes (*Pace by how long games really take*, on). It looks up a typical
player's hours for the game (public SteamSpy figures; only the game's ID is sent) and paces to them. "Finish the game"
waits until the account has played most of a normal playthrough. Chapter 5 of 10 waits for about 40% of it. A long
game's rare achievements open more slowly than a short game's.

Some games' achievements are set by Steam's servers, not the client (Counter-Strike 2 is one) - nothing can unlock
those, and the log says so.

**The hunter** (*Achievement boost*, off) picks games to play so there's something to earn. It needs *Earn
achievements over time* on too.

- *games you pick* - works through *Boost these games*
- *all single-player* - finds single-player games with achievements in the library, played or not (never DLC, demos
  or games with few reviews). Turn on *Only hunt games you've played* to skip the ones the account never launched.

It keeps a few games on the go at once, like a person does. It takes turns between the first 3 on its list (*Games in
rotation*), about 2 hours per turn (*Play each for about*), and never plays the same one twice in a row.

When a game reaches about 65-75% of its achievements (*Move to another game at about* / *...up to*, a different random point for
each game), the hunter has had enough of it for now. That game rests for 3-14 days (*Come back to a game after* /
*...to*) and the next game on the list takes its slot. Each time it comes back, it goes a bit further in, up to your
*Finish no more than* limit. Only a `grind` you type goes to 100%. Games with nothing left to earn are skipped.

*Hunt at most, hours a day* (0 = no limit) caps the hunting per day. After that, the hunt game leaves a human account's
games until tomorrow, and a robot account stops hunting for the day.

On a **human-mode account** the hunter never takes the account over. The game it's hunting joins the games the
account plays, like one more side game in *Games and how often*, at *Human mode: hunt game's weight*. It's played in
ordinary sittings, with breaks and bedtime, and never cuts another game short. After about *Play each for about* of
playing (spread over those sittings), the next game on the list takes its place.

At first it may say "the store hasn't answered yet" for many games - it looks each one up slowly so Steam doesn't
block it, and starts as soon as it has some. `hunt myaccount` shows what it would play next and why other games were ruled out.

**Steam Families** (*Include family-shared games*, off) lets the hunter use games shared with the account, and
hands a game back when someone in the family starts it (*Give a shared game back when they want it*, on).
