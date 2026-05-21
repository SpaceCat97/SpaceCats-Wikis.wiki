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
    	<td>enchantmentKey</td>
        <td>String</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td>Eg. <i>minecraft:swiftness</i></td>
        <td></td>
    </tr>
    <tr>
    	<td>enchantmentLevel</td>
        <td>Whole Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td>The level of the enchantment to apply to the item. <b>This can be random by setting the value to -1. Below 1.21 only</b></td>
        <td></td>
    </tr>
    <tr>
    	<td>minEnchantmentLevel</td>
        <td>Whole Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td>The minimum level of the enchantment to apply to the item. <b>1.21.1 Only</b></td>
        <td></td>
    </tr>
    <tr>
    	<td>maxEnchantmentLevel</td>
        <td>Whole Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>This sets an upper limit for the random enchantment level feature</td>
        <td>3</td>
    </tr>
</table>

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Trade-Item-Object"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>