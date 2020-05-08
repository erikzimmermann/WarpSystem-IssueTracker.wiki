# Syntax
Every feature has its own _use_ and _modify_ permission to provide **100% customization**. All permissions are choosen in the same syntax.

* use permission: `WarpSystem.Use.<feature>`
* modify permission: `WarpSystem.Modify.<feature>`
***
# All features
**Every entry** can be inserted in both permission types (e.g. `WarpSystem.Use.WarpGUI` and `WarpSystem.Modify.WarpGUI`):
* `WarpGUI`**
* `WarpSigns`
* `Portals`
* `Shortcuts`
* `Spawn`
* `PlayerWarps`*
* `SimpleWarps`**
* `GlobalWarps`
* `TeleportCommand`*** (use permission only; e.g. `WarpSystem.Use.TeleportCommand.<SubCommand>`)
  * `Tp`*** (will be used for TpHere access too)
  * `TpAll`***
  * `TpToggle`***
  * `Back`
  * `Tpa`***
  * `TpaHere`***
  * `TpaToggle`***
* `RandomTeleports`*
* `Notify` (Update notifier)

**\* Needs additional permissions (see below)**  
**\*\* Provides optional additional permissions (see below)**  
**\*\*\* If you've installed the WarpSystem.jar on your BungeeCord too, then you have to allocate "_this_" permission *on your BungeeCord***  
***
## Additional needed permission
* PlayerWarps
  * Max amount: `WarpSystem.PlayerWarps.n` (n is **any** natural number)
* RandomTeleports
  * Max teleports: `WarpSystem.RandomTeleporters.Max.n` (n is **any** natural number)
  * Free teleports: `WarpSystem.RandomTeleporters.Free.n` (n is **any** natural number)
***
## Optional permissions
* WarpGUI
  * Let you open the GUI for other players: `WarpSystem.WarpGUI.Other`
* SimpleWarps
  * Teleport other: `WarpSystem.SimpleWarp.DirectTeleport`
###### Read about standard permissions »[here](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/SimpleWarps#standard-permissions)«