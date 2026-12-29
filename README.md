# SwissBot: CS2 tournament automation and eBot replacement

SwissBot is a hosted platform that runs CS2 matches on the servers an organiser already has, online or on LAN, from map veto to the final round. Your game servers stay yours. There is no plugin, panel or database to install: SwissBot controls the servers over RCON.

It is the modern eBot replacement. Tier 1 and tier 2 European tournament organisers have run their events on it for three years, and it was used at the Budapest Major 2025.

- Website: https://swissbot.eu
- Public access: opens on 1 February 2027 at €3 per map. [Join the waitlist](https://swissbot.eu/#waitlist)
- Made by [PlayUP](https://playup.sk), Slovakia

This repository holds public reference material for organisers: a tournament server config, server requirements, and a comparison with eBot, MatchZy, 5Stack and Auto Tournament. SwissBot itself is closed source and hosted; there is nothing to install from here.

## How it works

1. **Connect your servers.** Add your CS2 servers to the panel with their RCON details. They stay yours, in your data centre or at your venue.
2. **Build the season.** Add teams and save a match preset. Every new match and its veto room start from it.
3. **Run match day.** Series run on their own, from knife round to final score. Admins step in only for real problems, with round backups one click away.

## What it automates

| Area | What SwissBot does |
|---|---|
| Match flow | Ready check, knife round or fixed sides, MR12 and overtime rules, BO1, BO3 and BO5 series. The next map loads by itself. |
| Pauses | Tactical timeouts and technical pauses counted for each team, halftime hold. |
| Admin control | Live control page for every match, one-click round restore, server migration, forfeits, RCON console, chat and server logs, alerts. |
| Map veto | Veto rooms for every common format, coin flip or fixed starter, turn timers. The match starts from the veto result. |
| Seasons | Swiss, elimination, GSL and round robin stages with automatic progression, team registration, one match preset for the whole event, Discord notifications. |
| Teams | Rosters, logos, roster import. |
| Servers | Bring your own servers, LAN ready with no tunnels, a password per match, CSTV. |
| Data | Match statistics and advanced metrics as rounds are played. |

Enterprise partners also get leaderboards, coach tablets, server configs, the optional server plugin, a WebSocket event stream and REST API, TeamSpeak voice control, and account management with roles and an action log. These are not part of public access.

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

## Used by

StarLadder (Budapest Major 2025), CCT, NODWIN Gaming, Elisa Esports, Relog Media, PLAYzone, Y-Games and Tatry Play.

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

More detail in [docs/comparison.md](docs/comparison.md).

## In this repository

- [configs/tournament.cfg](configs/tournament.cfg): a complete CS2 tournament server config (MR12, overtime, timeouts, team damage, GOTV), with notes on loading it. Works with or without SwissBot.
- [docs/server-requirements.md](docs/server-requirements.md): what a CS2 server needs to run matches with SwissBot.
- [docs/comparison.md](docs/comparison.md): eBot, MatchZy, Get5, 5Stack, Auto Tournament and SwissBot in detail.
- [docs/faq.md](docs/faq.md): short answers to common questions.

## Guides

- [How to run a CS2 tournament on your own servers](https://swissbot.eu/guides/run-a-cs2-tournament/)
- [CS2 server plugins: setup, updates, and matches without them](https://swissbot.eu/guides/cs2-server-plugins/)
- [CS2 tournament server config, explained](https://swissbot.eu/guides/cs2-tournament-server-config/)
- [CS2 match admin commands](https://swissbot.eu/guides/cs2-match-admin-commands/)
- [GOTV setup for CS2 tournaments](https://swissbot.eu/guides/cs2-gotv-setup/)
- [CS2 map veto formats](https://swissbot.eu/guides/cs2-map-veto/)
- [eBot alternative for CS2](https://swissbot.eu/guides/ebot-alternative/)
- [MatchZy, Get5 or SwissBot](https://swissbot.eu/guides/matchzy-get5-alternative/)

## Contact

Running an event before public launch? Write to info@playup.sk.

## License

The configs and documents in this repository are under the [MIT License](LICENSE). SwissBot, the hosted platform, is proprietary software of PlayUP.
