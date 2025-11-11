# Chat Commands

Requires ControlServer privilege or Give privilege, depending on the command.
Replace anything starting with $ with your own information.

- `/krpg`: Root command for all KRPG mods
- `/krpg reload`: Reloads all KRPG mods from config. Risky to do at runtime.
- `/krpg version`: Shows the version of all loaded KRPG mods


- `/krpg enchantment`: Root command for KRPG Enchantment
- `/krpg enchantment charge`: Sets a reagent's Charge value if it's valid, or removes any Charge if 0 or no value is provided.

Ex: "/krpg e charge 5"

If you do not provide a $charge value or use 0, then it will attempt to remove any charge.

Ex: "/krpg e charge"


- `/krpg enchantment latentreset`: Resets all latent enchantments on held item, allowing it to generate new latent enchants when assessed in an Enchanting Table.
- `/krpg enchantment learnall`: Learns all Enchanter's Manual journal entries for the calling player.
- `/krpg enchantment list`: List all loaded Enchantments on the server
- `/krpg enchantment reload`: Reload the the config from file. Risky to do at runtime.
- `/krpg enchantment add $enchant $power`: Adds a specific enchantment to the item in your MAIN HAND slot. Overwrites duplicate enchantments.

Ex: /krpg enchantment add frost 5

- `/krpg enchantment remove $enchant`: Removes the provided enchantment from the item in your MAIN HAND slot.

Ex: /krpg e remove pit

- `/krpg e removeall`: Removes all enchantments on from the item in your MAIN HAND slot

- `/krpg enchantment version`: Shows the version the loaded KRPG Enchantment mod