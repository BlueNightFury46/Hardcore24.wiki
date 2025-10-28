# Hardcore24  
Hardcore24 is a multi-world compatible hardcore plugin made by BlueNightFury46 (me) with a bunch of fun features such as custom unban times, tab display names and a the Blood-Moon feature!

## Quick links:
[Blood Moons](#blood-moons)<br>
[Commands](#commands)<br>
[Raw config.yml](#raw-configyml)<br>
[config.yml](#configyml-quick-links)<br>


## Blood Moons...
![This image shows a screenshot of a Minecraft player looking at a zombie in full Netherite armour with the text "Blood-Moon", "Mobs you find will be stronger" across the middle of the screen](https://bluenightfury46.dev/papermc/Blood_moon1.png)

Every full Moon there is a 1/3, or so chance that a Blood Moon will occur, as a result all Skeletons and Zombies will gain Netherite armour for the duration of the Blood Moon (which can be set using the config option ```blood-moon-duration```). 

*Please note that for a Blood-Moon to occur you need to set the ```do-blood-moon``` config option in Hardcore24's config.yml to true*<br>

### I want to manually trigger a Blood-Moon, how do I do that?
> *Currently there is no inbuilt command to trigger a Blood-Moon, although if you wish to test it you can do /time set midnight, wait for a mob to spawn, then set it back to day, wait for another mob to spawn and continue to cycle through this until one appears*

## Ender chest warning!<br>
> Hardcore24 will empty the contents of dead players Ender chests on to the ground and add them to their player drops!<br><br>


## Commands:

<br>

### /hardcore remove &lt;player> &lt;time>
> - *Used to "Revive" a dead player, mainly for moderation and requires the permission hardcore.commands and works  on offline players. The &lt;time> section is optional but specifies a custom unban time; if this section is left empty it will revert to the specified default ban time*

### /hardcore add &lt;player>
> - *Used to lock out a player for 24 hours and requires the permission Hardcore.commands and works on offline players* <br>
> Note: Requires the player to rejoin the game to take effect

### /hardcore log &lt;player>
> - *Used to print the previous player log and displays info like who killed them
    (if a player did), their death message and the time they died. Requires Hardcore.commands and does **NOT**    
    count any sequential deaths until after the 24 hours have finished. Can also be used to check for the last Blood-Moon and works on offline players*
![This image an example of what the log feature looks like, it has data about the player's death location, time of death, date of death and way of death](https://bluenightfury46.dev/papermc/log_example.png)

### /hardcore ping &lt;player>
> - *Test command that returns the ping of a specified player*

<br><br>

## raw config.yml
```

respawn-location:
  x: 0.0
  y: 0.0
  z: 0.0
  world: 'world'
# The world they get sent to after respawning
#
hardcore-world:
  hardcore-normal: 'hardcore'
  hardcore-nether: 'hardcore_nether'
  hardcore-end: 'hardcore_end'
# Configure the hardcore worlds
# Note: If you don't have a nether and end world then rename them to a world that doesn't exist
hardcore-config:
  server-timezone: 'GMT'
  harder-mobs: false
  do-blood-moon: false
  # ^ Enables the optional Blood-Moon feature. The Blood Moon spawns full Netherite mobs every couple full Moons for a specified time.
  blood-moon-duration: 2.0
  # in hrs (above)
  death-ban-time: 24.0
  # in hours, above ^
  allow-instant-respawn: true
  # Recommended, turns on instant respawn for the hardcore worlds, which skips the respawn screen.
  can't-place-shulker-during-damage: false
  # Warning! The above feature is experimental and may cause issues
  death-ban-exclude-ops: true
  # If true operators will be excluded from the death ban
hardcore-message-config:
  blood-moon-message: '§4As the blood moon rises the countless monsters band together, you encounter mobs with stronger gear...§4'
  blood-moon-title-message: '§cThe Blood Moon Rises Once Again!§c'
  blood-moon-subtitle-message: '§4Mobs you find will have stronger armour§4'
  ```
<br><br>
## Config.yml quick links
 [Respawn location](#respawn-location)<br>
 [Hardcore worlds](#hardcore-worlds)<br>
 [Hardcore general config](#hardcore-config)<br>
 [Hardcore message config](#hardcore-message-config)<br>


## respawn-location
> This is the data for the world dead players get sent back to<br>

#### respawn-location.world
> The world you want dead players to get teleported back to

#### respawn-location.x
> The x coordinate of the world you want dead players to get teleported back to

#### respawn-location.y
> The y coordinate of the world you want dead players to get teleported back to

#### respawn-location.z
> The z coordinate of the world you want dead players to get teleported back to<br><br>

## hardcore-worlds
> This is the data for which worlds to use as hardcore <br>
#### hardcore-worlds.hardcore-normal
> The name of the overworld for your hardcore server

#### hardcore-worlds.hardcore-nether
> The name of the nether world for your hardcore server

#### hardcore-worlds.hardcore-end
> The name of the end world for your hardcore server<br><br>

## hardcore-config<br>
> This section contains the general config options for the plugin<br>
#### hardcore-config.server-timezone<br>
> This sets the server timezone displayed when the players unban time gets displayed, there is an example below.
![This image shows a screenshot of a the Minecraft chat, with the golden text, it says the following: "You died in hardcore! Don't worry, you can join again on the 29th of August at 19:17 (GMT)](https://bluenightfury46.dev/papermc/gmt_example.png)<br><br>

#### hardcore-config.harder-mobs<br>
> This enables the harder mobs feature, which gives all Skeletons and Zombies 3 pieces of Iron armour and 1 piece of Diamond armour every full Moon for the duration of the night<br>

#### hardcore-config.do-blood-moon<br>
> This enables the Blood Moon feature, as described above<br>

#### hardcore-config.blood-moon-duration<br>
> This sets the duration of the Blood Moon, it uses hours, so a value of 0.5 is half an hour.<br>

#### hardcore-config.death-ban-time<br>
> This sets the default time period that a player gets banned for on death<br>

#### hardcore-config.allow-instant-respawn<br>
> This allows Hardcore24 to turn instant respawn on in the worlds set as hardcore, we highly recommend this to be turned on, since it skips the respawn screen<br>

#### hardcore-config.can't-place-shulker-during-damage<br>
> Warning! This feature is experimental and may cause issues, it stops players from placing Shulker boxes, or opening chests for a couple of seconds.<br>

#### hardcore-config.death-ban-exclude-ops<br>
> This setting excludes operators from the death ban<br>

## hardcore-message-config<br>
> This is the config for all of the texts for the plugin<br><br>

#### hardcore-message-config.blood-moon-message<br>
> This sets the message sent in chat to all players when a Blood moon starts<br>

#### hardcore-message-config.blood-moon-title-message<br>
> This sets the title shown to the player when a Blood moon starts<br>

#### hardcore-message-config.blood-moon-subtitle-message<br>
> This sets the subsitle shown to the player when a Blood moon starts







<br><br>
  
  ### Contact me!
  > If you wish to contact me for either a bug report, or feature request; you can do so via my website [BlueNightFury46.dev](https://BlueNightFury46.dev), or via my email [hardcore24@bluenightfury46.dev](mailto:hardcore24@bluenightfury46.dev)