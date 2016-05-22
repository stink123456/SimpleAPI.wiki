For HubServers to discover their Game type's GameServers, GameServers publish their status on a game specific channel.

For the Exorath Hubs to discover HubServers, HubServers publish their status on a channel.
## Game Discovery message
* Message published on channel: _gameservers.%bungee_id%_ 
* Message:
```json
{  
   "expire": 60,
   "gameserver":{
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
}
```
## Hub Discovery message
* Message published on channel: _hubservers.%game_id%_ 
* Message:
```json
{  
   "expire": 60,
   "hubserver":{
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
}
```