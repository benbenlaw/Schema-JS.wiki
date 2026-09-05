# [Horse Powered](https://www.curseforge.com/minecraft/mc-mods/horse-powered)

## Chopping
```js
event.recipes.horsepowered.chopping(
'minecraft:diamond', //result
"minecraft:diamond_block", //input
1 //time
)
.priority('0') // Set the priority to high to ensure it runs before other recipes that may conflict with it optional
.hungerCost(0.0) // set hunger cost for the recipe optional
```

Can have optional
```js
.mode("horse_only") //can be any, hand_only or horse_only
```

## Grinding
```js
event.recipes.horsepowered.grinding(
'minecraft:diamond', //result
"minecraft:diamond_block", //input
1 //time
)
.priority('0') // Set the priority to high to ensure it runs before other recipes that may conflict with it
.hungerCost(0.0) // set hunger cost for the recipe 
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

Can have optional
```js
.mode("horse_only") //can be any, hand_only or horse_only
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

# Trapping
```js
    event.recipes.horsepowered.trapping(
        "minecraft:diamond", //input
        "minecraft:cow" //entity
    )

    event.recipes.horsepowered.trapping(
        "minecraft:emerald", //input
        "minecraft:bat" //entity
    ).biome("minecraft:plains") // can be biome tag as well like "#minecraft:is_nether"
        .waterlogged(true) // makes the recipe require waterlogged trap
        .baitConsumed(true) // if the bait item is consumed
        .baitConsumeChance(56.0) // if bait consumed is true a chance value can be set
        .priority(100) //priority of the recipe
        .time(500) //time in tick for the recipe
        .title("GOOD") //title for recipe
        .icon("minecraft:iron_ingot") //icon
        .id("horsepowered:test")
```

# Bottling (press)

```js
    event.recipes.horsepowered.bottling(
        "minecraft:glass_bottle", //container (empty item to be filled)
        { id: "minecraft:water", amount: 1000 }, //fluid { id, amount }
        "minecraft:potion" //result
    ).priority(10) //optional, defaults to 0
```