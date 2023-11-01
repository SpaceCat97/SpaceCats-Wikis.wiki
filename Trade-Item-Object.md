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
        <td>Eg. <i>minecraft:dirt</i></td>
        <td></td>
    </tr>
    <tr>
    	<td>customName</td>
        <td>String</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>A custom name for the item (not recommended for requests)</td>
        <td></td>
    </tr>
    <tr>
    	<td>amount</td>
        <td>Whole Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td>How many items are in this stack</td>
        <td></td>
    </tr>
    <tr>
    	<td>amountRange</td>
        <td>Whole Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>For any trade item object (offer, request etc.), this will set a maximum limit for the amount number and choose a random value when generated. For example, if amount=1 and amountRange=5 then the final amount will be between 1 (inclusive) and 5 (exclusive)</td>
        <td></td>
    </tr>
    <tr>
    	<td>priceModifier</td>
        <td>Whole Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>This should only be used inside a <i>multiOffer</i> object. It will change the amount of the request item (this can be negative)</td>
        <td></td>
    </tr>
    <tr>
    	<td>priceModifierAdditional</td>
        <td>Whole Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>This should only be used inside a <i>multiOffer</i> object. It will change the amount of the additionalRequest item (this can be negative)</td>
        <td></td>
    </tr>
    <tr>
    	<td>enchantments</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Enchantment-Object">Enchantment Object Array</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>These enchantments will be applied to the object (can apply enchantments to any item)</td>
        <td></td>
    </tr>
    <tr>
    	<td>semiRandomEnchantments</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Enchantment-Object">Enchantment Object Array</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>One of these enchantments will be added to the item. More information on this is available on the enchantment page</td>
        <td></td>
    </tr>
    <tr>
    	<td>blacklistedEnchantments</td>
        <td>String Array</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Enchantment keys, any defined here will stop the random enchantment feature from selecting that enchantment</td>
        <td></td>
    </tr>
    <tr>
    	<td>effects</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Effect-Object">Effect Object Array</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>These effects will be applied to the object. Primarily used for potions</td>
        <td></td>
    </tr>


</table>

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Trade-Object"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>