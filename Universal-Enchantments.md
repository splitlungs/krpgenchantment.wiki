All Enchantments follow the same format
* Code: In-game identifier for the enchantment
* Name: Human Readable identifier. This shows in GUI.
* Power: (int32) Value for the strength of the enchantment.
* Overwrites: Enchantments overwritten during Enchanting. All Enchantments overwrite themselves by default.

***


**Durable**: 
* Code: "durable"
* Name: "Durable"
* Power: (int32) Power 1 provides 20% chance, each level past 1 adds another 10%.
* Effect: Rolls a % chance to negate item damage.

**Reversion**: 
* Code: "reversion"
* Name: "Reversion"
* Power: (int32) Multiplies the amount of durability restored. Default is Power * 1.
* Effect: Restores durability when worn or held in a temporally unstable area every 10s (default).