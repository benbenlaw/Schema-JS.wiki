# [Ender IO](https://www.curseforge.com/minecraft/mc-mods/ender-io)
```js
ServerEvents.recipes(event => {

    //Alloy Smelting
    event.recipes.enderio.alloy_smelting(
        'minecraft:diamond', //result
        ['minecraft:iron_ingot', '5x minecraft:obsidian', '2x minecraft:emerald'], //inputs up to 3
        5000, //energy
        0.1 //experience
    ).id('schemajs:enderio/alloy_smelting_1')

    event.recipes.enderio.alloy_smelting(
        'minecraft:emerald', //result
        ['4x minecraft:dirt'], //inputs
        5000, //energy
        0.1//experience
    )
        .isSmelting(true) //if in smelting mod the recipe will only run
        .id('schemajs:enderio/alloy_smelting_2')

    //Enchanting
    event.recipes.enderio.enchanting(
        'minecraft:fortune', //enchantment
        10, //cost multiplier
        '10x minecraft:gold_ingot'//input
    ).id('schemajs:enderio/enchanting')

    //Sag Milling
    event.recipes.enderio.sag_milling([
        ['minecraft:diamond', 0.12], ['minecraft:obsidian']], //results, 0.12 is the chance
        'minecraft:emerald', //input
        2000 //energy
    ).id('schemajs:enderio/sag_milling')

    //Slicing
    event.recipes.enderio.slicing(
        'minecraft:diamond', //result
        ['minecraft:obsidian','minecraft:emerald','minecraft:gold_ingot','minecraft:copper_ingot','minecraft:iron_ingot','minecraft:white_wool'], //inputs, must be 6 for the recipe to work
        1000 //energy
    ).id('schemajs:enderio/slicing')


    //Soul Binding
    event.recipes.enderio.soul_binding(
        'minecraft:diamond', //output
        'minecraft:emerald',  //input
        2000, //energy
        1 //required experience in levels
    ).id('schemajs:enderio/soul_binding_1')


    event.recipes.enderio.soul_binding(
        'minecraft:diamond', //output
        'minecraft:obsidian', //input
        4000, //energy
        2 //required experience in levels
    )
        .entityType('minecraft:wither_skeleton') //optional only this can be used no modCategory or soulData
        //.mobCategory('monster') //optional only this can be used no entityType or soulData
        //.soulData('farm') //optional only this can be used no entityType or mobCategory
        .copyInputComponents(true)
        .id('schemajs:enderio/soul_binding_2')

    //Tank
    event.recipes.enderio.tank(
        'minecraft:wet_sponge', //output
        'minecraft:sponge', //input
        'minecraft:water', //fluid
        'fill' //can be fill or empty
    ).id('schemajs:enderio/tank')

    //Painting
    event.recipes.enderio.painting(
        'minecraft:wet_sponge', //output
        'minecraft:sponge', //input
    ).id('schemajs:enderio/painting')

    //Fermenting
    event.recipes.enderio.vat_fermenting(
        'minecraft:lava', //output fluid
        'minecraft:water', //input fluid
        'minecraft:planks', //tag 1
        'minecraft:logs', //tag 2
        200 //ticks
    ).id('schemajs:enderio/fermenting')

    //Weather Change
    event.recipes.enderio.weather_change(
        '1000x minecraft:water', //input fluid
        'lightning' //clear, rain and lightning are all options
    ).id('schemajs:enderio/weather_change')

    //Fire Crafting
    event.recipes.enderio.fire_crafting(
        [
            ['minecraft:flint', 1, 4, 0.23],
            ['minecraft:flint', 0.23],
            ['minecraft:flint']
        ], //results, can be any amount of results, the first one adds min and max drop chances and the second is always 1 at a chance, third is always 1 at 100% chance
        ['minecraft:overworld'] //dimensions that this recipe is valid in
    )
        .baseBlocks('minecraft:cobblestone') //optional base block used to set on fire to produce output
        .baseTags('minecraft:logs') //optional tag used to set on fire to produce output
        .blockAfterBurning('minecraft:stone') //optional the block that the base block will turn into after crafting the item
})
```