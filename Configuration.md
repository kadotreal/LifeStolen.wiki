## General Configs

HP - Health settings:
* startHP - When a player first joins a server, the health will be set to this. (Default: **20**)
* returnHP - When a player is unbanned, their health will reset to the set value (Default: **20**)

MaxHP - HP that when reached, the player will not gain anymore health (Default: **120**)

banOnDeath - If set true the player will be banned when they lose all their hearts, if set to false the player will be put in spectator instead. (Default: **true**)

anyDeathRemovesHearts - If set false the player will only lose hearts if another player kills them. (Default: **true**)

publicDeathAnnouncement - The message that appears when player loses all their hearts (**${player}** = Player who died.) (Default: **&4${player} ran out of hearts...**)

clearItemsOnFullDeath - When a player dies and get banned, all the players items will be cleared. Only if banOnDeath is true. (Default: **false**)

dropHeartOnDeath- Heart Item drops when a player dies from a player if anyDeathRemovesHearts is false, or by anything if anyDeathRemovesHearts is true
 (Default: **false**)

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

* messages:
1. outdatedPermissionMessage - Permission needed to see when a version is outdated (Default: **lifestolen.message.outdated**)

*  permissionToDoEverything - The permission someone needs to run all permission based commands. (Default: **lifestolen.***)

# Item Configs

heart - Heart item
* itemName - Item name. (Default: **Heart**)
* itemLore - Item lore. (Default: **This will give you one heart.**)
* isEnabled - Indicates if an item is enabled or disabled. (Default: **true**)
* disabledMessage - Message that appears if this item is disabled (Default: **&cThe heart item is disabled on this server.**)
* item - Item used for hearts (Default: **REDSTONE**)
* haveLimitedUses - When this is enabled, you can use this item a certain amount of times before having to kill players for hearts. (Default: **false**)
* uses - Uses that are allowed if haveLimitedUses is true. (Default: **5**)

reviver - Reviver item
* itemName - Item name. (Default: **Reviver**)
* itemLore - Item lore. (Default: **This will revive someone.**)
* isEnabled - Indicates if an item is enabled or disabled. (Default: **true**)
* disabledMessage - Message that appears if this item is disabled (Default: **&cThe reviver item is disabled on this server.**)
* item - Item used for hearts (Default: **BEACON**)


## Banning Configs
banTime - Ban duration in seconds. (Default: **86400**)\
permBan - Will override the ban time and permanently ban the player. (Default: **false**)\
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

ReviverRecipe - List of items that can be used to make a reviver item in-game
*    Slot1 - First slot in a crafting table to craft a reviver item (Default: **DIAMOND_BLOCK**)
*    Slot2 - Second slot in a crafting table to craft a reviver item (Default: **DIAMOND_BLOCK**)
*    Slot3 - Third slot in a crafting table to craft a reviver item (Default: **DIAMOND_BLOCK**)
*    Slot4 - Fourth slot in a crafting table to craft a reviver item (Default: **EMERALD_BLOCK**)
*    Slot5 - Fifth slot in a crafting table to craft a reviver item (Default: **NETHER_STAR**)
*    Slot6 - Sixth slot in a crafting table to craft a reviver item (Default: **EMERALD_BLOCK**)
*    Slot7 - Seventh slot in a crafting table to craft a reviver item (Default: **OBSIDIAN**)
*    Slot8 - Eighth slot in a crafting table to craft a reviver item (Default: **OBSIDIAN**)
*    Slot9 - Ninth slot in a crafting table to craft a reviver item (Default: **OBSIDIAN**)