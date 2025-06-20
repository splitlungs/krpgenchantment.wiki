Configuration options work as described here

`MaxEnchantsPerItem`:

`EnchantTimeHours`: The number of in-game Hours required to enchant an item. This is derived from each Enchanting Recipe by default, or can be overridden here. -1 or less disables override.

`LatentEnchantResetDays`: The amount of in-game days before the item rolls new possible enchantments.

`MaxLatentEnchants`: Maximum number of possible enchantments that can be chosen from in enchanting table.

`MaxEnchantsByCategory`:

`LegacyReagentPotential`:

`ChargeReagentHours`:

`MaxReagentCharge`:

`ChargePerGear`:

`ValidReagents`: The list of default Reagent items that will work with a Generic EnchantingRecipe. Overriden by an explicit "reagent" ingredient in an Explicit EnchantingRecipe. Can be set as { "domain:code": qty } where "qty" is the amount of the item required to validate the recipe.

`Debug`:

`Version`: Defines the current version of the configuration file. This is used by the system to migrate settings. It is not recommended to change the value here, as it may cause issues. If you need to reset your config file, it's probably better to delete it and let the system generate a new one.


Example Config (KRPGEnchantment/KRPGEnchantment_Config.json)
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