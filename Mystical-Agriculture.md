# [Mystical Agriculture](https://www.curseforge.com/minecraft/mc-mods/mystical-agriculture)

## Infusion
```js
    event.recipes.mysticalagriculture.infusion(
        'mysticalagriculture:fire_agglomeratio', //result
        'mysticalagriculture:inferium_essence', //input
        [
            'minecraft:flint_and_steel', //ingredients 
            'mysticalagriculture:fire_essence',
            'minecraft:flint_and_steel',
            'mysticalagriculture:fire_essence',
            'minecraft:flint_and_steel',
            'mysticalagriculture:fire_essence',
            'minecraft:flint_and_steel',
            'mysticalagriculture:fire_essence'
        ]
    )
```

## Awakening
```js
    event.recipes.mysticalagriculture.awakening(
        'mysticalagriculture:fire_agglomeratio', //result
        'mysticalagriculture:inferium_essence', //input
        [
            'minecraft:flint_and_steel',// ingredients
            'minecraft:flint_and_steel',
            'minecraft:flint_and_steel',
            'minecraft:flint_and_steel',
        ],
        [
            'mysticalagriculture:fire_essence', //essences
            'mysticalagriculture:fire_essence',
            'mysticalagriculture:fire_essence',
            'mysticalagriculture:fire_essence',
        ]
    )
```

## Enchanter
```js
    event.recipes.mysticalagriculture.enchanter(
        "minecraft:silk_touch", //enchantment
        [
            "minecraft:diamond", //inputs, can be 1 or 2 items
            "minecraft:emerald"
        ]
    )
```

## Ore Infusion
```js
    event.recipes.mysticalagriculture.ore_infusion(
        "minecraft:oak_planks", //result
        [
            "minecraft:stone", //inputs
            "minecraft:gold_ingot"
        ]
    )
```
```js
    event.recipes.mysticalagriculture.ore_infusion(
        "#c:ores/gold", //result, can be a tag as well
        [
            "minecraft:gold_block", //inputs
            "minecraft:gold_ingot"
        ]
    )
```

## Reprocessor
```js
    event.recipes.mysticalagriculture.reprocessor(
        "minecraft:wheat_seeds", //result
        "minecraft:diamond" //input
    )
```


## Soul Extraction
```js
    event.recipes.mysticalagriculture.soul_extraction(
        ["mysticalagriculture:skeleton", 2.1], //adds 2.1 of skeleton essence to a jar, jars cap are 10, note use mysticalagriculture namespace here
        "minecraft:diamond" //input
    ).id('mysticalagriculture:soul_extraction')
```

## Soulium Spawner
```js
    event.recipes.mysticalagriculture.soulium_spawner(
        [
            ["minecraft:bee", 1], //list of possible entities, the number after is a weight for the entity to spawn
            ["minecraft:zombie", 9]
        ],
        "minecraft:diamond" //input
    )
```
