# General
1. Download the latest version of the [free](https://www.spigotmc.org/resources/warps-portals-and-more-warp-teleport-system-1-8-1-15.29595/)/[premium](https://www.spigotmc.org/resources/premium-warps-portals-and-more-warp-teleport-system-1-8-1-15.66035/) version
2. Place the downloaded jar into the "_plugins_" folder
3. If you want all **proxy features**, then you have to place it into the "_plugins_" folder of your BungeeCord or Velocity as well
4. Restart **all servers** where you installed the WarpSystem

##### Requirements:
* You need a spigot server (or a spigot fork) to get my plugin to work

# Redis
If you run a network with multiple proxies you will need a Redis server to connect your proxies for information exchange. The WarpSystem also benefits from it. You will be able to teleport players and your players will be able to use all /tpa commands across all proxies that are connected to your Redis server. 

1. Install [Trevor](https://github.com/schematico/trevor) or [RedisBungee](https://github.com/minecrafter/RedisBungee) on your proxy
2. Configure it for your Redis server
3. Done

**[Trevor](https://github.com/schematico/trevor)**: BungeeCord + Velocity  
**[RedisBungee](https://github.com/minecrafter/RedisBungee)**: BungeeCord

# Geyser & Floodgate
BungeeCord and Velocity seem to be unable to ping servers that use Geyser and Floodgate. Therefore, servers appear to be offline. If you encounter this issue, please go into the Config.yml file of WarpSystem on your BungeeCord/Velocity server and disable the option `IgnorePingErrors`.