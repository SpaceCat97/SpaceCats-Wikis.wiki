# Links

<strong>This mod:</strong><br>
[Curseforge - Forge version](https://curseforge.com/minecraft/mc-mods/custom-villager-trades-forge)<br>
[Curseforge - Fabric version](https://curseforge.com/minecraft/mc-mods/custom-villager-trades-fabric)

<strong>Required Mods:</strong><br>
[Architectury](https://curseforge.com/minecraft/mc-mods/architectury-api)

<strong>Discord:</strong> [Click here](https://discord.gg/R4yaRqr2gN).

***

# Change Log
Click [here](https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Change-Log-(Custom-Villager-Trades)) for the change log.

***
# Notes
- If you have any errors, check out the latest.log - it will tell you what's wrong. I will ask you to check this if you ask me for support, so save yourself a step!
- You can find a list of vanilla trades [here](https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Vanilla-Professions)
- This mod does not give you the option to create trades for villagers who have no profession/unemployed.
- This mod does not increase the number of trades a villager can have.
- Your trade is not guaranteed to appear every time - this is because of the trade pools. You can however remove existing trades.
- If you are unsure what the item ID is, press f3+h ingame to enable tooltips and hover over the item you want to add.
- If you have any problems launching the game with a custom config, please first start the game without a config and see if it goes to the title screen. If it does then your config is not formatted correctly. There will also be an error message in the console/log if it is caused by custom villager trades.
- If you remove a trade that a villager already has, the villager will still keep that trade because it is stored in the NBT.
- The wanderer must have a minimum of 5 "common" and 1 "rare" trades.
- You can see commands and their formatting [here](https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/CVT-Commands)

Need further help? Check out the examples provided, then reach out to me on [discord](https://discord.gg/R4yaRqr2gN).

***

# Feature List
> - A fully customizable trade creation system where you can define basic or advanced trades using JSON.
> Modify trades for any profession using a simple named config file (including the nitwit).
> - You can set "global" trades, these will be applied to any villager that can trade (call the config file "all.json")
> - Trades can be applied based on level.
> - All aspects of the trade can be modified (trade experience, discounts, etc.)
> - Enchantments can be applied to any trade item. This allows for whacky unique items that can't be acquired via normal (vanilla) means.
> - Enchantments can now be randomized in 3 ways, read below.
> - Enchantments can be blacklisted, usable with random enchantment feature.
> - Modded item and block support.
> - Modded profession support - you can add trades to other people's villagers.
> - Remove all vanilla trades - you can do this per-profession.
> - Vanilla wanderer trades can be modified/replaced.
> - Custom potion trades, including random and blacklisted.
> - Custom suspicious stew trades  - CURRENTLY BROKEN
> - Custom treasure map trades (with modded structure support) - CURRENTLY BROKEN
> - Custom tipped arrow trades (with modded potion effect support). Includes random and blacklisted.
> - Custom potions and tipped arrows can be coloured.
> - Custom NBTs (basic and advanced).
> - Mod support.
> - /reloadCVT command to use ingame - EXPERIMENTAL FEATURE
> - /exportCVT command to export available trades - EXPERIMENTAL FEATURE
> - /addCVT command to add new trades ingame - EXPERIMENTAL FEATURE
> - /removeCVT command to remove CVT ONLY trades ingame - EXPERIMENTAL FEATURE

***

# JSON Specification

<table>
	<tr>
    	<th>Field Name</th>
        <th>Data Type</th>
        <th>Required</th>
        <th>Description</th>
        <th>Default Value</th>
    </tr>
    <tr>
    	<td>armorSetName</td>
        <td>String</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td>The display name</td>
        <td></td>
    </tr>
    <tr>
    	<td>performanceMode</td>
        <td>Boolean</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>If true, set only applies to players (faster processing)</td>
        <td>true</td>
    </tr>
    <tr>
    	<td>head</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/SetPiece-Object">SetPiece Object</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Data for the head armor slot</td>
        <td></td>
    </tr>
    <tr>
    	<td>body</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/SetPiece-Object">SetPiece Object</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Data for the body armor slot</td>
        <td></td>
    </tr>
    <tr>
    	<td>legs</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/SetPiece-Object">SetPiece Object</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Data for the legs armor slot</td>
        <td></td>
    </tr>
    <tr>
    	<td>boots</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/SetPiece-Object">SetPiece Object</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Data for the boots armor slot</td>
        <td></td>
    </tr>
    <tr>
    	<td>mainHand</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/SetPiece-Object">SetPiece Object</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Data for the main hand slot (the currently held item)</td>
        <td></td>
    </tr>
    <tr>
    	<td>offHand</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/SetPiece-Object">SetPiece Object</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Data for the off hand slot</td>
        <td></td>
    </tr>
    <tr>
    	<td>additionalSetPieces</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/AdditionalSetPieces-Object">AdditionalSetPieces Object Array</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Data for Curios (forge) or Trinkets (fabric) slots</td>
        <td></td>
    </tr>
    <tr>
    	<td>partialBonusRequiredAmount</td>
        <td>Integer</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/conditional.png" width="80"></td>
        <td>How many pieces of a set need to be required to trigger the partial bonuses? Must be less than the amount of pieces the set has. Condition: is "partialSetBonuses" defined?</td>
        <td></td>
    </tr>
    <tr>
    	<td>partialSetBonuses</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Bonus-Object">Bonus Object Array</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Bonuses to apply when the partial set conditions are met</td>
        <td></td>
    </tr>
    <tr>
    	<td>fullSetBonuses</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Bonus-Object">Bonus Object Array</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td>Bonuses to apply when the set is fully equipped</td>
        <td></td>
    </tr>
    <tr>
    	<td>hideGeneratedTooltip</td>
        <td>Boolean</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Hides the mod-generated tooltop that appears on set items</td>
        <td>false</td>
    </tr>
    <tr>
    	<td>customTooltips</td>
        <td>String Array</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Adds custom lines to the tooltips of items that are a part of this set (normally used alongside "hideGeneratedTooltip")</td>
        <td></td>
    </tr>
</table>

***

# Examples
[All available examples](https://github.com/SpaceCat97/SpaceCats-Wikis/tree/main/ASB)
<br>
- Additional Set Pieces - [link](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/ASB/Example%20-%20additionalSetPieces.json)
- Conditions - [link](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/ASB/Example%20-%20Conditions.json)
- Custom Tooltips - [link](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/ASB/Example%20-%20Custom%20Tooltips.json)
- Hide Bonus Description - [link](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/ASB/Example%20-%20hideBonusDescription.json)
- Immunity - [link](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/ASB/Example%20-%20Immunity.json)


***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>