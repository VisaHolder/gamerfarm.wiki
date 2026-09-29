# Safety and FAQ

## Privacy and safety

*For: knowing what it does with your data.*

- **Everything stays on your PC.** Accounts, login tokens and logs are never uploaded.
- **Passwords are optional.** After the first sign-in a Steam login token does the work. Login tokens, saved
  passwords, authenticator secrets and proxy passwords are encrypted on disk - on Windows tied to your Windows user,
  on Linux and Docker with a key only your user can read.
- **What it contacts:**
  - **Steam** - always.
  - **GitHub** - every 2 hours (*Look for updates every*) to check for a new version, and to download one when you say so. Turn the check off
    with *Notify if an update is available*.
  - **Discord, Telegram and rep4rep** - only if you set them up. The Discord profile card talks only to the Discord
    app on your PC.
- **The dashboard is yours.** It only listens on this PC by default. With no password it refuses anything that isn't
  from this PC, even if you open it to the network. Secrets are never sent to the browser. An empty secret box
  means "leave it as it is" - use its **Clear** button to erase one.
- **It never fights you** for your account - see [Staying out of your way](Human-Mode#staying-out-of-your-way).
- **Steam's rules.** Automating your accounts is against Steam's Subscriber Agreement and can get an account limited
  or banned. nocat.farm is built to be gentle, but run it only on accounts you're willing to risk.

## FAQ

**Will I get banned?** Card idlers have been used for years and bans for idling alone are rare - but it is against
Steam's rules, so there's always some risk. Human mode makes an account look far more normal.

**Can I still play on my account?** Yes. Start a game and that account stands down, then carries on a few minutes
after you stop.

**How many accounts can it run?** As many as you like. They sign in one after another so Steam doesn't mind.

**Do I have to type my password every time?** No - once, or never with the QR code.

**Can all my accounts join my Steam group?** Yes - put its link in *Groups every account joins*. See
[Steam groups](Phone-and-Notifications#steam-groups).

**I don't want the nocat.farm group.** Clear *Groups every account joins* (Global settings → All accounts).

**Where are my settings?** In the `config` folder next to `nocatFarm.exe`. Back it up and you've backed up
everything.

**Why don't my custom name and games-to-idle settings show?** The account is in human mode, which hides them on
purpose. Pick its games under *Human mode → Games and how often*.

**Why is a human-mode account offline?** It's asleep, on a break, or taking a day off. `human myaccount` shows its
day, and `wake myaccount` starts it now.

**Replies to commands are in English.** The dashboard, status lines and log are translated into 11 languages;
replies to typed commands stay in English.

## Building from source

*For: developers.*

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download). No npm, no bundler - the dashboard is plain
static files.

```
git clone https://github.com/VisaHolder/nocatfarm.git
cd nocatfarm
dotnet publish src/NocatFarm -c Release -o run
run\nocatFarm.exe
```

On Linux: `dotnet publish src/NocatFarm -c Release -r linux-x64 -o run` (or `linux-arm64`), then `run/nocatFarm`.
`tools/package-release.ps1` builds all three release zips.

`run/` isn't in the repository - it's where your accounts, tokens and logs end up.

Built on [SteamKit2](https://github.com/SteamRE/SteamKit). Everything else is written from scratch for nocat.farm.
