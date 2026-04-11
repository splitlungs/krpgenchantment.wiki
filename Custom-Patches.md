# OBSOLETE - USE THE [API DOCUMENTATION](https://github.com/splitlungs/krpgenchantment/wiki/API-Documentation#tutorial) FOR VERSION 1.0 OR ABOVE

**UPDATED FOR 0.5.0**

How to add new custom recipes or edit existing ones??

You can do this easily by creating your own [Content Mod](https://wiki.vintagestory.at/index.php/Modding:Content_Mods) or by repackaging this mod on your server.

***

Start by unzipping the krpgenchantment_x.x.x.zip file to a folder. The root should have the `modinfo.json` file in it. Make sure this is in the root of the zip file when you re-zip the mod.

![image](https://github.com/user-attachments/assets/8adc961a-a32d-4331-9e09-8d78e36c0a25)

Simply add your recipe JSON file under the following directory of the mod which will hold the files:
`assets\modname\recipes\enchanting-table\`

There are 2 types of recipes that can be used: Generic and Explicit.
By default, all recipes since version 0.5.0 use Generic recipes.
Generally, Enchanting Recipes follow the rules of a Grid Recipe, with a few modifications, as far as Ingredient options go.

***

**Generic:** Reagents are verified against ValidReagents and PotentialTiers in KRPGEnchantment_Recipe_Config.json. This means that any custom reagents here must have a "potential" attribute to be a valid reagent. The "enchantment" values in these recipes denote the MAXIMUM possible tier that can be processed from the item. You may have any number of possible targets for this enchantment, so long as they have unique ID's in the ingredient list. See example below.

**Ex Generic Recipe Files (MyCustomRecipe.json):**
```
{
  "name": "enchantment-flaming",
  "processingHours": 1,
  "ingredients": {
    "myitem": {
      "type": "item",
      "code": "mymodid:myitem-*",
      "quantity": 1
    },
    "myotheritem": {
      "type": "item",
      "code": "mymodid:myotheritem-*-*",
      "quantity": 1
    }
  },
  "enchantments": {
    "flaming": 5
  }
}
```

***

**Explicit:** Reagents are verified against the EnchantingRecipe by any ingredient labeled "reagent". These reagents do NOT require a "potential" attribute, and the enchantment value in the recipe is the exact tier that will be used during enchanting. 

**Ex Explicit Recipe Files (MyCustomRecipe-WithReagent.json):**
```
{
  "name": "enchantment-flaming",
  "processingHours": 4,
  "ingredients": {
    "reagent": {
      "type": "item",
      "code": "krpgenchantment:reagent-flaming",
      "quantity": 4
    },
    "myitem": {
      "type": "item",
      "code": "mymodid:myitem-*",
      "quantity": 1
    },
    "myotheritem": {
      "type": "item",
      "code": "mymodid:myotheritem-*-*",
      "quantity": 1
    }
  },
  "enchantments": {
    "flaming": 2
  }
}
```

***

Next, you will need to add the EnchantmentBehavior to the item in the `assets/modname/patches/` directory. This will tell Vintage Story to add the KRPG Enchantment code to the item or entity. Details on how to do JSON patching can be found [here](https://wiki.vintagestory.at/index.php/Modding:JSON_Patching).

Item Ex:
```
[
  {
    "op": "addmerge",
    "file": "mymodid:itemtypes/myitem.json",
    "path": "/behaviors",
    "value": [
      {
        "name": "EnchantmentBehavior",
        "properties": {
          "enchantable": true
        }
      }
    ],
    "side": "server"
  }
]
```
Entity Ex:
```
[
  {
    "op": "add",
    "path": "/server/behaviors/-",
    "value": {
      "code": "EnchantmentEntityBehavior"
    },
    "file": "mymodid:entities/myentity.json"
  }
]
```

***

Optional: Add a Lang file entry.
If you created a unique enchantment name, you will need to supply a translation for the GUI to determine which enchanting recipe is being displayed.

**Example:**
Jill decides to make a custom enchantment file, where she has named it `"name": "enchantment-god"`
She will need to supply a name for that enchantment in her mod's language files in the `assets/mymod/lang/` directory.
```
{
    "enchantment-god": "God Enchant"
}
```


***


Zip up the mod and place it back in your server's Mods directory, now containing your new custom recipe files.

Finally, you must enable the new content mod in the server's ModConfig file (KRPGEnchantment_Recipe_Config.json)
Ex:
```
"CustomPatches": { "mymod": true, "myothermod": true }
```