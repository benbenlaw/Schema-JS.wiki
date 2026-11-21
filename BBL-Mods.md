# [BBL Loot Generators](https://www.curseforge.com/minecraft/mc-mods/bbl-loot-generator)
```js
    event.recipes.structureloot.structure_loot(
        'minecraft:mineshaft', //loot_id
        ['minecraft:chests/abandoned_mineshaft'], //list of loot table ids (only chests)
        1, //rolls - if you have 5 entries you can set this to 5 to roll every one. lower, e.g. 3, rolls 3 random entries from the list
        1000, //duration
        200 //rf per tick
    ).maxDurability(12) //durability of the token
        .canBeObtained(false) //if the token is inside strucutre loot chests
        .id('schemajs:structure_loot/loot_structure_1')
    )
```

```js
    event.recipes.structureloot.structure_loot(
        'minecraft:zombie', //loot_id
        [["entity", "minecraft:zombie", "minecraft:entities/zombie"]], //list of loot rolls, entity means entity table type, then entity name, then the loot table. Can be mixed
        1, //rolls - if you have 5 entries you can set this to 5 to roll every one. lower, e.g. 3, rolls 3 random entries from the list
        23, //duration
        123 //rf per tick
    ).maxDurability(1122) //durability of the token
        .canBeObtained(true) //if the token drops from the entity
        .id('schemajs:structure_loot/loot_structure_2')
```

```js
    event.recipes.structureloot.structure_loot(
        'minecraft:diamond_ore', //loot_id
        [["block", "minecraft:diamond_ore", "minecraft:blocks/diamond_ore"]], //list of loot rolls, block means block table type, then block name, then the loot table. Can be mixed
        1, //rolls - if you have 5 entries you can set this to 5 to roll every one. lower, e.g. 3, rolls 3 random entries from the list
        23, //duration
        123 //rf per tick
    ).maxDurability(1122) //durability of the token
        .canBeObtained(true) //if the token drops from the block
        .id('schemajs:structure_loot/loot_structure_3')
```
# [BBL Core](https://www.curseforge.com/minecraft/mc-mods/bbl-core)
```js
    event.recipes.bblcore.shaped_component_copy('minecraft:diamond_pickaxe', ['AAA', 'ABA', 'CCC'], {
        A: 'minecraft:obsidian',
        B: 'minecraft:iron_pickaxe',
        C: 'minecraft:emerald'
    },
        "minecraft:iron_pickaxe", //item to copy component to result item
        ["minecraft:damage"] //list of the components to copy to the result item from the item above
    )
```

# [Cloche](https://www.curseforge.com/minecraft/mc-mods/bbl-cloche)
```js
    event.recipes.cloche.cloche(
        [["minecraft:obsidian", 0.12]], //list of outputs
        "minecraft:diamond", //input seed
        "minecraft:gravel", //input soil
        100 //duration
    )
    .catalyst("minecraft:dirt") // catalyst slot
    .shearsResult("minecraft:emerald") //additional result with shears upgrade
```

# [Shops](https://www.curseforge.com/minecraft/mc-mods/bbl-shops)
## Shop
```js
    event.recipes.shops.shop(
        'minecraft:diamond', //output
        12, //buy price (can be 0 so not purchasable)
        1 //sell price (can be 0 so not sellable)
    ).tier("test"); // optional tier that the player must be granted via command 
.trader("minecraft:crafting_table") //makes the shop recipe locked to a trader that requires that block to function for more information see https://github.com/benbenlaw/BBL-Shops/wiki/BBL-Shops-26.1.2#traders
.order(1) //the order the recipes are shown in the shop screen
```

## Custom Coins
```js
StartupEvents.registry('item', event => {
    event.create('schemajs:test_coin', 'shops:coin')
       .value(12) //the value of the coin
})
```

# [Casting](https://www.curseforge.com/minecraft/mc-mods/bbl-casting)

## Fuel
```js
    event.recipes.casting.fuel(
        '100x casting:molten_iron', //fluidstack, amount in the stack is the amount used per recipe
        1000) //temp
    
```

## Melting
```js
    event.recipes.casting.melting(
        ['50x casting:molten_iron', '500x minecraft:lava'], //fluid results from melting ingredient
        'minecraft:dirt', //input can also use '2x minecraft:dirt' for the recipe to need 2 of the item
        1000) //melting temp
    .durationModifier(0.5) //optional, base duration (200) * this amount for new duration time
```

## Mixing
```js
    event.recipes.casting.mixing(
        '250x minecraft:water', //result fluid
        ['100x casting:molten_diamond', '100x casting:molten_emerald']) //required fluids
   
```

## Solidifier
```js
    event.recipes.casting.solidifier(
        'minecraft:diamond', //result
        'minecraft:emerald', //mold, if a item is tagged with 'casting:molds' item not consumed
        '100x casting:molten_emerald', //required fluid
        1000) //temp (usually of the input fluid)
    .durationModifier(2.0) //optional, base duration (200) * this amount for new duration time
```





# [Strainers](https://www.curseforge.com/minecraft/mc-mods/opolis-strainers)
## Strainer
```js
    event.recipes.strainers.strainer(
        "minecraft:diamond", //result, chance result
        "minecraft:dirt", //input
        3, //min mesh tier
        0.3) //additional chance per tier above min mesh tier level
```
```js
    event.recipes.strainers.strainer(
        ["minecraft:obsidian", 0.12], //result, chance result, 0.12 is the chance eg 12%
        "minecraft:dirt", //input
        3, //min mesh tier
        0.3) //additional chance per tier above min mesh tier level
   .fluid("minecraft:water") //optional fluid, not having this means the strainer will run without a fluid
```
## Custom Fluid Drops
Must be in start-up scripts
```js
    event.create('schemajs:water_drop', 'strainers:strainers_drop').fluid("minecraft:water")
```




# [Utility](https://www.curseforge.com/minecraft/mc-mods/bbl-utility)
## Drying Table
```js
    event.recipes.utility.drying_table(
        "minecraft:emerald", //result
        "minecraft:diamond" //input
    )
```
```js
    event.recipes.utility.drying_table(
        "minecraft:dirt", //result
        "minecraft:gravel" //input
    ).fluid("340x minecraft:water") //if the recipe requires a certain amount of fluid
```
```js
    event.recipes.utility.drying_table(
        "minecraft:obsidian", //result
        "minecraft:cobblestone" //input
    ).fluid("500x minecraft:lava") //if the recipe requires a certain amount of fluid
        .consumeAmount(200)//if the recipe consumes a certain amount of fluid per craft
```

## Fluid Generator
```js
    event.recipes.utility.fluid_generator(
        "20x minecraft:water", //amount of fluid produced per recipe
        "water" // the fluid that is needed inside an item for the recipe to work eg bucket of water or tanks of water
    )
```

## Resource Generator
```js
    event.recipes.utility.resource_generator(
        "minecraft:gravel", //result
        "minecraft:gravel", //input
        "150x minecraft:water", //left tank fluid
        "230x minecraft:lava", //right tank fluid
        true, //consume left fluid
        false //consume right fluid
    )
```

## Summoning
```js
    event.recipes.utility.summoning(
        "minecraft:zombie", //entity summoned
        "minecraft:diamond", //input ingredient
        "minecraft:stone" //block below summoner
    )
```
```js
    event.recipes.utility.summoning(
        "minecraft:skeleton", //entity summoned
        "minecraft:emerald", //input ingredient
        "#minecraft:logs" //block below summoner this supports tags
    ).entityData({
        CustomName: "Bob",
        PersistenceRequired: true
    }) //custom entity data, to spawn mobs with items ect
```
```js
    event.recipes.utility.summoning(
        "minecraft:cow", //entity summoned
        "minecraft:obsidian", //input ingredient
        "#minecraft:planks" //block below summoner this supports tags
    ).entityData({
        CustomName: "Hot Cow",
        variant: "minecraft:warm"
    }) //custom entity data, to spawn mobs with items ect
        .temperatureVariant("warm") //this is the blocks that can be around the summoning block "warm" is lava like, "cold" is ice like, "temperate" is neither of those. "utility:hot_blocks" and "utility:cold_blocks" are the tags used to define hot and cold blocks 
```




# [Infinity Storage](https://www.curseforge.com/minecraft/mc-mods/infinity-drives)
## Custom Infinity Drives
Must be in start-up scripts
```js
    event.create('schemajs:test_item', 'infinitystorage:infinity_drive').tag("infinitystorage:drives").itemContent("minecraft:diamond")
    event.create('schemajs:test_fluid', 'infinitystorage:infinity_drive').tag("infinitystorage:drives").fluidContent("minecraft:water")
```

# [BBL Rifts](https://www.curseforge.com/minecraft/mc-mods/bbl-rifts)
    event.recipes.rifts.crusher(
        "2x #c:dusts/iron", //output (items or tags)
        "#c:ores/iron", //ingredient
        100, //processing time
        80 //rift energy per tick
    ).bonus(["#c:dusts/iron", 0.5]) //optional: 50% chance of a bonus item
        .id("techopolis:rifts/test_crusher")

    //Infuser: output, ingredients, rift energy per tick
    event.recipes.rifts.infuser(
        "rifts:rift_pearl", //output
        ["minecraft:ender_pearl"], //ingredients
        1000 //rift energy per tick
    ).id("techopolis:rifts/test_infuser")

    //Quarry: focus, results as [item, weight] pairs, processing time, rift energy per tick
    //Weights are relative to each other (they are not limited to 0 - 1)
    event.recipes.rifts.quarry(
        "rifts:advanced_rift_focus", //focus
        [
            ["2x minecraft:raw_iron", 30],
            ["3x minecraft:raw_copper", 25],
            ["minecraft:raw_gold", 5]
        ],
        160, //processing time
        200 //rift energy per tick
    ).id("techopolis:rifts/test_quarry")

    //Converter: input block (state or #tag), output block state, processing time, rift energy per tick
    event.recipes.rifts.converter(
        "minecraft:water[level=0]", //input
        "minecraft:blue_ice", //output
        200, //processing time
        200 //rift energy per tick
    ).fromDimension("minecraft:overworld") //optional
        .toDimension("rifts:rift") //optional
        .ignoreBlockState(false) //optional
        .id("techopolis:rifts/test_converter")