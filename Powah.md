//Powah

ServerEvents.recipes(event => {

    //Energizing
    event.recipes.powah.energizing(
        "minecraft:diamond", //output
        2000, //energy required
        ['minecraft:emerald', 'minecraft:emerald', 'minecraft:emerald'] //inputs up to 16 
    ).id('schemajs:powah/energizing')

})