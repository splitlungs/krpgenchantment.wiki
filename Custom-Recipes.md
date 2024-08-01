How to add new custom recipes?

You can do this easily by creating your own [Content Mod](https://wiki.vintagestory.at/index.php/Modding:Content_Mods)

Simply add your recipe JSON file under the following directory:
assets\modname\recipes\enchanting-table\

Each recipe must include a Reagent and a Target Ingredient, and may contain any number of Enchantments to output.
Generally, this follows the rules of a Grid Recipe, with a few modifications, as far as Ingredient options go.

Ex Recipe:
```
{
  "name": "enchantment-flaming-1",
  "processingHours": 1,
  "ingredients": {
    "reagent": {
      "type": "item",
      "code": "krpgenchantment:reagent-flaming",
      "quantity": 1
    },
    "target": {
      "type": "item",
      "code": "krpgwands:krpg-wand-*",
      "name": "material",
      "allowedVariants": [ "bismuthbronze", "blackbronze", "brass", "copper", "gold", "iron", "lead", "obsidian", "silver", "steel", "tinbronze", "wood" ],
      "quantity": 1
    }
  },
  "enchantments": {
    "flaming": 1
  }
}
```

Then, you must enable the new content mod in the KRPGEnchantment_Recipe_Config.json
Ex:
```
"CustomPatches": { "myContentMod": true, "myOtherMod": true }
```