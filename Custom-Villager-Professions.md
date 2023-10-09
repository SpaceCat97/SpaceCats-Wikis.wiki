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
    	<td>professionName</td>
        <td>String</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td>The non-localised name of the profession. This must be <strong>all lowercase</strong> with <strong>no capitals</strong></td>
        <td></td>
    </tr>
    <tr>
    	<td>blockPOIkey</td>
        <td>Strong</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td>This is the registry key of the block you'd like to use as the workstation. Example: "minecraft:emerald_block"</td>
        <td></td>
    </tr>
</table>

***

# Resource Pack Creation

CVP relies on the use of resource packs, without them the villagers would be untextured and incorrectly named. These resource packs work the same as any other resource pack.

When creating your resource pack you must provide the texture for the villager, and the display name.
- The texture must be the same format as the vanilla villager texture.
- The texture must be stored in: "\assets\spacecatcustomprofessions\textures\entity\villager\profession\professionName"
- The lang file naming is as follows: "entity.minecraft.villager.spacecatcustomprofessions.professionName": "Profession Name"

You can find an example resource pack below.

<strong>Don't forget to enable your resource pack in your game options</strong> - If you are a modpack developer, there are other mods that you can use to create default resource packs that will always apply.

***

# Examples
[All available examples](https://github.com/SpaceCat97/SpaceCats-Wikis/tree/main/CVP)
<br>
- JSON Config - [link](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/CVP/Example%20Profession.json)
- Florist Config - [link](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/CVP/florist.json)
- Florist Resource Pack - [link](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/CVP/Florist%20Resource%20Pack.zip)

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>