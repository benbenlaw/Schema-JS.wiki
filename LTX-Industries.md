# [LTX Industries](https://www.curseforge.com/minecraft/mc-mods/ltx-industries)

```js
ServerEvents.recipes(event => {

    event.recipes.ltxi.pressing(
        ["ltxi:copper_plate"], //item results
        ["#c:ingots/copper"] //item inputs
    ).mode("ltxi:plate_pressing").id("techopolis:ltxi/test_pressing")

    event.recipes.ltxi.grinding(
        [["2x minecraft:diamond", 0.25], "minecraft:emerald"], //item results, the diamonds have a 25% chance
        [["4x minecraft:coal", 0.5]] //item inputs, 50% chance to consume
    ).id("techopolis:ltxi/test_grinding")

    event.recipes.ltxi.mixing(
        ["ltxi:chorus_chemical"],
        ["2x minecraft:chorus_fruit"]
    ).fluidInputs(["1000x ltxi:sulfuric_acid"]).craftTime(600).id("techopolis:ltxi/test_mixing")

    event.recipes.ltxi.chemical_reacting(
        ["1000x ltxi:ammonia"], //fluid results
        ["1000x ltxi:nitrogen", "3000x #c:hydrogen"] //fluid inputs
    ).id("techopolis:ltxi/test_reacting")

    event.recipes.ltxi.air_scrubbing("minecraft:the_end")
        .fluidResults(["250x ltxi:argon"])
        .itemResults([["ltxi:chorus_chemical", 0.0125, false]])
        .mode("ltxi:ambient_gases")
        .id("techopolis:ltxi/test_scrubbing")

    event.recipes.ltxi.fabricating(
        "ltxi:arc_turret", //result
        ["2x ltxi:machine_housing", "32x #c:dusts/sodium"], //item inputs
        2500000 //energy
    ).group("0/turret").id("techopolis:ltxi/test_fabricating")
})
```