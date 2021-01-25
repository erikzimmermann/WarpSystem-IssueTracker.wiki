# Meaning of "_Destinations_"
A "_Destination_" will be used for linking features to a specific position on your network. 
***
# Purpose of GlobalWarps
GlobalWarps work a little bit different as [SimpleWarps](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/SimpleWarps). Instead of working locally on only one Spigot/Paper server they work on your whole BungeeCord or Velocity network. They will be synchronized on every Spigot/Paper server to provide proxy wide teleportations.

# Command usage
###### Permissions can be found »[here](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation)«.
  
_Modify_ - **/gwarps create:** Create new GlobalWarps on your position  
_Modify_ - **/gwarps delte:** Delete existing GlobalWarps  
_Modify_ - **/gwarps list:** List all GlobalWarps  
  
_Use_ - **/gwarp \<warp\> [player]:** Warp to a specific GlobalWarps



# Server placeholders
Using the [Server](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Server-(require-BungeeCord)) or GlobalWarp destination provides certain server information placeholders. All placeholders can be used for linked features like WarpSigns or portals wherever you can customize text. 
* `.p.` - Current amount of players
* `.mp.` - Max amount of players
* `.ci.` - Count info, defined in Config.yml
* `.m.` - Message of the day
* `.s.` - Status: Whether the server is online or offline, defined in Config.yml