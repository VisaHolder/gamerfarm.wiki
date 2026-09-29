# rep4rep

*For: people who use rep4rep.com. Most people won't want it.*

rep4rep is an outside site where users trade Steam profile comments for points. It's **off by default** - its tab,
points and settings stay hidden until you turn on *Use rep4rep at all* (*Global settings → rep4rep account*).

1. Turn it on, open the **rep4rep** tab and paste your API token (from rep4rep.com → Settings). It's checked before
   it's saved.
2. Turn it on per account: *Post rep4rep comments*, `set myaccount Rep4Rep true`, or the tab's **Turn it on for
   all** button.

Steam allows about **10 comments per 24 hours** on people who aren't your friends. *Most per 24 hours* (10) enforces
that, and the count survives restarts. Comments are spaced 10-25 minutes apart, only between 10:00 and 23:00. If
Steam refuses an account below the cap, it learns that account's real limit (*Learn the real limit*, on).

```
rep4rep                     # summary
rep4rep points              # points to spend, and points still being checked
rep4rep tasks myaccount     # comments waiting for one account
rep4rep now myaccount       # post now (never past the daily cap)
rep4rep pause myaccount     # hold it; rep4rep resume to carry on
rep4rep rest myaccount      # a full day off, then a clean start
```

*Hold commenting for (hours)* (Show advanced) pauses every account for that many hours, then carries on by itself.
Points show as pending first while rep4rep checks the comment landed.
