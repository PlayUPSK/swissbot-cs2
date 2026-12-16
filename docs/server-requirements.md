# Server requirements

SwissBot runs matches on your own CS2 dedicated servers. It does not host game servers. Public access needs nothing installed on the server: SwissBot works through RCON.

## Checklist

- **A CS2 dedicated server** you control, rented or your own hardware, online or at a LAN.
- **An RCON password** set on the server (`rcon_password`). You enter it in the SwissBot panel together with the server address.
- **RCON reachable by SwissBot.** For an online server, the game port has to accept RCON connections, as it does on most rented servers. LAN servers need no tunnels or special network setup.
- **Outbound HTTP logging allowed.** SwissBot reads the match from the server's HTTP log stream. It adds its own log address over RCON when a match starts and removes it when the match ends. Log addresses you set yourself are left alone.
- **A working `server.cfg`.** When a match ends, SwissBot runs `exec server.cfg` to return the server to your defaults. Keep anything you want between matches in that file.

## What SwissBot changes on a server during a match

- The match rules from your match preset, applied on every map, so you do not load a tournament config by hand.
- Logging settings needed to follow the match.
- Team names, server password and round backups for that match.

When the match is over, the server goes back to your `server.cfg`.

## Enterprise: the SwissBot server plugin

Enterprise partners can install the SwissBot server plugin. It adds demo upload, in-game roster enforcement, team avatars and network monitoring (server frame time, tick rate and each player's ping). Public access does not use the plugin.

## Not sure your server qualifies?

Write to info@playup.sk with your host and setup.
