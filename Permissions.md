## New to Permissions?

If you're new to permissions and have no idea what they are, check out the [Permissions Setup](https://github.com/Jarada/WuufusWaypoints/wiki/Permissions-Setup) guide.

## Permissions

Permissions listed under each permission are the children of that permission.

`wp.*` | Grants all plugin permissions
* `wp.admin`
* `wp.player`
* `wp.reload`
* `wp.access.*`
* `wp.beacon.*`
* `wp.respawn`
* `wp.spawn.beacon`

`wp.admin` | Grants all commands except reload and beacon spawning; allows player to select server-defined waypoints
* `wp.bypass`
* `wp.add`
* `wp.category.*`
* `wp.desc`
* `wp.hint`
* `wp.icon`
* `wp.move`
* `wp.open`
* `wp.remove`
* `wp.rename`
* `wp.select.*`
* `wp.toggle`
* `wp.sethome`
* `wp.setspawn`

`wp.player` | Allows players to manage home waypoints through world interaction

`wp.reload` | Grants access to reload the plugin

`wp.access.*` | Grants access to all waypoints
* `wp.access.bed`
* `wp.access.spawn`
* `wp.access.[name]` | Grants access to waypoint specified in [name]. _For access permissions, strip case and color, and replace spaces with underscores. Example: A waypoint titled "&6The Nether" would have an access permission of "wp.access.the_nether"_

`wp.access.bed` | Allows player to teleport to bed location (one-way trip)

`wp.access.spawn` | Allows player to teleport to current world's spawn from any waypoint. Spawn waypoint is accessible whether or not player has this permission unless config option `MENU_AT_SPAWN_REQUIRES_ACCESS` is set to true.

`wp.beacon.*` | Grants all beacon permissions
* `wp.beacon.use`
* `wp.beacon.server`
* `wp.beacon.unlimited`

`wp.beacon.use` | Allows players to use waypoint beacons

`wp.beacon.server` | Expands beacon accessible waypoints to include server-defined waypoints

`wp.beacon.unlimited` | Prevents beacon from being consumed upon use

`wp.category.*` | Grants all category permissions
* `wp.category.icon`
* `wp.category.list`
* `wp.category.order`
* `wp.category.remove`
* `wp.category.rename`
* `wp.category.set`
* `wp.category.unset`

`wp.respawn` | Allows players to use Waypoint Beacons to set their respawn point to home waypoints

`wp.bypass` | Allows player to teleport to disabled waypoints

`wp.add` | Allows for the creation of server waypoints

`wp.desc` | Allows for adding descriptions to selected waypoints using commands

`wp.hint` | Allows for adding hints, shown for discoverable waypoints, to selected server-defined waypoints using commands

`wp.icon` | Allows for setting icons of selected waypoints using commands

`wp.move` | Allows for moving selected waypoints using commands

`wp.open` | Allows for access to open waypoint directory using commands

`wp.remove` | Allows for removing selected waypoints using commands

`wp.rename` | Allows for renaming selected waypoints using commands

`wp.select.*` | Allows for selecting waypoints
* `wp.select.beacon`
* `wp.select.command`

`wp.select.beacon` | Allows for selecting waypoints using a Waypoint Beacon

`wp.select.command` | Allows for selecting waypoints using commands

`wp.spawn.beacon` | Allows for spawning Waypoint Beacon using commands

`wp.toggle` | Allows for enabling/disabling waypoints using commands

`wp.sethome` | Allows for adding home waypoints using commands

`wp.setspawn` | Allows for setting world spawn point

`wp.instant` | Grants instant teleportation