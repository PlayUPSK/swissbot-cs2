# Match day with SwissBot

What SwissBot does before and during a match when something is missing, late or broken. It watches and tells you. Pausing, replaying a round, giving a map away or moving a match is always an admin's decision.

Everything on this page works over RCON, without a plugin on your servers, and is part of public access.

| Situation | What SwissBot does | What you decide |
|---|---|---|
| [A server may not be ready](#check-a-server-before-the-match) | Tests the connection, RCON password and logs | What to fix |
| [The planned time is near](#start-matches-automatically) | Starts the match by itself | Whether a season uses it |
| [A team is not complete](#late-teams) | Runs a clock and names the missing players | More time, or the map goes to the other team |
| [A player drops](#dropped-players) | Shows when, why, and whether there was damage | Pause, restart the round, or play on |
| [A player needs an admin](#player-requests) | Keeps the request open until somebody takes it | Who takes it |
| [The game server goes down](#when-a-game-server-goes-down) | Raises an alarm and keeps the way back ready | Same server or another one |
| [Nobody is watching the panel](#alarms-for-your-staff) | Sends alarms to Discord, Telegram or your own address | Who gets them |

## Check a server before the match

On the **Servers** page, press **Check server** next to a server. After about 15 seconds you see:

- **Connection:** whether SwissBot reaches the server.
- **RCON password:** whether it is right.
- **Logs:** whether the server's log arrives. Without it SwissBot cannot follow a match.
- **SwissBot plugin:** only for Enterprise partners who use it. "Not installed" is fine, matches work without it.

Each problem comes with a hint on how to fix it. If a match is running on the server, the log test is left out, so the check does not disturb it.

## Start matches automatically

Switch on **Start matches by themselves** on the **Settings** tab of a season, and choose how many minutes before the planned time, from 5 to 60. The server is then ready when the players join, and they only type `!ready`.

- It is off until you switch it on, and it counts for matches with a planned time.
- SwissBot checks the server first. If something is missing, such as the maps or a free server, the match page says what, and SwissBot keeps trying.
- A match that you stop stays stopped.

## Late teams

Switch on **Run a clock for late teams** in the same place, and choose 5 to 60 minutes after the planned time.

While a team has fewer than five players on the server, the match page and the game chat show who is missing. The chat repeats it 10, 5 and 1 minute before the time is up. If the roster has substitutes, the chat gives only the number of players.

When the time is up, give the teams five more minutes or give the map to the team that is there. SwissBot never forfeits a map by itself.

## Dropped players

When a player leaves a running map, the match page shows:

- who left, in which round and how far into it,
- whether they lost the connection, left or were kicked,
- whether there was damage before or after the drop,
- how long they have been away, and when they are back.

Next to it are a technical pause and **Restart round**. Restarting loads the backup of that round and leaves the match paused. The button is there until the next round starts. Your rulebook decides which one is right.

## Player requests

A player types `.request` and a message in the game chat, for example `.request our 5th has no sound`. The request stays open on the match page and on the dashboard until an admin presses **I'm on it**. The player then reads in the game chat that an admin is on it, and the other admins see who took it.

Requests can also go to a Discord or Telegram channel of your staff.

## When a game server goes down

SwissBot notices after about half a minute and raises an alarm.

- **The server only lost its connection:** the match goes on by itself.
- **The server restarted:** press **Bring the match back here**, wait for the players, and load the last saved round. The match stays paused until you continue it.
- **The server does not come back:** use **Move server** to play on another one.

CS2 keeps round backups on the disk of the game server. To go on from the last round on *another* server, copy the backup file from the old server into `game/csgo` on the new one. Without the file the map starts from the beginning.

## Alarms for your staff

On the **Integrations** tab of a season, add a webhook for Discord, Telegram or your own address (JSON), and choose **All alarms** or only the ones you want.

| Alarm | When it is sent |
|---|---|
| Match cannot start by itself | Automatic start is on, but something is in the way |
| Team is late | The clock for late teams ran out |
| Player dropped | A player left a running map |
| Game server down | The server of a running match does not answer |
| Game servers miss a CS2 update | Players with the new version cannot join these servers |

- **All match events** does not include alarms, so a public results channel stays free of them.
- Alarms are sent at once, even if the webhook has a delay for the stream.
- A server without the plugin reports its CS2 version only when you check it. Press **Check server** after a Valve update. SwissBot does not update or restart your servers.

## More

- [Late teams, alarms and server rescue](https://swissbot.eu/docs/late-teams-and-alarms/), step by step
- [Set up a season](https://swissbot.eu/docs/set-up-a-season/), with automatic start
- [CS2 match admin commands](https://swissbot.eu/guides/cs2-match-admin-commands/), if you run matches by hand
