# Config Specification

<table>
    <tr>
    	<th>Field Name</th>
        <th>Data Type</th>
        <th>Description</th>
        <th>Default Value</th>
    </tr>
    <tr>
    	<td>whitelistedDimensions</td>
        <td>String Array</td>
        <td>A list of dimensions here that you'd like coins to drop in (if whitelisting is enabled). If there is anything in this field, it is automatically enabled. So leave it empty to disable this feature</td>
        <td></td>
    </tr>
    <tr>
    	<td>includedEntities</td>
        <td>String Array</td>
        <td>A list of entities that SHOULD drop loot. Used for entities that do not extend entityLiving. This can also bypass 'onlyHostileDrops'</td>
        <td>[\"minecraft:enderdragon\", \"minecraft:slime\", \"minecraft:shulker\"]</td>
    </tr>
    <tr>
    	<td>blacklistedEntities</td>
        <td>String Array</td>
        <td>A list of entities that SHOULD NOT drop loot. This will bypass 'includedEntities'</td>
        <td></td>
    </tr>
</table>

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Dot-Coin-Mod"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>