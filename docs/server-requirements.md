# Server requirements

SwissBot runs matches on your own CS2 dedicated servers. It does not host game servers. Nothing is installed on the server, not even a plugin: SwissBot works through RCON and the server log.

## Checklist

- **A CS2 dedicated server** you control, rented or your own hardware, online or at a LAN.
- **An RCON password** set on the server (`rcon_password`). You enter it in the SwissBot panel together with the server address.
- **RCON reachable by SwissBot.** For an online server, the game port has to accept RCON connections, as it does on most rented servers. LAN servers need no tunnels or special network setup.
- **Outbound HTTP logging allowed.** SwissBot reads the match from the server's HTTP log stream. It adds its own log address over RCON when a match starts and removes it when the match ends. Log addresses you set yourself are left alone.
- **A working `server.cfg`.** When a match ends, SwissBot runs `exec server.cfg` to return the server to your defaults. Keep anything you want between matches in that file.

## Check a server

Press **Check server** next to the server in the panel. It tests the connection, the RCON password and the log in about 15 seconds and tells you what to fix. Do it before the event and after every CS2 update. [More about match day](match-day.md)

## What SwissBot changes on a server during a match

- The match rules from your match preset, applied on every map, so you do not load a tournament config by hand.
- Logging settings needed to follow the match.
- Team names, server password and round backups for that match.

When the match is over, the server goes back to your `server.cfg`.

## Optional: the Enterprise server plugin

Matches run in full without it. Enterprise partners can add the SwissBot server plugin to get more inside the game: team logos as avatars, roster names, players placed on the right side, only the rosters let in, demo upload, and network data (server frame time, tick rate and each player's ping). It is one file and needs neither Metamod nor CounterStrikeSharp.

## Not sure your server qualifies?

Add it in the panel and press **Check server**, or write to info@playup.sk with your host and setup.
