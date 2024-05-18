# Change Log

<table>
  <tr>
    <th>Current Mod Version:</th>
    <td>15.3</td>
  </tr>
  <tr>
    <th>Current Minecraft Version(s):</th>
    <td>1.19.2</td>
  </tr>
  <tr>
    <th>LTS Minecraft Version(s):</th>
    <td>N/A</td>
  </tr>
</table>
<i>"LTS" means "Long Term Support" - these versions will be maintained for bugfixes, but may not contain the latest features.</i>

***

### V18 <sub>(1.20, 1.19.2)</sub>
> Rebuilt wallet GUI build process to support modularity<br>
> Optimizations across the board<br>
> Added move buttons to wallet GUI<br>
> Added key binding for wallet GUI visibility<br>
> Added clientShowWallet config option, controlled by wallet visibility key binding<br>
> Added walletDisplay config option, you can choose what the wallet should show. Options: "coins", "tokens", "autopickup" "movebuttons"<br>
> Added advanced coin conversion features, you can now choose the order conversion for coins. Default is copper > iron > gold > platinum<br>
> Tokens can now be stored in the wallet (config option).<br>
> Changed text display for the wallet.<br>
> Added full translation file support.<br><br>
> Added coins:<br>
> - tin<br>
> - nickel<br>
> - silver<br>
> - steel<br>
> - bronze<br>
> - brass<br>
> - osmium<br>
> - diamond<br>
> - emerald<br>
> - ruby<br>
> - sapphire<br>
> - topaz<br>
> <br>
> Added config options for all the newly added coins.<br>
> Added config option "coinConversionOrder". This allows you to define what order the coins should convert in. Possible values: copper, iron, gold, platinum, tin, nickel, silver, steel, bronze, brass, osmium, diamond, emerald, ruby, sapphire, topaz<br>
> Added config option "dropboostHealth". This array should have the same number of entries as "coinConversionOrder", if it does not, the healthDropRates feature will be disabled. Each number represents a boundary for the health. If the entitys health is in the bounds then the coin that then number correlates to will be more likely to drop.<br>
> Removed config options copperDropboostHealth, ironDropboostHealth, goldDropboostHealth, platinumDropboostHealth
> <br>
> These have been replaced by a new config item called "dropboostHealth" which works the same way, except supports all coins depending what you have configured.<br>
> Renamed the original "Silver" coin to "Iron". You will not lose your coins.<br>
> Reworked loot system to work with any of the new coins, according to "coinConversionOrder" config.<br>
> Fixed mixin minversion log error.<br>

### V17 <sub>(1.20, 1.19.2)</sub>
> Fixed disabled wallents for servers<br>
> Fixed coin pickup when wallets are disabled<br>
> Removed moving wallet GUI feature<br>
> Fixed wallet GUI snapping (AT LAST!)<br>
> Added config options walletGuiPos and walletGuiAxis (default is middle left)

### V16 <sub>(1.20)</sub>
> Ported to 1.20

### V15.3 <sub>(1.19.2)</sub>
> Fixed auto pickup not working on servers<br>
> Fixed auto pickup config not being interpreted correctly on servers

### V15.2 <sub>(1.19.2)</sub>
> Small code cleanup<br>
> Fixed coins dissapearing, caused by the null pointer fix in 19.15.1

### V15.1 <sub>(1.19.2)</sub>
> Fixed null pointer when player drops wallet coins

### V15 <sub>(1.19.2)</sub>
> Removed advancements<br>
> Changed how coins are dropped to fix compatibility issues (gravestone mods)<br>
> Fixed "dropCoinsOnPlayerDeath" to work if set to false<br>
> Fixed dupe issue<br>
> Fixed chest loot generation ignoring config setup for forge<br>
> Code cleanup<br>
> Added new config option: "lootFromSpawnerEntities" - Should coins drop for entities that spawn from a spawner? Default = true. (I recommend generating a new config and copying over your old config properties)<br>

### V14.1 <sub>(1.19.2)</sub>
> Fixed server crash<br>
> Fixed generateChestLoot config option<br>
> Fixed enableCoinDrops config option

### V14 <sub>(1.19.2)</sub>
> Added unobtainable token. Intended for unique rewards, quests etc<br>
> Removed the coin bags and purses due to the addition of pouches in minecraft<br>
> Added "walletEnabled" field, which will synchronize across different servers. Warning! If you disable coin wallets and re-enable them after playing, there is a chance your game will not remember what was in the wallet previously<br>
> Fixed duplication glitch with wallet<br>
> Auto pickup can now be disabled on servers. If it is enabled, clients have an ingame option to turn off auto pickup<br>
> Added /currency and /pay commands, supports admin privelages (op)<br>
> Fixed "includedEntities" and "blacklistedEntities" fields to take key instead of name

### V13.1 <sub>(1.16.5, 1.18.2, 1.19.2)</sub>
> This version SHOULD fix the respawn issue
> Updated to 1.19.2

### V13 <sub>(1.16.5, 1.18.2)</sub>
> Added /payCoins command. Send coins to another player without dropping them<br>
> Added /currency command. If you have cheats enabled, you can set the amount of money you have in a player's wallet<br>
> Added a creative-only token item (intended as a limited currency, or quest reward)<br>
> Fixed multiplayer coin storage issues. If you run on a server you may find that wallets are a bit mixed up (or completely incorrect)<br>
> Fixed coin sync for player death and transferring across dimensions (on player cloning)<br>
> Fixed null error on clientside coin sync

### V12 <sub>(1.16.5, 1.18.2)</sub>
> Added coin slots to GUIs. It can be dragged and dropped wherever you like. Please note, it is by design that the coin slots are not visible in creative<br>
> - Left click to withdraw 32, shift + left click to withdraw 64, right click to withdraw 1
> - Deposit by placing the coins in to the slots with mouse
> - Limit of 999 per slot
> - No auto conversion
>
> Auto pickup now goes straight to slots. This can be disabled in config<br>
> Position of GUI is remembered in config (across worlds)<br>
> Added "maxWalletSlotsize" config option. This is for the coin slots that appear in every gui<br>
> Added drop coins on death config option.Added "dimension whitelist" config option, if enabled then coins will only drop in configured dimensions<br>
> Removed bag auto-pickup feature. Bags are simply for decorative purposes now (they will still hold coins etc)<br>
> Disabled curios API integration for autopickup and keybind. (I left the datapack file so you can still wear them in the curios slot). My reasoning for this is because it is redundant now. Also I had a bug with keybinds that was seemingly impossible to work out<br>
> Fixed a few config errors (reported from log)<br>
> Updated advancements<br>
> Changed how coins are registered to better work with the way 1.18.2 handles registering (apparently registries freeze)

### V11.1 <sub>(1.16.5, 1.17.1, 1.18.2)</sub>
> Fixed serverside crashes
> Released to 1.18.2

### V11 <sub>(1.16.5, 1.17.1)</sub>
> WARNING - Coin purses may lose their contents. Be sure to back up<br>
> You can now disable coin conversion. To do this, set "conversionRate" config option to 0<br>
> Specific coins can now be disabled. There is a config option for each coin
> - If a coin is disabled, it will be skipped when converting a coin up/down
> - For example, if gold is disabled, converting iron coins will go straight to platinum and vice-versa
> - WARNING: Disabling coins will remove it from the loot table, changing the loot weights. Be sure to test and modify them accordingly
>
> Fixed data not actually getting sent across the network<br>
> Fixed coin disabling throwing error (caught it before release woo!)<br>
> Added a keybind to access the pouch when it is in curios slot (default = B)<br>
> Cleaned up a lot of code<br>

### V10 <sub>(1.16.5, 1.17.1)</sub>
> Fixed chests dropping coins when they shouldn't<br>
> Fixed bug causing includedEntities and blacklistedEntities not working<br>
> Fixed typo in config<br>
> Gave the loot pool a name so it doesn't cause errors with other mods<br>
> Curios now works with this version

### V9 <sub>(1.16.5, 1.17.1)</sub>
1.16.5 Version Changes:
> Updated to forge 1.16.5-36.2.2, this meant remapping a load of stuff<br>
> Changed required forge version (36.2 and up)

Global changes:
> Added "random extra drops" feature. This includes 2 new config options:
> - shouldDropRandomExtra: Should there be a chance for extra coins to be dropped per-entity?
> - dropExtraLimit: The maximum extra coins that can be dropped
>
> Added "chest loot" feature. This also includes 2 new config options:
> - generateChestLoot: When true, coins will also be added to chest loot (using the same weights defined in config)
> - chestLootLimit: The maximum amount of coins that COULD be added to chest loot

### V8 <sub>(1.16.5, 1.17.1)</sub>
> Removed console spam<br>
> Updated to 1.17 (this version does not support Curios)

### V7 <sub>(1.16.5)</sub>
> Added Curios support<br>
> Rewrote auto pickup to support this change

### V6 <sub>(1.16.5)</sub>
> THIS IS A BIG CHANGE THAT WILL AFFECT EXISTING SAVES, SEE BOTTOM OF THIS CHANGE LOG ENTRY<br>
> New textures, many thanks to iiAMRonin<br>
> Change recipes for bag and purse<br>
> Added new config options<br>
> minimumHealthDroprateMultiplier - this is the minimum health required for an entity to have for it to drop multiple coins. By default it is 20 (10 hearts). If the health goes over this number then it will drop this value/2 (closest to the lowest 10) coins<br>

> Coin drop rarities can be affected by the entity health. By default this is disabled. How does this work?
> The mob health is checked with the config options you can set
> - Depending what the healthBoost value qualifies for, will decide on the weights:
> - Copper - no change
> - Iron - Copper rate is decreased, iron is increased
> - Gold - Copper and iron rate is decreased, gold is increased
> - Diamond - All rates are decreased, apart from diamond which is increased

> The modifier used for rates to change is the mob health is divided by 10 and rounded down to the neareast multiple of 10. For example:
> - A mob with 32 health would increase iron drop rate by 3 and decrease copper by 3
> - A mob with 78 health would increase gold drop rate by 7 and decrease lower ones by 7
> - A mob with 125 health would increase diamond drop rate by 12 and decrease lower ones by 12
> - These numbers are experimental, you may need to adjust drop rates to find the "sweet spot"

> Finally worked out auto coin pickup with the bags<br>
> Coins will now be automatically put in to the left-most bag in the hotbar. Bags MUST be in the hotbar to pick up coins

<strong>WARNING - This update WILL clear out your coin bags, I had to rewrite a load of code to make it work and that meant that the items inside the coin bags > are stored differently. Before updating, tell your players to take their coins out of the bags.</strong>


### V5.3 <sub>(1.16.5)</sub>
> Removed the 1 line of code that spams the console<br>
> Removed coin trades. Instead use my other mod, Custom Villager Trades<br>
> Modified config

### V5.2 <sub>(1.16.5)</sub>
> Fixed coin bag issue. Added coin purse too<br>
> Renamed iron and diamond coin to silver and platinum

### V5.1 - HOTFIX <sub>(1.16.5)</sub>
> Disabled coin bag until I work out what is causing the duplicate inventories

### V5 <sub>(1.16.5)</sub>
> Fixed coin config file typo (just a coin typo, doesn't change gameplay in any way)<br>
> Stopped client methods running on server<br>
> Fixed server crashes caused by the mob death event injector<br>
> Changed exchange value of coins, it now only takes 10 coins to get the next tier up<br>
> Converted coins are now thrown where the player is looking when right clicked<br>
> Changed tooltips<br>
> You can now shift-right-click to convert a coin to 10 of the tier below it<br>
> Coin conversion rates are now configurable! This is designed to work with server configurations (servers will send the conversion rate to clients, no need to worry about people cheating) <br>
> If you don't have enough coins to convert, a chat message now pops up<br>
> You can no longer craft coins to get the tier below, you must shift-right-click

### V4 <sub>(1.16.5)</sub>
> The way that coin loot is generated has been completely reworked<br>
> Config file now has a lot more options:
> - Enable coin drops from entity death
> - Set only hostile monsters to drop coins
> - You can change the coin drop rates yourself (these rates are NOT specific to entities)
> - You can change the looting enchantment bonus rate
> - You can specify specific entities to drop coins, useful for also bypassing the hostile drops
> - You can specify specific entities that you do not want to drop loot (induvidually)

### V3 <sub>(1.16.5)</sub>
> Improved coin textures<br>
> Added villager trading<br>
> Added config file (to enable/disable villager trading)<br>
> Reworked drop rates, now affected by looting

### V2 <sub>(1.16.5)</sub>
>  Fixed drop tables so that only things killed by the player drops coins (instead of anything that has a loot table)

### V1 <sub>(1.16.5)</sub>
> First release!

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Dot-Coin-Mod"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>