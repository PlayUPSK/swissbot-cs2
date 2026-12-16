# Configs

## tournament.cfg

A complete CS2 tournament config: MR12, MR3 overtime, round clock and economy, team damage, tactical and technical timeouts, votes, knife-round resets and GOTV. Every variable exists in CS2. The full explanation, with the value Valve's competitive mode uses next to each setting, is in the [server config guide](https://swissbot.eu/guides/cs2-tournament-server-config/).

### Load it

Put the file in `game/csgo/cfg` on the server and run it from the console or over RCON. Leave out the `.cfg` ending.

```
rcon_password your-rcon-password
rcon exec tournament
```

Then print a few values to check them, for example `mp_freezetime` on its own.

### Make it survive a map change

A competitive mode server runs Valve's `gamemode_competitive.cfg` on every map load, and that file overwrites the values it contains. Either run `exec tournament` again after each map loads, or put the settings in `gamemode_competitive_server.cfg`, which runs after the game mode file when `game_type` is 0 and `game_mode` is 1. Change the map and read a value back to confirm.

### Before you use it

- Freeze time (15 or 20), overtime money (10000 or 12500) and timeout counts differ between rulebooks. Use yours.
- Run the config again after a knife round, or the match starts without a bomb and pistols.
- Keep `sv_allow_votes 1`. Players call tactical timeouts through the vote menu.

With SwissBot you do not load this file by hand: the match preset applies the rules on every map.
