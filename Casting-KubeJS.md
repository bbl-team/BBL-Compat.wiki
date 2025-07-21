## Melting Example

input (Ingredient), resultFluid(FluidStack), meltingTemp (int)
```js
ServerEvents.recipes(event => {
    event.recipes.casting.melting('opolisutilities:mini_charcoal', '10x casting:molten_coal', 500)
})
```

## Solidifier Example

mold (Ingredient*), fluid (FluidStack), output (ItemStack) *If mold is part of the "casting:molds" tag this item is not consumed else if will be

```js
ServerEvents.recipes(event => {
    event.recipes.casting.solidifier('casting:nugget_mold', '10x casting:molten_coal', 'opolisutilities:mini_coal')
})