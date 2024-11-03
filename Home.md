**Be sure to pay attention to the Json format, the wrong format will not start.**

## Player Group
```
//Group files should be located under “PlayerGroup”.
//The name of the file is arbitrary, ending with “.json”

group_a**.json**

//The content supports player name, UUID, group
//Needs to be case sensitive
[//Note the symbols here
    "Test"//Name
    "U-U-I-D"//UUID
    "groupb.json"//Other groups
]
```

## blacklist.json
```
{
  "enable": true,
  "allowedMode": false,//When True, only players in the List are allowed to join the server.
  "msg": "blacklist.deny",//Blocking messages displayed at login
  "list": []//Supports player name, player UUID, player group, case sensitive
}
```
## entity.json
```
{
  "enable": true,
  "clearMob": true,
  "clearAnimal": true,
  "clearPet": false,
  "clearNpc": false,
  "clearXp": false,
  "safeEntityItem": true,
  "allEntityLimit": 350,
  "defaultEntityLimit": 50,
  "stopSpawn": true,
  "entityLimit": {
    "minecraft:bee": 50
  },
  "autoClearTime": 300,
  "safeDistance": 70,//If there is a player within this distance, it will not be cleared
  "clearName": false,//Cleaning up creatures with customized names (nametags)
  "LimitClearMsg": "clear.entity.limit",
  "msg": {
    "0": "clear.entity.done",
    "1": "clear.normal.1",
    "2": "clear.normal.2",
    "3": "clear.normal.3",
    "4": "clear.normal.4",
    "5": "clear.normal.5",
    "6": "clear.normal.6",
    "7": "clear.normal.7",
    "8": "clear.normal.8",
    "9": "clear.normal.9",
    "10": "clear.normal.10",
    "30": "clear.normal.30",
    "60": "clear.normal.60"
  },
  "blackList": [
    "minecraft:slime"
  ],
  "whiteList": [
    "minecraft:chicken"
  ]
}
```
## item.json
```
{
  "enable": true,
  "autoClearTime": 300,
  "safeDistance": 90,//If there is a player within this distance, it will not be cleared
  "clearName": false,
  "trash": true,//When enabled, it will store cleaned items into a virtual container that can be opened with the command
  "clearTrash": false,//Empty trash cans at each cleanup
  "msg": {
    "0": "clear.item.done",
    "1": "clear.normal.1",
    "2": "clear.normal.2",
    "3": "clear.normal.3",
    "4": "clear.normal.4",
    "5": "clear.normal.5",
    "6": "clear.normal.6",
    "7": "clear.normal.7",
    "8": "clear.normal.8",
    "9": "clear.normal.9",
    "10": "clear.normal.10",
    "30": "clear.normal.30",
    "60": "clear.normal.60"
  },
  "blackList": [],
  "whiteList": []
}
```
## FirstJoin.json
```
//A message sent when a player joins the server for the first time, generally only once
{
  "enable": true,
  "msg": "This is First Join Message!"
}
```
## EveryDayJoin.json
```
//Players are sent once a day when they first join
{
  "enable": true,
  "msg": "This is Every Day Join Message!"
}
```
## EveryJoin.json
```
//Players are sent one time per join
{
  "enable": true,
  "msg": "This is Every Join Message!"
}
```