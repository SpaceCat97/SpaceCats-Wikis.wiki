# Links

<strong>This mod:</strong><br>
[Curseforge - Forge version](https://curseforge.com/minecraft/mc-mods/dotcoin-mod)<br>
[Curseforge - Fabric version](https://curseforge.com/minecraft/mc-mods/dot-coin-mod-fabric)

<strong>Required Mods:</strong><br>
[Architectury](https://curseforge.com/minecraft/mc-mods/architectury-api)

<strong>Discord:</strong> [Click here](https://discord.gg/R4yaRqr2gN).

***

# Change Log
Click [here](https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Change-Log-(Dot-Coin-Mod)) for the change log.

***
# Notes
- You can disable specific coins. If a coin is disabled, it will be skipped when converting a coin up/down. For example, if gold is disabled, converting iron coins will go straight to platinum and vice-versa.
- WARNING: Disabling coins will remove it from the loot table, changing the loot weights. Be sure to test and modify them accordingly.
- <strong>Server admin note:</strong> I have implemented a custom packet that will tell the client what the conversion rate is when they join the server. This should stop any cheaters from overcoming the limit and putting their own configured rate in. If you find someone exploiting this please let me know and provide as much info as possible.

Need further help? Check out the examples provided, then reach out to me on [discord](https://discord.gg/R4yaRqr2gN).

***

# Feature List
> - Copper, Silver, Gold and Platinum coins that can be dropped from any living thing.
> - A bag and purse to store the coins in.
> - Modded mobs support (the mod entities must extend LivingEntity).
> - Extended mod support through configuration.
> - A wide range of configuration options for you to fine-tune this mod to best suit the theme and gameplay.
> - Curios slot support. Auto pickup no longer uses curios, no keybinds any more either.
> - Chest loot support (with configurable amounts).
> - Coin conversion can be disabled.
> - A special coin inventory! This 'wallet' should be accessible from any inventory. It can be moved on screen too.
> - Auto coin pickup that deposits straight in to the wallet.


***
## Inventory Coin Slots (Wallet)
As of version 12, there is a wallet accessible through almost any gui/inventory.

Please note, it is by design that the coin slots are not visible in creative.

How to use:
* Left click to withdraw 32, shift + left click to withdraw 64, right click to withdraw 1
* Deposit by placing the coins in to the slots with mouse.

There is a limit of 999 per slot (configurable) - No auto conversion

Auto pickup now goes straight to slots. This can be disabled in config.

Position of GUI is remembered in config (across worlds).

***

## Drop Rates
Coin drop rates are easily configurable and can be changed in the config file. Here are the default values:
> Copper coin - 65%<br>
> Silver coin - 24%<br>
> Gold coin - 8%<br>
> Platinum coin - 1%

The rarity does not change according to the entity it is dropped from. This means that both a zombie and ender dragon have a 1% chance of dropping the platinum coin.

However, the amount of health the entity has will affect the amount of coins dropped. By default the amount of coins dropped is the entity health / 20 (plus any looting enchantments).
<strong>Example:</strong> If a mob has 40 health, it will drop 2 coins (40 / 20 = 2).

***

## Conversion Rates
By default, this is the conversion rate for each coin. This can be changed in the config file.
> 10 copper coins are equal to 1 silver coin.<br>
> 10 silver coins are equal to 1 gold coin.<br>
> 10 gold coins are equal to 1 platinum coin.

<strong>To convert the coins to the next level:</strong> Hold the stack in your hand and right click it (must be in survival).
<strong>To convert the coins to their previous level:</strong> Hold the stack in your hand and shift + right click.

Coin conversion can be disabled by setting the "conversionRate" option to 0.

You can also disable specific coins. If a coin is disabled, it will be skipped when converting up/down.
> For example, if gold is disabled then an iron coin would convert straight to platinum (and vice-versa).

WARNING: Disabling specific coins will remove them from the loot table, changing the loot weights. Be sure to test and modify the weights accordingly.

<i>Server admin note: I have implemented a custom packet that will tell the client what the conversion rate is when they join the server. This should stop any cheaters from overcoming the limit and putting their own configured rate in. If you find someone exploiting this please let me know and provide as much info as possible. I'll do my best to fix it!</i>

***
## Config Notes
### minimumHealthDroprateMultiplier
This is the minimum health required for an entity to have for it to drop multiple coins. By default it is 20 ( each number is half a heart, so 20 = 10 hearts). Here is the math:
> If the mob health is greater than minimumHealthDroprateMultiplier:<br>
> Coins dropped = minimumHealthDroprateMultiplier / 2<br>
> Coins dropped will then get rounded to the lowest multiple of 10.<br>
> If the mob health is less than minimumHealthDropRateMultiplier: One coin will be dropped.

### Coin drop rarities
These can be affected by the entity health. By default this is <strong>disabled</strong>.
The mob health is checked with whatever config options you set.
Depending on the <i>healthBoost</i> value, it will decide on the weights for the coin drop rates:
* Copper - no change
* Silver - Copper rate is decreased, silver is increased
* Gold - Copper and silver rate is decreased, gold is increased
* Platinum - All rates are decreased, apart from platinum which is increased.

Here is the math:
> The mob health is compared to the healthBoost value, this determines what kind of coin it is more likely to drop.<br>
> (Mob health / 10), this value is then rounded down to the nearest multiple of 10.<br>
> Examples (using the default configuration):<br>
> * A mob with 32 health would increase iron drop rate by 3 and decrease copper by 3.<br>
> * A mob with 78 health would increase gold drop rate by 7 and decrease lower ones by 7.<br>
> * A mob with 125 health would increase diamond drop rate by 12 and decrease lower ones by 12.

Please note that the coin drop rarity feature is an experimental feature and will need to be tested if you change the values. The default numbers are experimental.

***

# Config Specification

<table>
    <tr>
    	<th>Field Name</th>
        <th>Data Type</th>
        <th>Description</th>
        <th>Default Value</th>
    </tr>
    <tr>
    	<td>coinConfig</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/CoinConfig-Object">CoinConfig Object</a></td>
        <td>An object containing settings directly related to coins</td>
        <td></td>
    </tr>
    <tr>
    	<td>loot</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Loot-Object">Loot Object</a></td>
        <td>An object containing settings directly related to loot</td>
        <td></td>
    </tr>
    <tr>
    	<td>entities</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Entities-Object">Entities Object</a></td>
        <td>An object containing settings directly related to entities</td>
        <td></td>
    </tr>
    <tr>
    	<td>gui</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Gui-Object">GuiObject</a></td>
        <td>An object containing settings directly related to the gui</td>
        <td></td>
    </tr>
</table>

***

# Examples
[All available examples](https://github.com/SpaceCat97/SpaceCats-Wikis/tree/main/DCM)
<br>
- Default Config - [link](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/DCM/dcm.json)

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>