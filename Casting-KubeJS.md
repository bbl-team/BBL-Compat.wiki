## Melting Example

input (Ingredient), resultFluid(FluidStack), meltingTemp (int)
```js
ServerEvents.recipes(event => {
    event.recipes.casting.melting('opolisutilities:mini_charcoal', '10x casting:molten_coal', 500)
})
```
