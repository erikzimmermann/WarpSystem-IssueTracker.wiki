# Permission hint
All **permissions are disabled** be _default_ if the plugin has to create a new Config.yml file. This means, that every _**use**_ permission will be nulled and every user can use them (**except:** _Tp, TpToggle, TpAll, TpaAll_).  
Permissions can be **enabled** in the _Config.yml_.  

Options like _max player warps_ will be configured in the _PlayerWarpConfig.yml_ then.

# Bypass permissions
* **Teleport costs**: `WarpSystem.ByPass.Teleport.Costs`  
* **Teleport delay**: `WarpSystem.ByPass.Teleport.Delay`  

# Syntax
Every feature has its own _**use**_ and _**modify**_ permission to provide **100% customization**. All permissions are choosen in the same syntax.

* _**Use**_ permission: `WarpSystem.Use.<feature>`
* _**Modify**_ permission: `WarpSystem.Modify.<feature>`
***
# All features
**Every entry** can be inserted in both permission types (e.g. `WarpSystem.Use.WarpGUI` and `WarpSystem.Modify.WarpGUI`):
* [`WarpGUI`](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#optional-permissions-)**
* `WarpSigns`
* `Portals`
* `Shortcuts`
* `Spawn`
* [`PlayerWarps`](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#additional-needed-permission-)*
* [`SimpleWarps`](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#optional-permissions-)**
* [`GlobalWarps`](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#optional-permissions-)**
* `TeleportCommand` (_**Use**_ permission only; e.g. `WarpSystem.Use.TeleportCommand.<SubCommand>`)
  * `Tp` (will be used for **TpHere** access too)
  * `TpAll`
  * `TpToggle`
  * [`Back`](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#optional-permissions-)**
  * `Tpa`
  * `TpAccept`
  * `TpDeny`
  * `TpaHere`
  * `TpaToggle`
* [`RandomTeleporters`](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#additional-needed-permission-)* **
* `Notify` (Update notifier)

**\* Needs additional permissions (see below)**  
**\*\* Provides optional additional permissions (see below)**  
***
## Additional needed permission (\*)
* PlayerWarps
  * Max amount: `WarpSystem.PlayerWarps.n` (n is **any** natural number)
* RandomTeleporters
  * Free teleports: `WarpSystem.RandomTeleporters.Free.n` (n is **any** natural number)
  * Max teleports: `WarpSystem.RandomTeleporters.Max.n` (n is **any** natural number)
***
## Optional permissions (\*\*)
* WarpGUI
  * Let you open the GUI for other players: `WarpSystem.WarpGUI.Other`
* SimpleWarps [(Standard permissions)](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/SimpleWarps#standard-permissions)
  * Teleport other: `WarpSystem.SimpleWarp.DirectTeleport`
* GlobalWarps
  * Teleport other: `WarpSystem.GlobalWarp.DirectTeleport`
* Back
  * Recognize deaths: `WarpSystem.Use.TeleportCommand.Back.Deaths`
* RandomTeleports
  * Multiple world selection: `WarpSystem.RandomTeleporters.Selection`
  * Select additional player: `WarpSystem.RandomTeleporters.Selection.Other`