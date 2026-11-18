# Links

<strong>This mod:</strong><br>
[Curseforge - Forge version](https://curseforge.com/minecraft/mc-mods/armor-set-bonuses)<br>
[Curseforge - Fabric version](https://curseforge.com/minecraft/mc-mods/armor-set-bonuses-fabric)

<strong>Required Mods:</strong><br>
[Architectury](https://curseforge.com/minecraft/mc-mods/architectury-api)

<strong>Optional Mods:</strong><br>
[Curios (Forge Only)](https://curseforge.com/minecraft/mc-mods/curios)<br>
[Trinkets (Fabric Only)](https://curseforge.com/minecraft/mc-mods/trinkets)

<strong>Discord:</strong> [Click here](https://discord.gg/R4yaRqr2gN).

[Mod Overview](https://youtu.be/fuZF8ubUlEc)<br>
[Mod Configuration Guide](https://youtu.be/S9aMKXQ2TLo?si=AVsya19lOMSF5utp)
***

# Change Log
Click [here](https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Change-Log-(Armor-Set-Bonuses)) for the change log.

***
# Notes
- All modifierUUIDs must be unique. You can use this website to generate a random one: [https://www.uuidtools.com/minecraft](https://www.uuidtools.com/minecraft)
- As of version 11 of the mod, you can modify the tooltips through translation files. [Example](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/ASB/en_us.json)
- The 'mixAndMatch' field is for you to literally mix and match armor slots for a single set.
- When this mod is first loaded, there will be some examples generated in "config/armorsets" for you to use.
- To register a new armorset, just throw a new file into "config/armorsets" and configure as you please.
- If you have any errors, check out the latest.log - it will tell you what's wrong. I will ask you to check this if you ask me for support, so save yourself a step!

Need further help? Check out the examples provided, then reach out to me on [discord](https://discord.gg/R4yaRqr2gN).

***

# Feature List
> - Default generated armor sets on first load.
> - Any amount of armor sets can be created, with any combination (you don't have to specify ALL armor slots)
> - Multiple set support, a piece of armor can be a part of more than one set
> - "mixAndMatch" armor pieces, you can have a set be completed by multiple items (more below)
> - full and partial set bonuses
> - Tooltips! With shift key interaction
> - Real-time tooltip update, indicating what armor in the set is currently worn
> - Potion effect support
> - Attributes support
> - Mod support for: potions, attributes and items
> - Interaction support with other mobs (attack and interact)
> - Self interaction, apply effects and also apply immunities to effects
> - Dedicated Curios (Forge only) and Trinkets (Fabric only) Support
> - LivingEntity support, any living mob can have the bonuses if they have the requirements. This is disabled when you activate performance mode.
> - Custom tooltips!
> - Conditions: bonuses can be activated based on specified conditions, such as "in water".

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
        <td>Adds custom lines to the tooltips of items that are a part of this set (normally used alongside "hideGeneratedTooltip"). This can be a translation key if you'd like to use your own lang file.</td>
        <td></td>
    </tr>
    <tr>
    	<td>hideCustomTooltipBehindKeybind</td>
        <td>Boolean</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Makes "customTooltips" require the keybind press in order to appear. (1.21.1 onwards)</td>
        <td>false</td>
    </tr>
</table>

***

# Examples
[All available examples](https://github.com/SpaceCat97/SpaceCats-Wikis/tree/main/ASB)
<br>
- Additional Set Pieces - [link](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/ASB/Example%20-%20additionalSetPieces.json)
- Conditions - [link](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/ASB/Example%20-%20Conditions.json)
- Custom Tooltips - [link](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/ASB/Example%20-%20Custom%20Tooltips.json)
- Enchantments - [link](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/ASB/Example%20-%20enchantments.json)
- Hide Bonus Description - [link](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/ASB/Example%20-%20hideBonusDescription.json)
- Immunity - [link](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/ASB/Example%20-%20Immunity.json)
- TagData - [link](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/ASB/Example%20TagData)

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>