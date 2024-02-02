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
    	<td>type</td>
        <td>String</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td>Possible Values:<br>"inLava"<br>"inRain"<br>"inWater"<br>"onBlock"<br>"isUsingMainHand"<br>"isUsingOffHand"<br>"inBiome"</td>
        <td></td>
    </tr>
    <tr>
    	<td>extra</td>
        <td>String</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/conditional.png" width="80"></td>
        <td>If "type"="onBlock" then you must specify the block key in this field (eg. minecraft:dirt)<br>If "type"="inBiome" then you must specify the biome key in this field (eg. minecraft:plains)</td>
        <td></td>
    </tr>
</table>

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Bonus-Object"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>