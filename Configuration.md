## General Configs
returnHP - When a player is unbanned, their health will reset to the set value (Default: **20**)\
MaxHP - HP that when reached, the player will not gain anymore health (Default: **120**)\
banOnDeath - If set true the player will be banned when they lose all their hearts, if set to false the player will be put in spectator instead. (Default: **true**)

# Permission Configs

permissions - List of command permissions that you can change
* sethealth:
1.    permission - The permission someone needs to run this command. (Default: **lifestolen.sethealth**)
2.    permission-message - The message that shows when someone tries to run a command with the incorrect permissions. (Default: **&f[&cLifeStolen&f] You don't have permission to use this command.**)
*  addhealth:
1.    permission - The permission someone needs to run this command. (Default: **lifestolen.sethealth**)
2.    permission-message - The message that shows when someone tries to run a command with the incorrect permissions. (Default: **&f[&cLifeStolen&f] You don't have permission to use this command.**)
*  removehealth:
1.    permission - The permission someone needs to run this command. (Default: **lifestolen.removehealth**)
2.    permission-message - The message that shows when someone tries to run a command with the incorrect permissions. (Default: **&f[&cLifeStolen&f] You don't have permission to use this command.**)
*  resethp:
1.    permission - The permission someone needs to run this command. (Default: **lifestolen.resethealth**)
2.    permission-message - The message that shows when someone tries to run a command with the incorrect permissions. (Default: **&f[&cLifeStolen&f] You don't have permission to use this command.**)
*  giveheart:
1.    permission - The permission someone needs to run this command. (Default: **lifestolen.giveheart**)
2.    permission-message - The message that shows when someone tries to run a command with the incorrect permissions. (Default: **&f[&cLifeStolen&f] You don't have permission to use this command. You will have to craft a heart.**)
*  reload:
1.    permission - The permission someone needs to run this command. (Default: **lifestolen.reload**)
2.    permission-message - The message that shows when someone tries to run a command with the incorrect permissions. (Default: **&f[&cLifeStolen&f] You don't have permission to use this command.**)
*  permissionToDoEverything - The permission someone needs to run all permission based commands. (Default: **lifestolen.***)

# Item Configs

heart - Heart item
* isEnabled - Indicates if an item is enabled or disabled. (Default: **true**)
* disabledMessage - Message that appears if this item is disabled (Default: **&cThe heart item is disabled on this server.**)
* item - Item used for hearts (Default: **REDSTONE**)

## Banning Configs
banTime - Ban duration in seconds. (Default: **86400**)\
banReason - The ban message. (Default: **&4You ran out of hearts.**)\
kickMessage - Kick message for when you get banned. (Default: **&4You ran out of hearts...**)

## Crafting Configs
HeartRecipe - List of items that can be used to make a heart item in-game
*    Slot1 - First slot in a crafting table to craft a heart item (Default: **REDSTONE_BLOCK**)
*    Slot2 - Second slot in a crafting table to craft a heart item (Default: **REDSTONE_BLOCK**)
*    Slot3 - Third slot in a crafting table to craft a heart item (Default: **REDSTONE_BLOCK**)
*    Slot4 - Fourth slot in a crafting table to craft a heart item (Default: **REDSTONE_BLOCK**)
*    Slot5 - Fifth slot in a crafting table to craft a heart item (Default: **ENCHANTED_GOLDEN_APPLE**)
*    Slot6 - Sixth slot in a crafting table to craft a heart item (Default: **REDSTONE_BLOCK**)
*    Slot7 - Seventh slot in a crafting table to craft a heart item (Default: **AIR**)
*    Slot8 - Eighth slot in a crafting table to craft a heart item (Default: **REDSTONE_BLOCK**)
*    Slot9 - Ninth slot in a crafting table to craft a heart item (Default: **AIR**)