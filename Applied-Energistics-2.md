# [Applied Energistics 2](https://www.curseforge.com/minecraft/mc-mods/applied-energistics-2)

    ## Charger
```js
    event.recipes.ae2.charger(
        "minecraft:diamond", //output
        "minecraft:emerald" //input
    ).id('schemajs:ae2/charger')
```
    ## Entropy
```js
    event.recipes.ae2.entropy(
        "minecraft:sand", //result can be fluid, block or item. will check in that order as well
        "minecraft:gravel", //input can be fluid or block, will check in that order as well
        "heat" //heat or cool
    ).id('schemajs:ae2/entropy1')
```
```js
    event.recipes.ae2.entropy(
        "minecraft:sand", //result can be fluid, block or item. will check in that order as well
        "minecraft:furnace[lit=true, facing=south]", //input can be fluid or block, will check in that order as well. Supports blockstate properities which are applied to the placed block if valid
        "cool" //heat or cool
    ).id('schemajs:ae2/entropy2')
```

    ## Matter Cannon
```js
    event.recipes.ae2.matter_cannon(
        "minecraft:iron_ingot", //input
        0.2 //weight basically damage
    ).id('schemajs:ae2/matter_cannon')
```

    ## Inscriber
```js
    event.recipes.ae2.inscriber(
        "minecraft:diamond", //result
        ["minecraft:emerald", "minecraft:redstone", "minecraft:obsidian"], //inputs top middle bottom
        "inscribe" //mode either inscribe or press
    ).id('schemajs:ae2/inscriber1')
```
```js

    event.recipes.ae2.inscriber(
        "minecraft:emerald", //result
        ["minecraft:redstone"], //just the middle slot populated like certus dust recipe
        "press" //mode either inscribe or press
    ).id('schemajs:ae2/inscriber2')
```

    ## Transform
```js
    event.recipes.ae2.transform(
        "minecraft:diamond", //result
        ["minecraft:obsidian", "minecraft:emerald"], //inputs
        "explosion" //makes the transform recipe require an explosion. without this is will be a submerged recipe
    ).id('schemajs:ae2/transform')
```
```js
    
    event.recipes.ae2.transform(
        "minecraft:diamond", //result
        ["minecraft:obsidian", "minecraft:emerald"] //inputs
    ).id('schemajs:ae2/transform_water')
```
    