# [Horse Powered](https://www.curseforge.com/minecraft/mc-mods/horse-powered)

## Chopping
```js
event.recipes.horsepowered.chopping(ItemStack, Ingredient, int)
event.recipes.horsepowered.chopping('minecraft:diamond', "minecraft:diamond_block", 1)
```

## Grinding
 (result (ItemStack), ingredient (Ingredient), time (int) )
```js
event.recipes.horsepowered.grinding('minecraft:diamond', "minecraft:diamond_block", 1)
```
Optional secondary output
.secondary(ItemStack).secondaryChance(int eg 50 equals 50%)
```js
event.recipes.horsepowered.grinding('alltheores:iron_dust', "minecraft:iron_ingot", 1).secondary('alltheores:iron_dust').secondaryChance(50)
```

## Pressing
(ingredient (Ingredient), inputCount (int))
Fluid Result
.fluidResult(FluidStack)
```js
event.recipes.horsepowered.pressing('minecraft:dirt', 1).fluidResult('100x minecraft:water')
```
Item Result
.itemResult(ItemResult)
```js
event.recipes.horsepowered.pressing('minecraft:sand', 2).itemResult('minecraft:diamond')
```