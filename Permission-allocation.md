# Syntax
Every feature has its own _use_ and _modify_ permission to provide **100% customization**. All permissions are choosen in the same syntax.

* use permission: `WarpSystem.Use.<feature>`
* modify permission: `WarpSystem.Modify.<feature>`
* special permission (marked with `*` or `**`): `WarpSystem.<feature>.<extra>`
***
# All features
**Every entry** can be inserted in both permission (e.g. `WarpSystem.Use.WarpGUI` and `WarpSystem.Modify.WarpGUI`):
* `WarpGUI`**
* `WarpSigns`
* `NativePortals`
* `Portals` (Effect portals)
* `Shortcuts` (Only modify permission)
* `TempWarps`*
* `SimpleWarps`**
* `GlobalWarps`
* `TeleportCommand`*** (use permission only; e.g. `WarpSystem.Use.TeleportCommand.<SubCommand>`)
  * `Tp`*** (will be used for TpHere access too)
  * `TpAll`***
  * `TpToggle`***
  * `Tpa`***
  * `TpaHere`***
  * `TpaToggle`***
* `RandomTeleports`*
* `Notify` (Update notifier)

**\* Needs additional permissions (see below)**  
**\*\* Provides optional additional permissions (see below)**  
**\*\*\* If you've installed the WarpSystem.jar on your BungeeCord too, then you have to allocate "_this_" permission *on your BungeeCord***  
***
## Needed permission
* TempWarps
  * Max amount: `WarpSystem.TempWarps.n` (n is **any** natural number)
* RandomTeleports
  * Max teleports: `WarpSystem.RandomTeleporters.Max.n` (n is **any** natural number)
  * Free teleports: `WarpSystem.RandomTeleporters.Free.n` (n is **any** natural number)
***
## Optional permissions
* WarpGUI
  * Let you open the GUI for other players: `WarpSystem.WarpGUI.Other`
* SimpleWarps
  * Teleport other: `WarpSystem.SimpleWarp.DirectTeleport`
  * Standard permission: `WarpSystem.Warps.<warp name>` (disabled by default, can be enabled in Config.yml)