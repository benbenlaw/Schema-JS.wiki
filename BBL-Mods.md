# [Casting](https://www.curseforge.com/minecraft/mc-mods/bbl-casting)

## Fuel
```js
    event.recipes.casting.fuel(
        '100x casting:molten_iron', //fluidstack, amount in the stack is the amount used per recipe
        1000 //temp
    )
)
```

## Melting
```js
    event.recipes.casting.melting(
        ['50x casting:molten_iron', '500x minecraft:lava'], //fluid results from melting ingredient
        'minecraft:dirt', //input can also use '2x minecraft:dirt' for the recipe to need 2 of the item
        1000 //melting temp
    ).durationModifier(0.5) //optional, base duration (200) * this amount for new duration time
```

## Mixing
```js
    event.recipes.casting.mixing(
        '250x minecraft:water', //result fluid
        ['100x casting:molten_diamond', '100x casting:molten_emerald'] //required fluids
    )
```

## Solidifier
```js
    event.recipes.casting.solidifier(
        'minecraft:diamond', //result
        'minecraft:emerald', //mold, if a item is tagged with 'casting:molds' item not consumed
        '100x casting:molten_emerald', //required fluid
        1000 //temp (usually of the input fluid)
    ).durationModifier(2.0) //optional, base duration (200) * this amount for new duration time
```





# [Strainers](https://www.curseforge.com/minecraft/mc-mods/opolis-strainers)
## Strainer
```js
    event.recipes.strainers.strainer(
        "minecraft:diamond", //result, chance result
        "minecraft:dirt", //input
        3, //min mesh tier
        0.3) //additional chance per tier above min mesh tier level
        .fluid("minecraft:water") //optional fluid, not having this means the strainer will run without a fluid
```
```js
    event.recipes.strainers.strainer(
        ["minecraft:obsidian", 0.12], //result, chance result, 0.12 is the chance eg 12%
        "minecraft:dirt", //input
        3, //min mesh tier
        0.3) //additional chance per tier above min mesh tier level
        .fluid("minecraft:water") //optional fluid, not having this means the strainer will run without a fluid
```