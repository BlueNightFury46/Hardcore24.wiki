# Hardcore24  
Hardcore24 is a multi-world compatible hardcore plugin made by BlueNightFury46 (me) with a bunch of fun features such as custom unban times, tab display names and a the Blood-Moon feature!


## Blood Moons...
![This image shows a screenshot of a Minecraft player looking at a zombie in full Netherite armour with the text "Blood-Moon", "Mobs you find will be stronger" across the middle of the screen](https://bluenightfury46.dev/papermc/Blood_moon1.png)

Every full Moon there is a 1/4, or so chance that a Blood Moon will occur, as a result all Skeletons and Zombies will gain Netherite armour for the duration of the Blood Moon (which can be set using the config option ```blood-moon-duration```). 

*Please note that for a Blood-Moon to occur you need to set the ```do-blood-moon``` config option in Hardcore24's config.yml to true*


## Commands:



### /hardcore remove &lt;player> &lt;time>
> - *Used to "Revive" a dead player, mainly for moderation and requires the permission hardcore.commands and works  on offline players. The &## Commands:



### /hardcore remove &lt;player> &lt;time>
> - *Used to "Revive" a dead player, mainly for moderation and requires the permission hardcore.commands and works  on offline players. The &lt;time> section is optional but specifies a custom unban time; if this section is left empty it will revert to the specified default ban time*

### /hardcore add &lt;player>
> - *Used to lock out a player for 24 hours and requires the permission Hardcore.commands and works on offline players* <br>
> Note: Requires the player to rejoin the game to take effect

### /hardcore log &lt;player>
> - *Used to print the previous player log and displays info like who killed them
    (if a player did), their death message and the time they died. Requires Hardcore.commands and does **NOT**    
    count any sequential deaths until after the 24 hours have finished. Can also be used to check for the last Blood-Moon and works on offline players*

### /hardcore ping &lt;player>
> - *Test command that returns the ping of a specified player*

### /hardcore add &lt;player>
> - *Used to lock out a player for 24 hours and requires the permission Hardcore.commands and works on offline players* <br>
> Note: Requires the player to rejoin the game to take effect

/hardcore log &lt;player>
> - *Used to print the previous player log and displays info like who killed them
    (if a player did), their death message and the time they died. Requires Hardcore.commands and does **NOT**    
    count any sequential deaths until after the 24 hours have finished. Can also be used to check for the last Blood-Moon and works on offline players*

/hardcore ping &lt;player>
> - *Test command that returns the ping of a specified player*

## config.yml
```respawn-location:
  x: 0.0
  y: 0.0
  z: 0.0
  world: world
# The world they get sent to after respawning
#
hardcore-world:
  hardcore-normal: 'hardcore'
  hardcore-nether: hardcore_nether
  hardcore-end: hardcore_end
# Configure the hardcore worlds
# Note: If you don't have a nether and end world then rename them to a world that doesn't exist
hardcore-config:
  server-timezone: 'GMT'
  harder-mobs: false
  do-blood-moon: true
  blood-moon-duration: 2.0
  # in hrs (above)
  death-ban-time: 24.0
  can't-place-shulker-during-damage: false
  # ^ above is the time you want to ban the player for in hours ^
  allow-instant-respawn: true
  # Recommended, turns on instant respawn for the hardcore worlds, which skips the respawn screen.
  death-ban-exclude-ops: true
  # If true operators will be excluded from the death ban
hardcore-message-config:
  blood-moon-message: '§4As the blood moon rises the countless monsters band together, you encounter mobs with stronger gear...§4'
  blood-moon-title-message: '§cThe Blood Moon Rises Once Again!§c'
  blood-moon-subtitle-message: '§4Mobs you find will have stronger armour§4'
  ```
  
  ### Contact me!
  > If you wish to contact me for either a bug report, or feature request; you can do so via my website [BlueNightFury46.dev](https://BlueNightFury46.dev), or via my email [hardcore24@bluenightfury46.dev](mailto:hardcore24@bluenightfury46.dev)