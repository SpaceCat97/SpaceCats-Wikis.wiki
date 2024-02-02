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
    	<td>shouldHave</td>
        <td>Boolean</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Should this item have the enchantment (true) or should it not have the enchantment (false). If false, levels will not be checked</td>
        <td>true</td>
    </tr>
    <tr>
    	<td>enchantmentKey</td>
        <td>String</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td>The enchantment to use: modId and enchantmentId - Eg. "minecraft:protection"</td>
        <td></td>
    </tr>
    <tr>
    	<td>minLevel</td>
        <td>Whole Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>What is the minimum level the enchantment can be? If undeclared then the level won't be checked. If you don't declare the maxLevel then a specific level is checked instead of a range</td>
        <td></td>
    </tr>
    <tr>
    	<td>maxLevel</td>
        <td>Whole Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>What is the maximum level the enchantment can be? If you don't declare this value, it will be the same as the minimum level, meaning that the level of the enchantment must be one specific level instead of a range (inclusive of both min and max level)</td>
        <td></td>
    </tr>
</table>

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Armor-Set-Bonuses"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>