A handful of utils to interact with the API.

## Drop Table
Drops the table item.

from ID
```mcfunction
data modify storage rcore:api find set value "<table id>"
function rcore:crafting_table/drop
```

from Entity
```mcfunction
execute as @e[type=marker, tag=rcore_crafting_table, limit=1] at @s run function rcore:crafting_table/drop
```

## Create Table
Sets the table block at the target location.

from ID
```mcfunction
data modify storage rcore:api find set value "<table id>"
function rcore:crafting_table/create
```

from Entity
```mcfunction
execute as @e[type=marker, tag=rcore_crafting_table, limit=1] at @s run function rcore:crafting_table/create
```

## Destroy Table
Removes this table and drops itself.

from Entity
```mcfunction
execute as @e[type=marker, tag=rcore_crafting_table, limit=1] at @s run function rcore:crafting_table/destroy
```

## Execute Recipes
Checks if the table matches any recipes. If it does match a recipe drop the result(s)

from Entity
```mcfunction
execute as @e[type=marker, tag=rcore_crafting_table, limit=1] at @s run function rcore:recipes/execute
```

## Get Last Recipe
Returns a String which is the ID of the last crafted recipe.

from Entity
```mcfunction
execute as @e[type=marker, tag=rcore_crafting_table, limit=1] at @s run data get entity @s data.last_recipe
```

## Get Total Tables
Returns the total number of registered tables.
```mcfunction
scoreboard players get #Tables rcore.util
```

## Get Total Recipe Types
Returns the total number of registered recipe types.
```mcfunction
scoreboard players get #RecipeTypes rcore.util
```

## Get Total Recipes
Returns the total number of registered recipes.
```mcfunction
scoreboard players get #Recipes rcore.util
```

## Select Result Items
Select the result item. Replace RECIPE_ID with the ID of the recipe that the item came from. 
> `tag` selector cannot have `:` which is why we use the `nbt` selector instead.
```mcfunction
execute as @e[type=item, tag=crafted_result, nbt={Tags: ["RECIPE_ID"]}] at @s run ...

# Example
execute as @e[type=item, tag=crafted_result, nbt={Tags: ["minecraft:stone_axe"]}] at @s run say CRAFTED STONE AXE
```

## Select Table
Select the result item. Replace TABLE_ID with the ID of the table.
> `tag` selector cannot have `:` which is why we use the `nbt` selector instead.
```mcfunction
execute as @e[type=marker, tag=rcore_crafting_table, nbt={Tags: ["TABLE_ID"]}] at @s run ...

# Example
execute as @e[type=marker, tag=rcore_crafting_table, nbt={Tags: ["rcore:custom_crafting_table"]}] at @s run setblock ~ ~1 ~ diamond_block
```