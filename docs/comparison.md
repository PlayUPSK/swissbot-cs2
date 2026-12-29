# CS2 match tools compared: eBot, MatchZy, Get5, 5Stack, Auto Tournament and SwissBot

Tools organisers use, or used, to run Counter-Strike matches. Each fits a different event.

## Get5

Get5 is a SourceMod plugin, and SourceMod does not exist for CS2. Get5 stayed with CS:GO. Its match config format survived and other tools still read it.

## MatchZy

MatchZy is a free, open-source CS2 plugin built on CounterStrikeSharp. You install it on each game server. It handles the ready system, knife round, pauses, round backups and a practice mode, an in-game map veto, and it can load a match from a Get5-style config. For a scrim server, a PUG night or a small cup with one technical admin, it is often all you need.

## eBot

eBot is an open-source match bot with a web panel, the default for CS:GO leagues and LANs for years. An admin creates a match and assigns a server, and the bot runs warmup, knife round, live rounds and score over RCON and the server log. It moves a BO3 to its next map and keeps detailed player statistics. You host and maintain the panel, bot and database yourself. It has a CS2 version, and its main repository was last changed in November 2023.

## 5Stack and Auto Tournament

Both are whole platforms with brackets, map veto and matches, and you host them yourself. 5Stack is free to run for your own events, but [most of it is not open source](https://docs.5stack.gg/license) and you may not offer it to others as a hosted service. Auto Tournament is free for non-commercial use, and [commercial use needs a paid licence](https://autotournament.gg/pricing). Checked on 23 December 2026.

## SwissBot

SwissBot is a hosted tournament platform. You add your own servers by RCON and save a match preset, and every new match and its veto room start from it. SwissBot then runs the whole series over RCON, with no plugin on the server. Nothing to install or host. Brackets and team registration are built in.

## Side by side

| | eBot | MatchZy | SwissBot |
|---|---|---|---|
| What it is | Self-hosted bot and panel | Plugin on each server | Hosted platform with a panel |
| Setup | Install panel, bot and database | Install CounterStrikeSharp and the plugin on every server | Add servers with their RCON details, no plugin |
| Game servers | Your own | Your own | Your own, online or LAN, no tunnels |
| Starting matches | Create each match | Load a config per match | Create the match from a preset |
| BO3 and BO5 | BO3, next map loads by itself. No BO5 | One config per match | Next map loads by itself |
| Map veto | In the game chat | In the game chat | Veto rooms that start the match |
| Brackets | None of its own, works with Toornament | Outside the tool | Swiss, elimination, GSL, round robin |
| Round restore | RCON and backup files | Commands | One click in the panel |
| Statistics | Weapons, clutches, heatmaps | Per server, database or CSV | Statistics and advanced metrics. Leaderboards for enterprise partners |
| Practice mode | No | Yes | No, built for match days |
| Price | Free, you host it | Free | €3 per map |

## Which one fits

- **Scrims, practice and PUGs:** MatchZy. Free, with a practice mode.
- **A small cup run by one technical admin:** MatchZy works; SwissBot saves the manual steps.
- **A whole platform you host yourself:** 5Stack or Auto Tournament.
- **A league, a LAN or any event with a schedule, several servers and an audience:** SwissBot. The price per map is less than one admin hour.

Longer versions: [eBot alternative](https://swissbot.eu/guides/ebot-alternative/) and [MatchZy, Get5 or SwissBot](https://swissbot.eu/guides/matchzy-get5-alternative/).
