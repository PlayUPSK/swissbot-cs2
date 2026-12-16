# eBot, MatchZy, Get5 and SwissBot

Four tools organisers use, or used, to run Counter-Strike matches. Each fits a different event.

## Get5

Get5 is a SourceMod plugin, and SourceMod does not exist for CS2. Get5 stayed with CS:GO. Its match config format survived and other tools still read it.

## MatchZy

MatchZy is a free, open-source CS2 plugin built on CounterStrikeSharp. You install it on each game server. It handles the ready system, knife round, pauses, round backups and a practice mode, and it can load a match from a Get5-style config. For a scrim server, a PUG night or a small cup with one technical admin, it is often all you need.

## eBot

eBot is an open-source match bot with a web panel, the default for CS:GO leagues and LANs for years. An admin creates a match and assigns a server, and the bot runs warmup, knife round, live rounds and score over RCON and the server log. You host and maintain the panel, bot and database yourself, and CS2 support depends on community updates.

## SwissBot

SwissBot is a hosted tournament platform. You add your own servers by RCON, build a season from a format and a match preset, and SwissBot creates the matches and veto rooms and runs every series. Nothing to install or host.

## Side by side

| | eBot | MatchZy | SwissBot |
|---|---|---|---|
| What it is | Self-hosted bot and panel | Plugin on each server | Hosted platform with a panel |
| Setup | Install panel, bot and database | Install CounterStrikeSharp and the plugin on every server | Add servers with their RCON details |
| Game servers | Your own | Your own | Your own, online or LAN, no tunnels |
| Starting matches | Create each match | Load a config per match | Seasons create and start matches |
| BO3 and BO5 | Often needs an admin between maps | One config per match | Next map loads by itself |
| Map veto | Separate tool | Outside the tool | Veto rooms that start the match |
| Brackets | Separate tool | Outside the tool | Swiss, elimination, GSL, round robin |
| Round restore | RCON and backup files | Commands | One click in the panel |
| Statistics | Basic | Per server, database or CSV | Statistics, advanced metrics, leaderboards |
| Practice mode | No | Yes | No, built for match days |
| Price | Free, you host it | Free | €3 per map |

## Which one fits

- **Scrims, practice and PUGs:** MatchZy. Free, with a practice mode.
- **A small cup run by one technical admin:** MatchZy works; SwissBot saves the manual steps.
- **A league, a LAN or any event with a schedule, several servers and an audience:** SwissBot. The price per map is less than one admin hour.

Longer versions: [eBot alternative](https://swissbot.eu/guides/ebot-alternative/) and [MatchZy, Get5 or SwissBot](https://swissbot.eu/guides/matchzy-get5-alternative/).
