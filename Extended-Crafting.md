# [Extended Crafting](https://www.curseforge.com/minecraft/mc-mods/extended-crafting)

//Extended Crafting

ServerEvents.recipes(event => {

    //Compressor
    event.recipes.extendedcrafting.compressor(
        'minecraft:diamond', //result
        '1000x minecraft:cobblestone', //input
        'minecraft:emerald', //catalyst
        10000 //energy
    ).id('schemajs:extendedcrafting/compressor_1');


    event.recipes.extendedcrafting.compressor(
        'minecraft:emerald', //result
        '1000x minecraft:stone', //input
        'minecraft:gold_ingot', //catalyst
        10000 //energy
    ).powerRate(2) //optional, how much rf is used per tick for this recipe, the default is from the config (5000) increase this to make recipes run faster and reduce for slower
        .id('schemajs:extendedcrafting/compressor_2');

    //Combination
    event.recipes.extendedcrafting.combination(
        'minecraft:diamond',  //result
        'minecraft:emerald', //input
        ['minecraft:dirt', 'minecraft:dirt', 'minecraft:gold_ingot'], //ingredients up to 48
        10000 //energy
    ).powerRate(2) //optional, how much rf is used per tick for this recipe, the default is from the config (5000) increase this to make recipes run faster and reduce for slower
        .id('schemajs:extendedcrafting/combination_1');

    //Ender Crafter
    event.recipes.extendedcrafting.shaped_ender_crafter('minecraft:diamond', ['AAA', 'BBB', 'CCC'], {
        A: 'minecraft:obsidian',
        B: 'minecraft:stone',
        C: 'minecraft:emerald'
    }).craftingTime(100) //optional, how long the recipe takes to craft
        .id('schemajs:extendedcrafting/shaped_ender_crafter')

    event.recipes.extendedcrafting.shapeless_ender_crafter(
        'minecraft:diamond',
        ['minecraft:obsidian', 'minecraft:stone']
    ).craftingTime(1003) //optional, how long the recipe takes to craft
        .id('schemajs:extendedcrafting/shapeless_ender_crafter')

    //Flux Crafter
    event.recipes.extendedcrafting.shaped_flux_crafter('minecraft:diamond', ['AAA', 'BBB', 'CCC'], {
        A: 'minecraft:obsidian',
        B: 'minecraft:stone',
        C: 'minecraft:emerald',
    }, 1000 //energy
    ).powerRate(100) //optional, how much rf is used per tick for this recipe, the default is from the config (5000) increase this to make recipes run faster and reduce for slower
        .id('schemajs:extendedcrafting/shaped_flux_crafter')

    event.recipes.extendedcrafting.shapeless_flux_crafter(
        'minecraft:diamond',
        ['minecraft:obsidian', 'minecraft:stone'],
        1000 //energy
    ).powerRate(1004) //optional, how much rf is used per tick for this recipe, the default is from the config (5000) increase this to make recipes run faster and reduce for slower
        .id('schemajs:extendedcrafting/shapeless_flux_crafter')
})
