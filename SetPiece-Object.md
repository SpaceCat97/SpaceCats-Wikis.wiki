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
    	<td>itemKey</td>
        <td>String</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td>The item to use: modId and itemId - Eg. "minecraft:dirt"</td>
        <td></td>
    </tr>
    <tr>
    	<td>mixAndMatch</td>
        <td>String Array</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Allows for several items in this slot. The string should be an itemKey</td>
        <td></td>
    </tr>
    <tr>
    	<td>mustBeEmpty</td>
        <td>Boolean</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>If true, this slot must be empty to apply the bonus</td>
        <td>false</td>
    </tr>
    <tr>
    	<td>enchantments</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Enchantments-Object">Enchantments Object Array</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>An array of enchantments that should/shouldn't be a part of the armor set</td>
        <td></td>
    </tr>
    <tr>
        <td>tagData</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/TagData-Object">TagData Object</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>An object containing the tags that should the armor should have to be a part of the armor set</td>
        <td></td>
    </tr>
    <tr>
        <td>description</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/TagData-Object">TagData Object</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>If defined, this will replace the default-generated tooltip for a set piece</td>
        <td></td>
    </tr>
</table>

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Armor-Set-Bonuses"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>