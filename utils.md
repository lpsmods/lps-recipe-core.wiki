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
execute as @e[type=marker, tag=crafting_table, limit=1] at @s run function rcore:crafting_table/drop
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
execute as @e[type=marker, tag=crafting_table, limit=1] at @s run function rcore:crafting_table/create
```

## Destroy Table
Removes this table and drops itself.

from Entity
```mcfunction
execute as @e[type=marker, tag=crafting_table, limit=1] at @s run function rcore:crafting_table/destroy
```

## Execute Recipes
Checks if the table matches any recipes. If it does match a recipe drop the result(s)

from Entity
```mcfunction
execute as @e[type=marker, tag=crafting_table, limit=1] at @s run function rcore:recipes/execute
```

## Get Last Recipe
Returns a String which is the ID of the last crafted recipe.

from Entity
```mcfunction
execute as @e[type=marker, tag=crafting_table, limit=1] at @s run data get entity @s data.last_recipe
```