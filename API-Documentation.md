KRPG Enchantment features an API available through the Vintagestory CoreAPI interface. This is intended to serve as a platform for other modders to add or modify their own Enchantments. This page will serve as a command reference and setup guide for those who wish to use the KRPG Enchantment API. Coding experience is required to use this.

# Reference
## 1. IEnchantmentAccessor
The API is broken down into 3 parts: Core, Client, and Server. You can find their source code [here](https://github.com/splitlungs/krpgenchantment/tree/master/krpgenchantment/src/API).

Accessing the API is available to all of your mods through vanilla VS's API as `ICoreAPI.EnchantAccessor()`. Whichever version of ICoreAPI you access will automatically give you the proper interface for EnchantmentAccessor: 

`IEnchantmentAccessor` `IEnchantmentClientAccessor` and `IEnchantmentServerAccessor`

This mod aims to use the server-authoritative model, so anything that changes an item will likely be in the ServerAccessor. This includes things like `RegisterEnchantmentClass` or `EnchantItem`.

## 2. IEnchantment
Each Enchantment class also has its own interface `IEnchantment`, which can be accessed via `ICoreServerAPI.EnchantAccessor().GetEnchantment()`. You can find its source code [here](https://github.com/splitlungs/krpgenchantment/blob/master/krpgenchantment/src/Enchantments/IEnchantment.cs).
It is automatically inherited into every Enchantment class, so you don't need to manually inherit IEnchantment into your own Enchantment classes.
This is the default and recommended way of accessing any registered enchantment.

# Tutorial
Note: This guide assumes you have at least some code experience. Failure to configure your mod correctly could corrupt existing items or cause issues with KRPGEnchantment or crash your world. However, you are given a lot of freedom to use the Enchantment system for almost any purpose you could think of. You can always reach out to me on the Issues tab for advice or assistance with any of your projects.

## 1. Setup your mod project 
Follow directions as per the VS Modding Wiki for setting up your development environment
https://wiki.vintagestory.at/Special:MyLanguage/Modding:Setting_up_your_Development_Environment

## 2. Extract DLL
Download and extract KRPG Enchantment to your computer, then add "krpgenchantment.dll" as a Project Reference to your .csproj file:
```xml
    <Reference Include="krpgenchantment">
      <HintPath>path\to\unpacked\mods\krpgenchantment_1.0.0\krpgenchantment.dll</HintPath>
      <Private>False</Private>
    </Reference>
```
NOTE: Ensure that CopyLocal is set to "False" or "No"

Or you can add via GUI (example in MS Visual Studio):

![image](https://github.com/user-attachments/assets/1447bbae-94c9-4c04-bdf1-0296964f323a)

![image](https://github.com/user-attachments/assets/1ffd1992-1ceb-4f6c-88af-5a2083cb4adc)

![image](https://github.com/user-attachments/assets/b6353f6c-8df1-4364-9575-ab1833d37ada)



## 3. Referencing the API
Simple add the `KRPGLib.Enchantment.API` reference in a script, and use like any other VS API function.
Example:
```cs
using Vintagestory.API.Common;
using KRPGLib.Enchantment.API;
using Vintagestory.GameContent;

namespace enchantaddon
{
    public class enchantaddonModSystem : ModSystem
    {
        public IEnchantmentAccessor EnchantAccessor { get; private set; }

        public override void Start(ICoreAPI api)
        {
            base.Start(api);

            EnchantAccessor = api.EnchantAccessor();
        }
    }
}
```

## 4. Add an Enchantment
Create a new C# script file in your project called `TestEnchant.cs`.
Example:
```cs
using System;
using System.Collections.Generic;
using KRPGLib.Enchantment;
using Vintagestory.API.Common;
using Vintagestory.API.Server;
using Vintagestory.GameContent;

namespace enchantaddon
{
    public class TestEnchant : Enchantment
    {
        float PowerMultiplier { get { return Modifiers.GetInt("PowerMultiplier"); } }

        public TestEnchant(ICoreAPI api) : base(api)
        {
            // Setup the default config
            Enabled = true;
            Code = "enchantaddon-testenchant";
            Category = "Universal";
            LoreCode = "enchantaddon";
            LoreChapterID = 0;
            MaxTier = 5;
            // We should limit which types are allowed and not use all of these
            ValidToolTypes = new List<string>() {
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
                "Wand" };
            Modifiers = new EnchantModifiers()
            {
                {"PowerMultiplier", 1.0f }
            };
            Version = 1.0f;
        }
        public override void OnAttack(EnchantmentSource enchant, ref EnchantModifiers parameters)
        {
            Api.Logger.Event("[EnchantAddon] {0} is being affected by an enchantment with OnAttack trigger.", enchant.TargetEntity.GetName());
        }
    }
}
```
There are many core components of the Enchantment script, and failure to configure them properly may cause problems. You should familiarize yourself with the Enchantment and IEnchantment classes, as well as look at other example Enchantments in the source code [here](https://github.com/splitlungs/krpgenchantment/tree/master/krpgenchantment/src/Enchantments).

## 5. Configure Enchant
Be sure to configure your script in its constructor, as these values are used to generate the config file at startup, as well as default values when instantiating the enchantment.
```cs
// Setup the default config
Enabled = true; // Enables or disables the Enchantment from being loaded to the server.
Code = "enchantaddon-testenchant"; // The string used to reference this Enchantment in code, as well as in the Enchantment Registry.
Category = "Universal"; // Categories are used to group enchantments together for the sake of limitations or processing. The main config file defines these categories and how many can exist on a single item.
LoreCode = "enchantment-enchantaddon-test"; // This is used for the Enchanter's Manual system and language file for identification.
LoreChapterID = -1; // Make sure not to overwrite an existing LoreChapterID. This determines which ID in the enchantment lore is used for reading the Enchantment in the Enchanting Table. Setting to < 0 disables the Lore lookup for this enchantment
MaxTier = 5; // The maximum tier that can be enchanted to an item.
// Determines which "ToolType" can be enchanted to. We should limit which types are allowed and not use all of these.
ValidToolTypes = new List<string>() {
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
    "Wand" }; 
// Modifiers is the real work horse here. It is similar to VS's TreeAttribute system. You can define any number of values here, and the config generator will automatically add them. If you want to reference these later, you MUST use the get methods in the Modifiers class.
Modifiers = new EnchantModifiers() 
{
    {"PowerMultiplier", 1.0f }
};
// Set your version. This is how you can push updates to your configs from default. Any value less than 1.00 will force a reset of the config
Version = 1.0f;
```
You should also decide what kind of Trigger will be used to call the code in your Enchantment.

By default, there are a few pre-configured trigger types. "OnAttack", "OnHit", "OnEquip", and "OnTick".

However, you can setup any type of trigger you want, and call it through the generic `OnTrigger` invoker through the API:

`ICoreServerAPI.EnchantAccessor().TryEnchantments()`

Another way to do this is to use `ICoreServerAPI.EnchantAccessor().GetEnchant().OnTrigger()`


## 6. Add a Loader
Add a class for loading your new Enchantment into the KRPG Enchantment system.
```cs
using System;
using Vintagestory.API.Common;
using Vintagestory.API.Server;
using Vintagestory.GameContent;
using KRPGLib.Enchantment.API;

namespace enchantaddon
{
    /// <summary>
    /// Loads enchantments into KRPG Enchantment.
    /// </summary>
    public class EnchantmentsLoader : ModSystem
    {
        public override double ExecuteOrder()
        {
            // It's important to load after EnchantmentAccessor, but before EnchantmentRecipes loads. 0.1 - 0.9 is valid.
            return 0.1;
        }
        public override bool ShouldLoad(EnumAppSide side)
        {
            // The server should be authoritative
            return side == EnumAppSide.Server;
        }
        public override void AssetsLoaded(ICoreAPI api)
        {
            // We should only load on the Server
            if (!(api is ICoreServerAPI sapi)) return;

            // Make sure each value is unique when registering your enchantment class, so as to prevent conflicts when adding your own Enchantments.
            // Prefix it with something like "mymod-myenchant" as the className.
            // Enable Debug in the KRPGEnchantment_Config.json to get more info in the Debug log.
            int count = 0;
            if (sapi.EnchantAccessor().RegisterEnchantmentClass("enchantaddon-testenchant", "Universal/enchantaddon-testenchant.json", typeof(TestEnchant)) == true) count++;
            // You should modify the notification to your mod
            sapi.Logger.Notification("[EnchantAddon] Registered {0} Enchantment classes to the EnchantmentRegistry.", count);
        }
    }
}
```

## 8. Add Lore 
Create a new JSON file in `assets/enchantaddon/config/lore/enchantaddon.json` and config the lore chapter addition.
Each enchantment's LoreCode and LoreChapterID's must match for the Enchanting Table to validate if a player has read the correct Enchanter's Manual to know the enchantment's name.
`NOTE: The ID's *ALWAYS* start at 0. This would make the second piece in the list *LoreChapterID: 1*, and so on.`
```json
{
	"code": "enchantaddon:enchantaddon",
	"title": "enchantaddon:lore-enchantaddon-title",
	"category": "krpgenchantment:enchantment",
	"pieces": [
		"enchantaddon:lore-testenchant",
		"enchantaddon:lore-testenchant2"
	]
}
```

## 8. Add Language
Add your language files for whatever languages you want to support. Follow Vintage Story standards for creating a new language file.
You should define your "Code" and Lore details here.
Ex: `assets/enchantaddon/lang/en.json`
```json
{
  "enchantment-enchantaddon-testenchant": "Test Enchant",
  "loretype-enchantaddon": "Enchanting recipe manual. Teaches you how to identify the properties of an enchantment.",
  "ingamediscovery-lore-enchantaddon": "Discovered lore 'My Enchanter's Manual'\r\nPart {0} / {1}\r\n<font size=\"20\">Hit J to open your Journal</font>",
  "lore-enchantaddon-title": "My Enchanter's Manual",
  "lore-enchantaddon-testenchant": "01. Test Enchant",
  "lore-enchantaddon-testenchant2": "02. Test Enchant 2"
}
```

## 9. Test the mod!
Run CakeBuild, and it should output a zipped mod file in your project's `Releases` directory.
Simply paste that into your `VintagestoryData/Mods/` directory, and start up your game. Vintage Story should automatically enable it, and make it available for use in a single player world.

If you have any issues getting it to work, please reach out on the official KRPG Enchantment discord thread in the Vintage Story server, or create a new Issue here at GitHub.
Otherwise, you're ready to upload to the Vintage Story Mod DB site and begin using it on your server! Congratulations!