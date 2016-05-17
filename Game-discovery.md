Game servers will broadcast their status on the game's Redis channel. This way hub servers can discover them and send players to them.
Game hub servers will broadcast their status on a shared channel. This way the Exorath hub server can discover these game hubs and send players to them.
## Game Discovery message
The message is posted on a channel with the name of the _<game_id>_ provided by the GameHubProvider.
The key is _gameservers.<bungee_id>_ and an example of the value is provided here:
```json
{  
   "bungee":"spigot_1",
   "joinable":true,
   "playable":true,
   "maxplayers":12,
   "players":[  
      {  
         "name":"toonsev",
         "uuid":"6ba514c4-d6b0-418f-9c76-6bb5da4bc623"
      },
      {  
         "name":"Notch",
         "uuid":"c8547db1-0d99-45b0-b9d1-14be0711a8a3"
      }
   ],
   "extra":[  
      "Map: Snowdown Showdown",
      "",
      "VIP DOUBLE XP ENABLED!"
   ]
}
```
## Hub Discovery message
The message is posted on a channel with the name __hubs__.
The key is _hubservers.<game_id>_ and an example of the value is provided here:
```json
{  
   "bungee":"spigot_2",
   "joinable":true,
   "maxplayers":90,
   "players":[  
      {  
         "name":"toonsev",
         "uuid":"6ba514c4-d6b0-418f-9c76-6bb5da4bc623"
      },
      {  
         "name":"Notch",
         "uuid":"c8547db1-0d99-45b0-b9d1-14be0711a8a3"
      }
   ],
   "extra":[  
      "NEW UPDATE",
      "VIP DOUBLE XP ENABLED!"
   ]
}
```