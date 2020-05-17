# Meaning of "_Destinations_"
A "_Destination_" will be used for linking features to a specific position on your network. 
***
# Purpose of SimpleWarps
SimpleWarps will be used to define warp position on your Spigot/Paper server. They **won't** be accessible from other Spigot/Paper servers.
They're quite easy to use, just take a look at the commands below.

# Command usage
###### Permissions can be found »[here](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation)«.
  
_Modify_ - **/setwarp:** Create or overwrite existing SimpleWarps  
_Modify_ - **/delwarp:** Delete existing SimpleWarps  
_Modify_ - **/editwarp:** Edit permission or costs of a SimpleWarp  
  
_Use_ - **/warp \<warp\> [player]:** Warp to a specific SimpleWarp

# Standard permissions
###### Names containing spaces (" ") will be modified with underlines ("_"). So the permission of the warp "test test" will be "Test_test".
  * **Standard creation permission**: `WarpSystem.SimpleWarp.<warp>` (**disabled by default** > Config.yml > `SimpleWarps`)
  * **Overwriting permissions**: `WarpSystem.SimpleWarp.<warp>` (**disabled by default** > Config.yml > `SimpleWarps`)  
_If enabled, every SimpleWarp get the permission `WarpSystem.SimpleWarp.<warp>` regardless whether a warp already has a permission or not. This permission is only temporarily and does not overwrite the old permission in storage. After disabling this permission, all old permission will be used._