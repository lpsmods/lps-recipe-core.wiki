Create your own NBT recipes using LPS Rcore API.

Recipes are stored in `rcore:register recipes`.

1. Create a MCFRUNCTION file in your datapack called `recipes.mcfunction`. This file can be located under any namespace.
2. Now using the [NBT Schema](#nbt-schema) and [examples](#example) from below you can add all your recipes to the created recipes.mcfunction.
3. You now need to create a function tag located `data/rcore/tags/functions/register_recipes.json` and enter the path to your recipes function.
4. Now in-game run `/reload` to reload your datapack. Then run `/function rcore:reload` to reload all recipes

## NBT Schema
|Name|Type|Description|
|--|--|--|
|tags|Array[String]| All tables that this recipe should work for|
|id|String|ID of the recipe|
|type|[RecipeType](recipe_types)|The type of recipe.|

## Example
Shapeless recipe
```mcfunction
data modify storage rcore:register recipes append value {tags: ['example'], id: "my_shapeless_recipe", type: 'shapeless', ingredients: [{id: "minecraft:flint"}, {id: "minecraft:iron_ingot"}], result: {id: "minecraft:flint_and_steel"}}
```

Shaped recipe
```mcfunction
data modify storage rcore:register recipes append value {tags: ['example'], id: 'my_shaped_recipe', type: 'shaped', pattern: ["d  ", " d ", "  s"], keys: {d: {id: "minecraft:diamond"}, s: {id: "minecraft:stick"}}, result: {id: "minecraft:diamond_sword"}}
```