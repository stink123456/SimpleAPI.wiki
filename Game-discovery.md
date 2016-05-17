Game servers will broadcast their status on the game's Redis channel. This way hub servers can discover them and send players to them.
Game hub servers will broadcast their status on a shared channel. This way the Exorath hub server can discover these game hubs and send players to them.
## Game Discovery message
The message is posted on a channel with the name of the _<game_id>_ provided by the GameHubProvider.
The key is _gameservers.<bungee_id>_ and the value is as followed:
```json
{"bungee": "<Bungeecord name>",
 "joinable": <joinable>,
 "playable": <playable>,
 "maxplayers": <maximum amount of players>,
 "players":[
   <array of all players according to SerializedPlayerImpl>
 ],
 "extra":[
   <extralore>
 ]
```