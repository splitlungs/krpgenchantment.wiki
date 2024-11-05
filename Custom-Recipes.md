**OUTDATED - Will be Updated to 0.5.0 Soon**

How to add new custom recipes or edit existing ones??

You can do this easily by creating your own [Content Mod](https://wiki.vintagestory.at/index.php/Modding:Content_Mods) or by repackaging this mod on your server.

Start by unzipping the krpgenchantment_x.x.x.zip file to a folder. The root should have the `modinfo.json` file in it. Make sure this is in the root of the zip file when you re-zip the mod.

![image](https://github.com/user-attachments/assets/8adc961a-a32d-4331-9e09-8d78e36c0a25)


Simply add your recipe JSON file under the following directory of the mod which will hold the files:
assets\modname\recipes\enchanting-table\

Each recipe must include a Reagent and a Target Ingredient, and may contain any number of Enchantments to output.
Generally, this follows the rules of a Grid Recipe, with a few modifications, as far as Ingredient options go.

Ex Recipe Files (MyCustomRecipe.json):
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
      "code": "mymodid:myitem-*",
      "quantity": 1
    }
  },
  "enchantments": {
    "flaming": 1
  }
}
```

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

Note: You can also change the reagent recipes for your server here as well by going to the grid recipe directory of the mod: `assets/krpgenchantment/recipes/grid/reagent/`

Zip up the mod and place it back in your server's Mods directory, now containing your new custom recipe files.

Finally, you must enable the new content mod in the server's ModConfig file (KRPGEnchantment_Recipe_Config.json)
Ex:
```
"CustomPatches": { "mymod": true, "myothermod": true }
```