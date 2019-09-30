# Permission allocation
Every feature has its own _use_ and _modify_ permission to provide **100% customization**. All permissions are choosen in the same syntax.

* Use-permission: `WarpSystem.Use.<feature>`
* Modify-permission: `WarpSystem.Modify.<feature>`
***
Here's a list with all available features, which can be insert in both permission (e.g. `WarpSystem.Use.WarpGUI`):
* WarpGUI
* WarpSigns
* NativePortals
* Portals (Effect portals)
* Shortcuts (Only modify permission)
* TempWarps (needs additional permission `WarpSystem.TempWarps.<Max amount>`)
* SimpleWarps
* GlobalWarps
* TeleportCommand (use only `WarpSystem.Use.TeleportCommand.<SubCommand>`)
  * Tp
* RandomTeleports
* Update notifier