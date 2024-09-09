# Links

<strong>This mod:</strong><br>
Not released yet

<strong>Required Mods:</strong><br>
[Architectury](https://curseforge.com/minecraft/mc-mods/architectury-api)

<strong>Discord:</strong> [Click here](https://discord.gg/R4yaRqr2gN).

***

# Change Log
Click [here](https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Change-Log-(Occupations)) for the change log.

***

Need further help? Check out the examples provided, then reach out to me on [discord](https://discord.gg/R4yaRqr2gN).

***

# Feature List
> - Each player can choose their own occupations from a list
> - Completing your quota gives you rewards
> - The more you work, the more your occupation levels up
> - In-depth configuration options to help modpack-makers fine-tune and balance gameplay
> - Cobblemon support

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
    	<td>progressionType</td>
        <td>String</td>
        <td>How should the player level up their occupation?<br>jobLevel - use the built-in occupation experience system<br>xpPayment - the player pays for levels using their experience bar</td>
        <td>jobLevel</td>
    </tr>
    <tr>
    	<td>maxProgressionLevel</td>
        <td>Whole Number</td>
        <td>The maximum level an occupation can reach</td>
        <td>50</td>
    </tr>
    <tr>
    	<td>loseProgressionOnJobQuit</td>
        <td>Boolean</td>
        <td>If true, the player will lose any quota, job level and job experience earned</td>
        <td>true</td>
    </tr>
    <tr>
    	<td>maximumJobCount</td>
        <td>Whole Number</td>
        <td>The maximum number of occupations the player can have at one time</td>
        <td>3</td>
    </tr>
    <tr>
    	<td>chat</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Chat-Object">Chat Object</a></td>
        <td>An object containing settings directly related to chat</td>
        <td></td>
    </tr>
    <tr>
    	<td>jobs</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Chat-Object">Job Object</a></td>
        <td>An object containing settings directly related to jobs</td>
        <td></td>
    </tr>
</table>

***

# Examples
[All available examples](https://github.com/SpaceCat97/SpaceCats-Wikis/tree/main/Occupations)
<br>
- Default Config - [link](https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/Occupations/occupations.json)

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>