
### Default Item Types
- [item](#item)
- [loot_table](#loot_table)

### Item
Represents a normal item.

#### Additional Properties
|Name|Type|Description|
|--|--|--|
|`Item`|[Item](#item)| Data for the real item.|

### Item
Common NBT for all items
|Name|Type|Description|Example|
|--|--|--|--|
|`id`|String|The Minecraft ID of the item|`minecraft:paper`|
|`tag`|Object| NBT data for the item.|`{CustomModelData: 5}`|

#### Example
> NOTE: This is an expanded view of the item and should be on one line.
```snbt
{
  id: "example:my_item",
  type: "item",
  Item: {
    id: "minecraft:paper",
    tag: {CustomModelData: 5}
  }
}
```

### Loot Table
Represents a loot table item

#### Additional Properties
|Name|Type|Description|Example|
|--|--|--|--|
|`table`|String| The loot table to use|`minecraft:chests/simple_dungeon`|

#### Example
> NOTE: This is an expanded view of the recipe and should be on one line.
```snbt
{
  id: "example:my_loot_item",
  type: "loot_table",
  table: "minecraft:chests/simple_dungeon"
}
```

## Create

1. Create a MCFUNCTION file in your datapack called `item_types.mcfunction`. This file can be located anywhere in your datapack.
2. Now using the [NBT Schema](item_types#nbt-schema) and [examples](item_types#example) from below you can add all your item types to the created item_types.mcfunction.
3. You now need to create a function tag located `data/rcore/tags/functions/register_item_types.json` and enter the path to your recipe types function.
4. Now in-game run `/reload` to reload your datapack. Then run `/function rcore:reload` to reload all item types

### NBT Schema
|Name|Type|Required|Description|
|--|--|--|--|
|`id`|String|yes|ID of the item type used in [items](items)|
|`function`|String|yes|The function to call to drop this item|

### Example
```mcfunction
data modify storage rcore:register item_types append value {id: "example:my_item_type", function: "example:my_item_type/drop"}
```
Using the item type in a item
```mcfunction
data modify storage rcore:register items append value {id: "example:my_item", type: 'example:my_item_type', ...}
```