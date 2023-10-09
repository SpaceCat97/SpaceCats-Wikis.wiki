# Links

<strong>This mod:</strong><br>
[Curseforge - Forge version](https://curseforge.com/minecraft/mc-mods/custom-professions)<br>
[Curseforge - Fabric version](https://curseforge.com/minecraft/mc-mods/custom-villager-professions-fabric)

<strong>Required Mods:</strong><br>
[Architectury](https://curseforge.com/minecraft/mc-mods/architectury-api)

<strong>Discord:</strong> [Click here](https://discord.gg/R4yaRqr2gN).

***

# Change Log
Click [here](https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Change-Log-(Custom-Villager-Professions)) for the change log.

***
# Notes
- This mod does not add any trades, in order to do that please use my other mod, [Custom Villager Trades](https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Custom-Villager-Trades)
- If your villager has no name, or texture, double check your resource pack is enabled.
- If you have any errors, check out the latest.log - it will tell you what's wrong. I will ask you to check this if you ask me for support, so save yourself a step!

Need further help? Check out the examples provided, then reach out to me on [discord](https://discord.gg/R4yaRqr2gN).

***

# Feature List
> - Register your own profession using simple JSON
> - Register the POI block required for the villager to work at using any available vanilla or modded block
> - Resource pack support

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