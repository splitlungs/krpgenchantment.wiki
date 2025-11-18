# KRPGEnchantment_Config.json

## Description

Inside of your `VintagestoryData\ModConfig\KRPGEnchantment\` directory, you will find the primary system configuration file named `KRPGEnchantment_Config.json`. This file is **server authoritative**.

- **EnchantTickMs**: Defines how frequently each Enchantment Entity Behavior ticks over its Tick Registry. Higher values will reduce server load, but may cause delays in Enchantment processing.
- **MaxEnchantsPerItem**: The maximum amount of enchants which can be written to an item via an Enchanting Table
- **EnchantTimeHours**: Sets the amount of time to perform an enchantment in in-game hours. -1 disables the override.
- **LatentEnchantResetDays**: The amount of in-game days before the item rolls new possible enchantments.
- **MaxLatentEnchants**: Maximum number of possible enchantments that can be chosen from in enchanting table.
- **MaxEnchantsByCategory**: Defines the maximum amount of an enchantment in the specific category on a single item. -1 disables any limits.
- **LegacyReagentPotential**: Disables the new Reagent Charge system, in favor of the pre-1.0.0 'Potential' values when determining the max level enchantment a reagent can be used for.
- **ChargeReagentHours**: Sets the amount of time to perform a reagent charge in hours.
- **MaxReagentCharge**: Sets the maximum charge that a reagent can be charged to.
- **ChargePerGear**: Sets the amount of charge a single gear will provide to a reagent in the charging table.
- **ValidReagents**: The list of default Reagent items that will work be used in the Charging and Enchanting tables. Defines the item and quantity required to enchant an item, and the maximum amount of that item that can be charged at once.
- **ResetEnchantConfigs**: Reloads all Enchantment config files from default at the next restart, then resets to false.
- **Debug**: Enables debug log in the server-main and client-main log files. Don't enable this unless if you want a lot of spam in your logs.
- **Version**: Defines the current version of the configuration file. This is used by the system to migrate settings. It is not recommended to change the value here, as it may cause issues. If you need to reset your config file, it's probably better to delete it and let the system generate a new one.

## Example

Example Config (KRPGEnchantment/KRPGEnchantment_Config.json)
```json
{
  "EntityTickMs": 250,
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
  "ResetEnchantConfigs": false,
  "Debug": true,
  "Version": 1.02
}
```

# Enchantments

## Description

## Example

```json
{
  "Enabled": true,
  "Code": "protection",
  "Category": "ResistDamage",
  "LoreCode": "enchantment-protection",
  "LoreChapterID": 10,
  "MaxTier": 5,
  "ValidToolTypes": [
    "Armor-Head",
    "Armor-Body",
    "Armor-Legs",
    "ArmorHead",
    "ArmorBody",
    "ArmorLegs",
    "Shield"
  ],
  "Modifiers": {
    "DamageResist": "bluntattack;piercingattack;slashingattack;",
    "PowerMultiplier": 0.1
  },
  "Version": 1.0
}
```