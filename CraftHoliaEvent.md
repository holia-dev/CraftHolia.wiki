## What is CraftHoliaEvent ?

CraftHoliaEvent is a CraftHolia plugin to make Events on your server ! (CraftHoliaEvent is include on CraftHolia)

## How to config CraftHoliaEvent ?

Here is the base config.yml : 

```yml
# Config file for CraftHolia
# 
# If you need help, go to https://github.com/holia-dev/CraftHolia
config:
  join_message: '&2%player% as join the server!'
  quit_message: '&2%player% as left the server!'
event:
  enable: false
  prefix: '&f[&bEvent&f]'
  message: A New event as launch!
  prefix_cmd: Type
  suffix_cmd: To join this event!
spawn:
  enable: true
```

And, here is the base eventlist.yml : 

```yml
# Event list for CraftHoliaEvent
# 
# If you need help, go to https://github.com/holia-dev/CraftHolia
pvp:
  location:
    X: '12'
    Y: '34'
    Z: '56'
    changeWorld:
      enable: false
      worldName: world
```

Ok, so, first active CraftHoliaEvent on config.yml

```yml
# Config file for CraftHolia
# 
# If you need help, go to https://github.com/holia-dev/CraftHolia
config:
  join_message: '&2%player% as join the server!'
  quit_message: '&2%player% as left the server!'
event:
  enable: true
  prefix: '&f[&bEvent&f]'
  message: A New event as launch!
  prefix_cmd: Type
  suffix_cmd: To join this event!
...
```

And go to eventlist.yml

In eventlist.yml you have all events on the server, when you use CraftHoliaEvent for the first time you have a example event named "pvp"

```yml
pvp:
  location:
    X: '12'
    Y: '34'
    Z: '56'
    changeWorld:
      enable: false
      worldName: world
```

- pvp : Name of event
- pvp.location : Location info of Event
- pvp.location.X : X Location
- pvp.location.Y : Y Location
- pvp.location.Z : Z Location
- pvp.location.changeWorld : If the Location is in another world
- pvp.location.changeWorld.enable : If changeWorld is enable.
- pvp.location.changeWorld.worldName : Name of the another world

Here is a another event I made 👍 

```yml
end:
  location:
    X: '100'
    Y: '100'
    Z: '100'
    changeWorld:
      enable: true
      worldName: world_the_end
```

#### WARNING ! 
#### TO USE CHANGEWORLD, YOU MUST HAVE MULTIVERSE CORE ON YOUR SERVER !