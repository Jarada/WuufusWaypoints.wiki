Categories are a new feature added to version 2.2.0 of the Waypoints plugin. They allow you to group Server Waypoints together into their own separate menu and work off the same premise for modification as when you normally setup Waypoints.

Those with permission `wp.*`, `wp.admin` or `wp.category.*` have access to all the commands listed below.

## Setting a Category

**Permission:** `wp.category.set`

To create a category, select a Server Waypoint and use the command: `\wp catset <name... >` replacing `<name... >` with the name of the Category. 

You can then use this command combo identically on other Waypoints to set their categories to be the same.

## Renaming a Category

**Permission:** `wp.category.rename`

Select a Server Waypoint in that category, and use the command `\wp catrename <name...>` replacing `<name... >` with the new name of the Category.

## Setting a Category's Icon

**Permission:** `wp.category.icon`

Select a Server Waypoint in that category, and use the command `\wp caticon <material>`.

## Ordering Categories

**Permissions:** `wp.category.list` and `wp.category.order`

First, list all the categories using the `\wp catlist` command. This will show you the categories and the numeric ordering.

Then, select a Server Waypoint in the category you want to use and use the command `\wp catorder <x>`, replacing `<x>` with the numeric position in the list you want to move the category. 

For example, if you had the following categories:

```1. City
2. Region
3. Town```

You can see that Region should be above City, even though alphabetically they are correct. So either select a Region Waypoint and use `\wp catorder 1`, or select a City Waypoint and use `\wp catorder 2`.

## Unsetting a Category

**Permission:** `wp.category.unset`

If you miscategorise a Waypoint, use the `\wp catunset` command on a selected Waypoint with the incorrect category to remove it from that category.

## Removing a Category

**Permission:** `wp.category.remove`

Finally, if you wish to remove/delete a Category from all Waypoints at once, select a Server Waypoint in the category you want to use and use the command `\wp catremove`.