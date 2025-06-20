Configuration options work as described here

`EnchantTimeOverride`: The number of in-game Hours required to enchant an item. This is derived from each Enchanting Recipe by default, or can be overridden here. -1 or less disables override.

`LatentEnchantResetDays`: The amount of in-game days before the item rolls new possible enchantments.

`MaxLatentEnchants`: Maximum number of possible enchantments that can be chosen from in enchanting table.

`ValidReagents`: The list of default Reagent items that will work with a Generic EnchantingRecipe. Overriden by an explicit "reagent" ingredient in an Explicit EnchantingRecipe. Can be set as { "domain:code": qty } where "qty" is the amount of the item required to validate the recipe.

`ReagentPotentialTiers`: When a ValidReagent is found, using a Generic EnchantingRecipe, the ValidReagent's "potential" value defines the maximum enchantment tier that MAY be written to an item. There is a chance that you will get an enchantment tier less than the maximum defined here. This value is overriden by an Explicit EnchantingRecipe.

`CustomPatches`: KRPG Enchantment will search for recipes under the domain of any value listed here, and attempt to load them. By default, some are already provided, but you can create your own as described in the [Custom Patches](https://github.com/splitlungs/krpgenchantment/wiki/Custom-Patches) section of this wiki.

`Version`: Defines the current version of the configuration file. This is used by the system to migrate settings. It is not recommended to change the value here, as it may cause issues. If you need to reset your config file, it's probably better to delete it and let the system generate a new one.


Example Config (KRPGEnchantment_Recipe_Config.json)
```json
{
  "MaxEnchantsPerItem": 4,
  "EnchantTimeHours": 1.0,
  "LatentEnchantResetDays": 7.0,
  "MaxLatentEnchants": 3,
  "MaxEnchantsByCategory": {
    "ControlArea": -1,
    "ControlTarget": -1,
    "DamageArea": -1,
    "DamageTarget": -1,
    "DamageTick": -1,
	"HealArea": -1,
    "HealTarget": -1,
    "HealTick": -1,
    "ResistDamage": -1,
    "Universal": -1
  },
  "LegacyReagentPotential": false,
  "ChargeReagentHours": 1.0,
  "MaxReagentCharge": 5,
  "ChargePerGear": 1.0,
  "ValidReagents": {
    "game:gem-emerald-rough": 1,
    "game:gem-diamond-rough": 1,
    "game:gem-olivine_peridot-rough": 1
  },
  "Debug": true,
  "Version": 1.0
}
```