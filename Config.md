# How to config CraftHolia ?

Here is a the base config.yml : 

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

In the `config` part, we have line : 
- join_message : Message sent when a player join the server.
- quit_message : Message sent when a player left the server. 

Here is a my own custom `config` part : 

```yml
# Config file for CraftHolia
# 
# If you need help, go to https://github.com/holia-dev/CraftHolia
config:
  join_message: '&8[&f%player%&8] &2+'
  quit_message: '&8[&f%player%&8] &3-'
...
```

Helpful link 👍 
- https://minecraft.tools/fr/color-code.php

If you want to know How to config Event or Spawn, go to other Wiki Page with this subject !