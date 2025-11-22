# KRPGEnchantment_Config.json

## Description

Inside of your `VintagestoryData\ModConfig\KRPGEnchantment\` directory, you will find the primary system configuration file named `KRPGEnchantment_Config.json`. This file is **server authoritative**.

- **EnchantTickMs**: Defines how frequently each Enchantment Entity Behavior ticks over its Tick Registry, which triggers any registered Tick type enchantments. Higher values will reduce server load, but may cause delays in Enchantment processing.
- **MaxEnchantsPerItem**: The maximum amount of enchants which can be written to an item via an Enchanting Table
- **EnchantTimeHours**: Sets the amount of time to perform an enchantment in in-game hours.
- **LatentEnchantResetDays**: The amount of in-game days before the item rolls new possible enchantments.
- **MaxLatentEnchants**: Maximum number of possible enchantments that can be chosen from in enchanting table.
- **MaxEnchantsByCategory**: Defines the maximum amount of an enchantment in the specific category on a single item. -1 disables any limits.
- **LegacyReagentPotential**: Disables the new Reagent Charge system, in favor of the pre-1.0.0 'Potential' values when determining the max level enchantment a reagent can be used for.
- **ChargeReagentHours**: Sets the amount of time to perform a reagent charge in in-game hours.
- **MaxReagentCharge**: Sets the maximum charge that a reagent can be charged to.
- **GlobalChargeMultiplier**: Multiplies the charge of ALL components in the Charging Table when applying Charge to a Reagent item.
- **ReagentChargeComponents**: Defines which items and the amount of Charge 1 of them provides to the Reagent at the Charging Table. Must use AssetLocation format { "domain:code": charge }
- **ValidReagents**: The list of default Reagent items that will work be used in the Charging and Enchanting tables. Defines the item and quantity required to enchant an item, and the maximum amount of that item that can be charged at once.
- **ChargeScales**: Defines what the minimum and maximum possible tier enchantment you can receive from a reagent with charge equal to that row.
Ex: A "Charge: 3" Reagent would provide a Minimum Enchantment tier 2 and a Maximum of tier 3.
Config Version upgrades will attempt to intelligently scale according to your previously set "MaxReagentCharge", and create as many rows as necessary.
The formula for this is row auto-generation is `[Min = Ceiling(Charge / 2), Max = Charge]`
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
  "GlobalChargeMultiplier": 1.0,
  "ReagentChargeComponents": {
    "game:gear-temporal": 1.0
  },
  "ValidReagents": {
    "game:gem-emerald-rough": 1,
    "game:gem-diamond-rough": 1,
    "game:gem-olivine_peridot-rough": 1
  },
  "ChargeScales": [
    [1,1],
    [1,2],
    [2,3],
    [2,4],
    [3,5]
  ]
  "ResetEnchantConfigs": false,
  "Debug": false,
  "Version": 1.04
}
```

# Enchantments

## Description

Inside of your `VintagestoryData\ModConfig\KRPGEnchantment\Enchantments` directory, you will find all of the configuration files for each Enchantment, sorted into categories. Changes to these files may cause unexpected behavior, but allow you granular control on how each enchantment behaves. The files are **server authoritative**.

- **Enabled**: Default is "true". Setting this to "false" will disable the enchantment.
- **Code**: The in-game identifier for this enchantment. Do not change unless you know what you're doing.
- **Category**: The "Category" is a string value that is used to group certain enchantments together for arbitrary uses, such as "MaxEnchantsByCategory" in the KRPGEnchantment_Config.json file. Do not change this value unless you know what you're doing.
- **LoreCode**: The Enchanter's Manual lore data page in the language configs. Do not change this value unless you know what you're doing.
- **LoreChapterID**: The index ID of the associated Enchanter's Manual lore config. Do not change this value unless you know what you're doing.
- **MaxTier**: The maximum tier that the Enchanting Table will allow to be written to an item. Values higher than 5 may cause unexpected results.
- **ValidToolTypes**: This list of "types" is used to define which items can receive this enchantment. This can be used to selectively enable or disable a certain enchantment on a specific item type. The mod will attempt to check the item's "ToolType" first, then its "ClothesCategory", then finally it will check against the Code of the item (with domain, without variants, first code part). Example: "domain:firstCodePart", where firstCodePart is anything before the first "-" in the "Code" field of the item. This value should not be changed if you don't know what you're doing.
- **Modifiers**: A custom collection of Key/Value pairs that can be used to modify how the Enchantment behaves in game. This collection can be different for each enchantment, and modify them may cause vastly different results. Often used to change multipliers for the strength of the enchantment. If you feel that a specific enchantment is too weak or strong, you can often resolve that here. It is not recommended to change any of the "keys" and only the "values". If you don't know what you're doing, don't touch this.
- **Version**: Defines the current version of the configuration file. This is used by the system to migrate settings. It is not recommended to change the value here, as it may cause issues. If you need to reset your config file, it's probably better to delete it and let the system generate a new one.

## Example

Example Config (KRPGEnchantment/Enchantments/Universal/myenchant.json). There will be a number of directories to choose from, based on the enchantment type for the sake of organization. The actual save location of the file is defined when an enchantment is registered during server startup.

```json
{
  "Enabled": true,
  "Code": "myenchant",
  "Category": "Universal",
  "LoreCode": "enchantment-myenchant",
  "LoreChapterID": 99,
  "MaxTier": 5,
  "ValidToolTypes": [
    "Container",
    "Accessory",
    "Armor-Head", "Armor-Body", "Armor-Legs",
    "ArmorHead", "ArmorBody", "ArmorLegs",
    "Shield",
    "Chisel", "Hammer", "Hoe", "Meter", "Pickaxe", "Probe", "Saw", "Scythe", "Shears", "Shovel", "Sickle", "Wrench",
    "Knife", "Axe",
    "Club", "Sword",
    "Spear",
    "Bow", "Sling",
    "Drill",
    "Halberd", "Mace", "Pike", "Polearm", "Poleaxe", "Staff", "Warhammer",
    "Javelin",
    "Crossbow", "Firearm",
    "Wand"
  ],
  "Modifiers": {
    "PowerMultiplier": 1.0
  },
  "Version": 1.0
}
```