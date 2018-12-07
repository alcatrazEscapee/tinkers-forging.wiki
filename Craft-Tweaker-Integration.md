### Craft Tweaker Integration

Tinker's Forging has automatic Craft Tweaker integration for adding and removing recipes, as well as adding heat registries for items.

To add an anvil recipe, you need to also add a heat index for that item (That makes the item able to be heated, and allows the anvil to accept the item as an input and store the working information on the item). Temperatures range from 0 - 1500. To make an item unmeltable, simply supply a temperature that is greater than 1500 as the melting temperature.

`
Anvil.addItemHeat(IIngredient stack, float workingTemperature, float meltingTemperature);
`

Adding a recipe to the anvil requires two additional parameters: the tier level and the rule names. The tier is the minimum tier of anvil required for the recipe to work - this is still required even if you have `respectTiers = false` in the config.

Rule names are `snake_case`. They can be any combination of a rule type (`hit`, 'draw', `bend`, `punch`, `shrink`, `upset`) and a ordering (`any`, `not_last`, `last`, `second_last`, `third_last`). There must be at least one rule, and no more than three.

`
Anvil.addRecipe(IIngredient input, IIngredient output, int tier, String... rules);
`

To remove a recipe, you simply need to specify the output item. It must be an ItemStack, not an ore dictionary entry or similar.

`
Anvil.removeRecipe(IItemStack output);
`

### Example:

```
import mods.TinkersForging.Anvil;

Anvil.addItemHeat(<minecraft:cobblestone>, 300, 1400);
Anvil.addRecipe(<minecraft:cobblestone>, <minecraft:stone>, 2, "hit_any", "draw_second_last", "punch_last");
Anvil.removeRecipe(<minecraft:iron_chestplate>);
```
