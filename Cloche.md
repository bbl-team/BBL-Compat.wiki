## Cloche Example

seed (Ingredient), soil (Ingredient), duration (int), results (List<ChanceResult>)
```js
ServerEvents.recipes(event => {
    event.recipes.cloche.cloche("mysticalagriculture:earth_seeds", "mysticalagriculture:inferium_farmland", 2400, 
        [
            ["mysticalagriculture:earth_essence"],
            ["mysticalagriculture:earth_seeds", 0.15],
            ["mysticalagriculture:fertilized_essence", 0.1]
        ])
```

## Additional Options All Options
```js
.dimension("minecraft:the_nether") // a dimension for the crop to grow in, dimensional upgrades allow the seed to be grown in any dimension if the right upgrade is in the cloche
.catalyst("minecraft:nether_star") // an catalyst item that must be in the cloche in order for the seed to grow, used for crops like mystical agriculture seeds that use crux
.shearsResult("2x minecraft:oak_leaves") // a item that is always obtain when the cloche has the Shears Upgrade 