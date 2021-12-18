# Setup issues?
* Did you enable permissions in the config? ([See this](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#permission-hint))
* Did you add all permissions on your **spigot** (fork) **server**?
* Are all permissions **added correctly** (spelling mistakes, context mistakes, group mistakes)?
* Use only **lower case** permissions. Some systems cannot handle upper case permissions.
* Did you add all needed [`additional permissions`](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#additional-needed-permission-)?

Try my [example list](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#example-user-permissions-copy-paste) if you still get issues for setting up your user permissions

# Permission hint
All **permissions are disabled** be _default_ if the plugin has to create a new Config.yml file. This means, that every _**use**_ permission will be nulled and every user can use them (**except:** _Tp, TpToggle, TpAll, TpaAll_).  
Permissions can be **enabled** in the _Config.yml_.  

Options like _max player warps_ will be configured in the _PlayerWarpConfig.yml_ then.

# Bypass permissions
* **Teleport costs**: `warpsystem.bypass.teleport.costs`  
* **Teleport delay**: `warpsystem.bypass.teleport.delay`  
* **Bypass max player amount**: `warpsystem.bypass.teleport.maxplayers`  
* **Cooldown**: `warpsystem.bypass.cooldown`  

# Syntax
Every feature has its own _**use**_ and _**modify**_ permission to provide **100% customization**. All permissions are choosen in the same syntax.

* _**Use**_ permission: `warpsystem.use.<feature>`
* _**Modify**_ permission: `warpsystem.modify.<feature>`
* _**Additional**_ permission: `warpsystem.<feature>.<additional tag>`
# All features
**Every entry** can be inserted in both permission types (e.g. `warpsystem.use.warpgui` and `warpsystem.modify.warpgui`):
###### Main WarpSystem command `/warpsystem`: `warpsystem.modify` (_Also includes SetupAssistant_)
* [`warpgui`](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#optional-permissions-)**
* `warpsigns`
* `portals`
* `shortcuts`
* `spawn`
* [`playerwarps`](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#additional-needed-permission-)*
* [`simplewarps`](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#optional-permissions-)**
* [`globalwarps`](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#optional-permissions-)**
* `teleportcommand` (_**Use**_ permission only; e.g. `warpsystem.use.teleportcommand.<command>`)
  * `tp` (allows **TpHere** too)
  * `tpto`
  * `tphere`
  * `tpall`
  * `tptoggle`
  * [`back`](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#optional-permissions-)**
  * `tpaall`
  * `tpa`
  * `tpahere`
  * `tpaccept`
  * `tpdeny`
  * `tpatoggle`
* [`randomteleporters`](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/Permission-allocation#additional-needed-permission-)* **
* `notify` (Update notifier)

**\* Needs additional permissions (see below)**  
**\*\* Provides optional additional permissions (see below)**  
## Additional needed permission (\*)
* PlayerWarps
  * Max amount: `warpsystem.playerwarps.n` (n is **any** natural number)
* RandomTeleporters
  * Free teleports: `warpsystem.randomteleporters.free.n` (n is **any** natural number; use `*` for infinite teleports)
  * Max teleports: `warpsystem.randomteleporters.max.n` (n is **any** natural number; use `*` for infinite teleports)
## Optional permissions (\*\*)
* WarpGUI
  * Let you open the GUI for other players: `warpsystem.warpgui.other`
* SimpleWarps [(Standard permissions)](https://github.com/CodingAir/WarpSystem-IssueTracker/wiki/SimpleWarps#standard-permissions)
  * Teleport other: `warpsystem.simplewarp.directteleport`
* GlobalWarps
  * Teleport other: `warpsystem.globalwarp.directteleport`
* Back
  * Recognize deaths: `warpsystem.use.teleportcommand.back.deaths`
  * Teleport other: `warpsystem.use.teleportcommand.back.other`
* RandomTeleports
  * Go command: `warpsystem.use.randomteleporters.go`
  * Multiple world selection: `warpsystem.randomteleporters.selection`
  * Select additional player: `warpsystem.randomteleporters.selection.other`
## Example user permissions (copy-paste)
* warpsystem.use.warpgui
* warpsystem.use.warpsigns
* warpsystem.use.portals
* warpsystem.use.spawn
* warpsystem.use.playerwarps
* warpsystem.playerwarps.3
* warpsystem.use.randomteleporters
* warpsystem.randomteleporters.free.0
* warpsystem.randomteleporters.max.5
* warpsystem.use.teleportcommand.back
* warpsystem.use.teleportcommand.back.deaths
* warpsystem.use.teleportcommand.tpa
* warpsystem.use.teleportcommand.tpahere
* warpsystem.use.teleportcommand.tpaccept
* warpsystem.use.teleportcommand.tpdeny
* warpsystem.use.teleportcommand.tpatoggle