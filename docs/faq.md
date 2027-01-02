# FAQ

**What is SwissBot?**
A Counter-Strike 2 tournament platform. It runs matches on the organiser's own servers and automates team registration, brackets, map veto, pauses, round backups and statistics.

**Who uses it?**
Tier 1 and tier 2 European tournament organisers, for three years. It was used at the Budapest Major 2025. Organisers include StarLadder, CCT, NODWIN Gaming, Elisa Esports, Relog Media, PLAYzone, Y-Games and Tatry Play.

**Is SwissBot an eBot replacement?**
Yes. It runs matches over RCON on your own servers, as eBot does, and adds BO5 series and veto rooms. It is hosted, so there is no panel, bot or database to maintain.

**Do I need to rent servers from SwissBot?**
No. SwissBot connects to the CS2 servers you already run. You keep full control of your infrastructure.

**Do I need to install a plugin?**
No. SwissBot runs your matches over RCON, so there is nothing to install on your servers. An optional plugin for Enterprise partners adds team logos, roster names, demo upload and lag data.

**Does it work at LAN events?**
Yes. LAN servers need no tunnels or special network setup, and enterprise partners can put a coach tablet on every team's desk.

**Can matches start by themselves?**
Yes. Switch it on for a season, and its matches start 5 to 60 minutes before their planned time. The players join and type `!ready`.

**What happens when a player drops or a server crashes?**
SwissBot shows it on the match page and can alarm your staff on Discord or Telegram. An admin then decides whether to pause, restart the round or bring the match back. See [Match day with SwissBot](match-day.md).

**Does SwissBot forfeit a late team automatically?**
No. It runs a clock and shows who is missing. When the time is up, an admin gives more time or gives the map to the other team.

**How much does it cost?**
Public access costs €3 per map. Enterprise partners have their own agreement.

**When can I sign up?**
Public access opens on 1 February 2027. [Join the waitlist](https://swissbot.eu/#waitlist) and you get one email when your invite is ready.

**Can I get live match data into my own tools?**
Enterprise partners can, through a WebSocket event stream and a REST API. Public access does not include the API.

**Is SwissBot open source?**
No. SwissBot is a hosted, proprietary platform. This repository holds free reference material for organisers.
