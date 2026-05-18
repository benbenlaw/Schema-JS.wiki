# [Horse Powered](https://www.curseforge.com/minecraft/mc-mods/horse-powered)

## Chopping
```js
event.recipes.horsepowered.chopping(ItemStack, Ingredient, int)
event.recipes.horsepowered.chopping('minecraft:diamond', "minecraft:diamond_block", 1)
```

## Grinding
```js
event.recipes.horsepowered.grinding(ItemStack, Ingredient, int) 
event.recipes.horsepowered.grinding('minecraft:diamond', "minecraft:diamond_block", 1)
```
Optional secondary output
```js
event.recipes.horsepowered.grinding(ItemStack, Ingredient, int).secondary(ItemStack).secondaryChance(int)
event.recipes.horsepowered.grinding('alltheores:iron_dust', "minecraft:iron_ingot", 1).secondary('alltheores:iron_dust').secondaryChance(50)
```

## Pressing
Fluid Result
```js
event.recipes.horsepowered.pressing(ItemStack, int).fluidResult(FluidStack)
event.recipes.horsepowered.pressing('minecraft:dirt', 1).fluidResult('100x minecraft:water')
```
Item Result
```js
event.recipes.horsepowered.pressing(ItemStack, int).itemResult(ItemStack)
event.recipes.horsepowered.pressing('minecraft:sand', 2).itemResult('minecraft:diamond')
```