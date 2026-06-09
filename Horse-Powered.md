# [Horse Powered](https://www.curseforge.com/minecraft/mc-mods/horse-powered)

## Chopping
```js
event.recipes.horsepowered.chopping(
'minecraft:diamond', //result
"minecraft:diamond_block", //input
1 //time
)
```

## Grinding
```js
event.recipes.horsepowered.grinding(
'minecraft:diamond', //result
"minecraft:diamond_block", //input
1 //time
)
```
Optional secondary output
```js
event.recipes.horsepowered.grinding(
'alltheores:iron_dust', //result
"minecraft:iron_ingot", //input
1 //time
)
.secondary('alltheores:iron_dust') //secondary output
.secondaryChance(50) //secondary output chance eg 50 is 50%
```

## Pressing
Fluid Result
```js
event.recipes.horsepowered.pressing(
'minecraft:dirt', //input
1 //input count
)
.fluidResult('100x minecraft:water') //fluid result
```
Item Result
```js
event.recipes.horsepowered.pressing(
'minecraft:sand', //input
2 // inputcount
)
.itemResult('minecraft:diamond') //item result
```

# Crushing
```js
event.recipes.horsepowered.crushing(
'minecraft:diamond', //result
"minecraft:diamond_block", //input
1 //time
)
.priority('0') // Set the priority to high to ensure it runs before other recipes that may conflict with it
.hungerCost(0.0) // set hunger cost for the recipe 
```

# Drying
```js
event.recipes.horsepowered.drying(
'minecraft:diamond', //result
"minecraft:diamond_block", //input
1 //time
)
```

