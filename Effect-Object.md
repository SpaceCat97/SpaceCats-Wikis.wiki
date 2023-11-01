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
    	<td>effectKey</td>
        <td>String</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td>Eg. <i>minecraft:slow_falling</i></td>
        <td></td>
    </tr>
    <tr>
    	<td>duration</td>
        <td>Whole Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>In ticks (20 ticks = 1 second)</td>
        <td>300</td>
    </tr>
    <tr>
    	<td>level</td>
        <td>Whole Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Must be greater than 0</td>
        <td>1</td>
    </tr>
    <tr>
    	<td>isVisible</td>
        <td>Boolean</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>If false, the effect will be invisible to the player (not recommended)</td>
        <td>true</td>
    </tr>
    <tr>
    	<td>potionKey</td>
        <td>String</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/conditional.png" width="80"></td>
        <td>Only required if the item is "minecraft:tipped_arrow"</td>
        <td>minecraft:empty</td>
    </tr>
    <tr>
    	<td>blacklistedPotionKeys</td>
        <td>String Array</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Any entries here will stop the effect being selected when randomly generated</td>
        <td></td>
    </tr>
</table>

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Trade-Item-Object"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>