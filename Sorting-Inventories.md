By attaching a sign with `[sort]` on the first line to an inventory block, the block filters items being pushed in. You can use the remaining 3 lines to specify comma-separated lists of items.

An item may be specified in any of the following ways:
* a numeric item id
* a numeric item id, then a damage value, separated by a colon
* a bukkit API [material enum](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) name
* a [keyword](https://github.com/hintss/CraftyHoppers/wiki/Keywords)

If 3 lines is not enough space for you to put down all the items you want that hopper to filter, you can add more `[sort]` signs to it.

All filtering is done on the input side, that is to say, if a hopper has a `[sort]` that only allows stone, then no other item types will be pushed in by any hoppers/dispensers/droppers, and it won't pick up any other item types from the world. Players can still, however, put non-stone items in manually.