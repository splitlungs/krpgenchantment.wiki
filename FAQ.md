# Frequently Asked Questions

***

### **Q: How do I enchant an item?**

**A:** In order to enchant an item, you will need an Enchanting Table and a Charging Table, which can be crafted in your inventory. Once you have placed you Enchanting Table and the Charging table, you will need a Reagent and at least 1 Temporal Gear, as well as an item to be enchanted.

Reagents can be configured in the mod's KRPGEnchantment_Config.json file, but by default the mod uses default VS gemstones. The Reagent item must be charged in the Charging Table, using a valid charge components (default: Tempmoral gears) to gain a "Charge" value. This value corresponds to the maximum potential enchantment tier that can be imbued into an item at the Enchanting Table.

Finally, place the charged Reagent into your Enchanting Table with the item you want to enchant, and select one of the potential enchantments in the list to the right of the GUI. You will not know which enchantment you have selected until you learn how to read the runes by purchasing an Enchanter's Manual from a trader.

Typically, an item can only hold so many enchantments, so choose wisely!

***

### **Q: What do the Enchanter's Manuals do?**

**A:** Enchanter's Manuals teach the reading player how to translate the runes on the enchantment selection box in the Enchanting Table. You can see which ones you have learned in the J journal menu. Once you have learned an Enchantment, it will appear as plain text in the Enchanting Table GUI when you select the appropriate button during enchantment.

***

### **Q: How do I spawn in Enchanter's Manuals?**

**A:** Enchanter's Manuals are custom to the reader, and cannot be spawned in through a creative inventory. You must spawn in an appropriate trader, such as the Treasure Hunter, and purchase from them to have it generate proper journal data for the reader.

***

### **Q: Why aren't my Enchantments working, or why are they being enchanted to items that they shouldn't be on?**

**A:** First, confirm that you are using the latest version of the Enchantments mod that is appropriate for your version of Vintage Story.

There may also be an issue with your Enchantment config files. You can reset them by deleting the `~\VintagestoryData\ModConfig\KRPGEnchantment\Enchantments` directory from your server, and restart it to generate new Enchantment configs.

You can also set "Debug: true" in the `KRPGEnchantment_Config.json` file to get more information.

***

### **Q: An enchantment is still having a problem after resetting its config. What do I do?**

**A:** Disable the Enchantment by editing its config file in your `~\VintagestoryData\ModConfig\KRPGEnchantment\` directory, then please report via the Issues tab or the Discord thread. Be sure to include your client-main.log and server-main.log with the report.

***

### **Q: Where do I find Altars, or how can I craft them?**

**A:** Altars are a default Vintage Story item that is found in certain ruins, but can be found through other ruins mods like [Better Ruins](https://mods.vintagestory.at/betterruins) and [Ancient Dungeons](https://mods.vintagestory.at/thedungeon).

If you wish to craft one, you can do so with the [Age of Confession](https://mods.vintagestory.at/ageofconfession) mod. I do not currently plan to make a recipe for this table, so if you want to craft it, this will be required.

***

### **Q: How do I add new Reagent to KRPG Enchantment?**

**A:** Any item can be used to store "Charge", and this is referred to as a "Reagent". By default, only the 3 basic gems are configured to be used as Reagents. To add an item to the list of valid reagents, then you must edit your "KRPGEnchantment_Config.json" file on your server (or local computer if it's single-player).
Each entry into "ValidReagents" defines which item, and how many of them are require to perform an enchantment.
This does not accept wildcards, so you must make a new entry for each item.

Example, using the [Geology Additions](https://mods.vintagestory.at/geologyaddons) mod:
```json
  "ValidReagents": {
    "game:gem-emerald-rough": 1,
    "game:gem-diamond-rough": 1,
    "game:gem-olivine_peridot-rough": 1,
    "game:gem-corundumruby-rough": 1,
    "game:gem-corundumsapphire-rough": 1,
    "game:gem-topazamber-rough": 1,
    "game:gem-topazblue-rough": 1,
    "game:gem-topazpink-rough": 1,
    "game:gem-spinelred-rough": 1,
    "game:gem-berylaquamarine-rough": 1,
    "game:gem-berylbixbite-rough": 1,
    "game:gem-garnetspessartine-rough": 1,
    "game:gem-garnetuvarovite-rough": 1,
    "game:gem-garnetalmandine-rough": 1,
    "game:gem-garnetpyrope-rough": 1,
    "game:gem-garnetgrossular-rough": 1,
    "game:gem-garnetandradite-rough": 1,
    "game:gem-tourmalineschorl-rough": 1,
    "game:gem-tourmalineverdelite-rough": 1,
    "game:gem-tourmalinerubellite-rough": 1,
    "game:gem-tourmalinewatermelon-rough": 1
  }
```

***