# Setup issues?
Please check following list before contacting me:
* Did you add all permissions on your **spigot** (fork) **server**?
* Are all permissions **added correctly** (spelling mistakes, context mistakes, group mistakes)?
* Use only **lower case** permissions. Some systems cannot handle upper case permissions.
* Did you add all needed [`additional permissions`](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#additional-needed-permission-)?

# Permission hint
All **permissions are disabled** be _default_ if the plugin has to create a new Config.yml file. This means, that every _**use**_ permission will be nulled and every user can use them (**except:** _Tp, TpToggle, TpAll, TpaAll_).  
Permissions can be **enabled** in the _Config.yml_.  

Options like _max player warps_ will be configured in the _PlayerWarpConfig.yml_ then.

# Bypass permissions
* **Teleport costs**: `warpsystem.bypass.teleport.costs`  
* **Teleport delay**: `warpsystem.bypass.teleport.delay`  

# Syntax
Every feature has its own _**use**_ and _**modify**_ permission to provide **100% customization**. All permissions are choosen in the same syntax.

* _**Use**_ permission: `warpsystem.use.<feature>`
* _**Modify**_ permission: `warpsystem.modify.<feature>`
***
# All features
| Feature               | Use                                      | Modify                              | Contains additional permissions? |
|-----------------------|------------------------------------------|-------------------------------------|----------------------------------|
| **WarpGUI**           | warpsystem.use.warpgui                   | warpsystem.modify.warpgui           | [Yes](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#optional-permissions)                              |
| **WarpSigns**         | warpsystem.use.warpsigns                 | warpsystem.modify.warpsigns         |                                  |
| **Portals**           | warpsystem.use.portals                   | warpsystem.modify.portals           |                                  |
| **Spawn**             | warpsystem.use.spawn                     | warpsystem.modify.spawn             |                                  |
| **PlayerWarps**       | warpsystem.use.playerwarps               | warpsystem.modify.playerwarps       | [Yes](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#additional-needed-permission)                                  |
| **RandomTeleporters** | warpsystem.use.randomteleporters         | warpsystem.modify.randomteleporters | [Yes](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#additional-needed-permission)                              |
|                       |                                          |                                     |                                  |
| **SimpleWarps**       | warpsystem.use.simplewarps               | warpsystem.modify.simplewarps       | [Yes](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#optional-permissions)                              |
| **GlobalWarps**       | warpsystem.use.globalwarps               | warpsystem.modify.globalwarps       | [Yes](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#optional-permissions)                              |
|                       |                                          |                                     |                                  |
| **Tp, TpHere**        | warpsystem.use.teleportcommand.tp        |                                     |                                  |
| **TpAll**             | warpsystem.use.teleportcommand.tpall     |                                     |                                  |
| **TpToggle**          | warpsystem.use.teleportcommand.tptoggle  |                                     |                                  |
| **Back**              | warpsystem.use.teleportcommand.back      |                                     | [Yes](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#optional-permissions)                              |
| **TpaAll**            | warpsystem.use.teleportcommand.tpaall    |                                     |                                  |
| **Tpa**               | warpsystem.use.teleportcommand.tpa       |                                     |                                  |
| **TpaHere**           | warpsystem.use.teleportcommand.tpahere   |                                     |                                  |
| **TpAccept**          | warpsystem.use.teleportcommand.tpaccept  |                                     |                                  |
| **TpDeny**            | warpsystem.use.teleportcommand.tpdeny    |                                     |                                  |
| **TpaToggle**         | warpsystem.use.teleportcommand.tpatoggle |                                     |                                  |
|                       |                                          |                                     |                                  |
| **Update notifier**   | warpsystem.notifier                      |                                     |                                  |
## Additional needed permission
* PlayerWarps
  * Max amount: `warpsystem.playerwarps.n` (n is **any** natural number)
* RandomTeleporters
  * Free teleports: `warpsystem.randomteleporters.free.n` (n is **any** natural number)
  * Max teleports: `warpsystem.randomteleporters.max.n` (n is **any** natural number)
***
## Optional permissions
* WarpGUI
  * Let you open the GUI for other players: `warpsystem.warpgui.other`
* SimpleWarps [(Standard permissions)](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/SimpleWarps#standard-permissions)
  * Teleport other: `warpsystem.simplewarp.directteleport`
* GlobalWarps
  * Teleport other: `warpsystem.globalwarp.directteleport`
* Back
  * Recognize deaths: `warpsystem.use.teleportcommand.back.deaths`
* RandomTeleports
  * Multiple world selection: `warpsystem.randomteleporters.selection`
  * Select additional player: `warpsystem.randomteleporters.selection.other`