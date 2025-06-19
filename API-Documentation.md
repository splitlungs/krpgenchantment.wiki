KRPG Enchantment features an API available through the Vintagestory CoreAPI interface. This is intended to serve as a platform for other modders to add or modify their own Enchantments. This page will serve as a command reference and setup guide for those who wish to use the KRPG Enchantment API. Coding experience is required to use this.

# Reference
The API is broken down into 3 parts: Client, Core, and Server. You can find their source code [here](https://github.com/splitlungs/krpgenchantment/tree/master/krpgenchantment/src/API).
Accessing the API is available to all of your mods once it's a code dependency as `ICoreAPI.EnchantAccessor()`. Whichever version of ICoreAPI you access will automatically give you the proper interface for EnchantmentAccessor (Client, Core, Server).

# Setup
1. Setup 

