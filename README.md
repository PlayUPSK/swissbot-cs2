# SwissBot: CS2 tournament management tool and eBot replacement

SwissBot runs Counter-Strike 2 tournaments on the game servers you already have, online or on LAN. Teams sign up, brackets fill in, captains do the map veto in the browser, and every match runs by itself from the ready check to the final score.

It is hosted, so there is no panel or database to install. It needs no plugin on your servers either: SwissBot controls them over RCON.

[Website](https://swissbot.eu) · [Guides](https://swissbot.eu/guides/) · [Documentation](https://swissbot.eu/docs/) · [Join the waitlist](https://swissbot.eu/#waitlist)

![SwissBot match page during a live round: score, map series, pause and timeout buttons, and the server log](images/live-control.webp)

- **Proven:** used by tier 1 and tier 2 European tournament organisers for three years, and at the StarLadder Budapest Major 2025.
- **Price:** €3 per map. Public access opens on 1 February 2027.
- **Made by:** [PlayUP](https://playup.sk), Slovakia.

## What it does

| Area | What SwissBot does |
|---|---|
| Team registration | Captains send their roster, photos and logo through a link. You approve, and the team is created. |
| Brackets | Swiss, single and double elimination, GSL and round robin. When both teams of a match are known, the match is created on a free server. |
| Map veto | A veto room for BO1, BO3 and BO5. Captains open a link, no account needed. The match starts from the result. |
| Automatic start | Matches start 5 to 60 minutes before their planned time. If something is missing, the panel says what. |
| Match flow | Ready check, knife round or fixed sides, MR12 and overtime rules. In a BO2, BO3 or BO5 the next map loads by itself. |
| Pauses | Tactical timeouts and technical pauses, counted for each team. |
| Round restore | Every round is saved. Pick one and restore it with one click. |
| Admin control | One live page per match with score, chat, server log, RCON console and forfeits. Move a match to another server from the panel. |
| Late teams | A clock runs and the game chat names the missing players. When it runs out, an admin decides. |
| Dropped players | See who left, when, and whether there was damage. Pause or restart the round with one click. |
| Player requests | A player types `.request` in the game chat, and it stays open in the panel until an admin takes it. |
| Server rescue | If a game server crashes and restarts, bring the match back and load the last saved round. |
| Servers | Your own servers, online or on LAN with no tunnels. Check connection, RCON password and logs before a match. A password for each match, and CSTV. |
| Statistics | Kills, damage, KAST, trades and clutches as the rounds are played. |
| Notifications | Match starts, results and pauses on Discord, Telegram or your own webhook. Separate alarms for your staff when a player drops, a server goes down, a team is late or a server misses a CS2 update. |

[Match day with SwissBot](docs/match-day.md) explains what happens when a team is late, a player drops or a server goes down.

## How it works

1. **Connect your servers.** Add their address and RCON password in the panel. See the [server requirements](docs/server-requirements.md).
2. **Build the season.** Add teams or open registration, choose the format, and save the match rules once.
3. **Run match day.** Matches run on their own. Admins step in only for [real problems](docs/match-day.md).

| Every match on one page | Map veto in the browser |
|---|---|
| ![SwissBot match list with three live matches on different servers](images/match-list.webp) | ![SwissBot veto room of a finished BO3 veto with every ban, pick and side choice](images/map-veto.webp) |

![SwissBot list of round backups with a Restore button for every round](images/round-restore.webp)

The pictures show demo teams.

## Does SwissBot need a plugin?

No. SwissBot runs your matches over RCON, so there is nothing to install on your servers. An optional plugin for Enterprise partners adds team logos, roster names, demo upload and lag data.

| | Without a plugin | With the optional Enterprise plugin |
|---|---|---|
| Map veto, ready check, knife round, pauses | Yes | Yes |
| Round backups and round restore | Yes | Yes |
| BO3 and BO5 series, brackets, statistics | Yes | Yes |
| Team logos as player avatars, roster names in the game | No | Yes |
| Players placed on the right side, only the rosters let in | No | Yes |
| Demo upload to the match page | No | Yes |
| Server load and every player's ping in the panel | No | Yes |

The plugin is one file and needs neither Metamod nor CounterStrikeSharp.

## SwissBot, eBot, MatchZy and Get5

| | eBot | MatchZy | Get5 | SwissBot |
|---|---|---|---|---|
| What it is | Self-hosted match bot and web panel | Plugin on each game server (CounterStrikeSharp) | SourceMod plugin | Hosted tournament platform |
| CS2 | Yes, repository last changed in November 2023 | Yes | No, CS:GO only | Built for CS2 |
| Your own servers | Yes | Yes | — | Yes, online and LAN |
| Install | Panel, bot and database | Framework and plugin on every server | — | Nothing, no plugin. Add servers by RCON |
| BO3 and BO5 | BO3, next map loads by itself. No BO5 | One config per match | — | Next map loads by itself |
| Map veto | In the game chat | In the game chat | — | Veto rooms that start the match |
| Brackets | None of its own, works with Toornament | Separate tool | — | Built in |
| Price | Free, self-hosted | Free, open source | Free | €3 per map |

[The full comparison](docs/comparison.md) also covers 5Stack and Auto Tournament, and says which tool fits which event.

## Who uses it

StarLadder (Budapest Major 2025), CCT, NODWIN Gaming, Elisa Esports, Relog Media, PLAYzone, Y-Games and Tatry Play.

Enterprise partners also get leaderboards, coach tablets, broadcast data, server configs, the optional server plugin, a live event stream and REST API, TeamSpeak voice control, and accounts with roles and an action log. These are not part of public access.

## Guides for CS2 tournament organisers

- [How to run a CS2 tournament on your own servers](https://swissbot.eu/guides/run-a-cs2-tournament/)
- [CS2 Swiss format, explained](https://swissbot.eu/guides/cs2-swiss-format/)
- [CS2 map veto formats](https://swissbot.eu/guides/cs2-map-veto/)
- [CS2 tournament server config, explained](https://swissbot.eu/guides/cs2-tournament-server-config/)
- [CS2 match admin commands](https://swissbot.eu/guides/cs2-match-admin-commands/)
- [How long a CS2 match takes](https://swissbot.eu/guides/cs2-match-length/)
- [CS2 practice config](https://swissbot.eu/guides/cs2-practice-config/)
- [CS2 server plugins: setup, updates, and matches without them](https://swissbot.eu/guides/cs2-server-plugins/)
- [GOTV setup for CS2 tournaments](https://swissbot.eu/guides/cs2-gotv-setup/)
- [eBot alternative for CS2](https://swissbot.eu/guides/ebot-alternative/)
- [MatchZy, Get5 or SwissBot](https://swissbot.eu/guides/matchzy-get5-alternative/)

## In this repository

SwissBot itself is closed source and hosted. This repository holds free reference material for organisers:

- [configs/tournament.cfg](configs/tournament.cfg): a complete CS2 tournament server config (MR12, overtime, timeouts, team damage, GOTV), with [notes on loading it](configs/README.md). It works with or without SwissBot.
- [docs/match-day.md](docs/match-day.md): automatic start, late teams, dropped players, server rescue and alarms.
- [docs/server-requirements.md](docs/server-requirements.md): what a CS2 server needs to run matches with SwissBot.
- [docs/comparison.md](docs/comparison.md): eBot, MatchZy, Get5, 5Stack, Auto Tournament and SwissBot in detail.
- [docs/faq.md](docs/faq.md): short answers to common questions.

## Contact

Running an event before public launch? Write to info@playup.sk, or follow [@swissbotcs on X](https://x.com/swissbotcs).

## License

The configs and documents in this repository are under the [MIT License](LICENSE). SwissBot, the hosted platform, and the pictures of its panel are property of PlayUP.
