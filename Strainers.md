## Strainer Example
input (Ingredient), aboveBlock/fluid (String), output (ItemStack), meshTier (int), chance (double)
ServerEvents.recipes(event => {
        event.recipes.strainers.strainer('minecraft:dirt', 'contained:mysterious_alloy', 'contained:earth_drop', 3, 0.75)
})

## Mesh Upgrade Example
input (Ingredient), damageChance (double)
ServerEvents.recipes(event => {
        event.recipes.strainers.strainer('minecraft:diamond_block', 0.4)
})

## Output Upgrade Example
input (Ingredient), outputChance (double)
ServerEvents.recipes(event => {
        event.recipes.strainers.strainer('minecraft:diamond_block', 0.4)
})

