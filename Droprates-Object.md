# Config Specification

<table>
    <tr>
    	<th>Field Name</th>
        <th>Data Type</th>
        <th>Description</th>
        <th>Default Value</th>
    </tr>
    <tr>
    	<td>enableHealthDroprates</td>
        <td>Boolean</td>
        <td>Should the entity health affect the rarity of coins?</td>
        <td>false</td>
    </tr>
    <tr>
    	<td>minimumHealthDroprateMultiplier</td>
        <td>Whole Number</td>
        <td>The minimum amount of health required for more coins to drop. If the health goes over this number then it will drop this value/2 (closest to the lowest 10) coins</td>
        <td>20</td>
    </tr>
    <tr>
    	<td>copper</td>
        <td>Whole Number</td>
        <td>Droprate for copper coins</td>
        <td>80</td>
    </tr>
    <tr>
    	<td>iron</td>
        <td>Whole Number</td>
        <td>Droprate for iron coins</td>
        <td>10</td>
    </tr>
    <tr>
    	<td>gold</td>
        <td>Whole Number</td>
        <td>Droprate for gold coins</td>
        <td>4</td>
    </tr>
    <tr>
    	<td>platinum</td>
        <td>Whole Number</td>
        <td>Droprate for platinum coins</td>
        <td>1</td>
    </tr>
    <tr>
    	<td>copperDropboostHealth</td>
        <td>Whole Number</td>
        <td>If the health is between 0 and this number (and healthDroprates are enabled), drop rates will not change</td>
        <td>20</td>
    </tr>
    <tr>
    	<td>ironDropboostHealth</td>
        <td>Whole Number</td>
        <td>If the health is between copperCoinHealthBoost and this number (and healthDroprates are enabled), an iron coin is more likely to drop</td>
        <td>20</td>
    </tr>
    <tr>
    	<td>goldDropboostHealth</td>
        <td>Whole Number</td>
        <td>If the health is between ironCoinHealthBoost and this number (and healthDroprates are enabled), a gold coin is more likely to drop</td>
        <td>60</td>
    </tr>
    <tr>
    	<td>platinumDropboostHealth</td>
        <td>Whole Number</td>
        <td>If the health is greater than this number (and healthDroprates are enabled), a platinum coin is more likely to drop</td>
        <td>80</td>
    </tr>

    <tr>
    	<td>lootingBonusMax</td>
        <td>Whole Number</td>
        <td>Maximum bonus affected by the looting enchantment</td>
        <td>1</td>
    </tr>
    <tr>
    	<td>shouldDropRandomExtra</td>
        <td>Boolean</td>
        <td>Should the mod drop a random amount of extra coins?</td>
        <td>false</td>
    </tr>
    <tr>
    	<td>dropExtraLimit</td>
        <td>Whole Number</td>
        <td>If shouldDropRandomExtra=true, what is the limit for amount of coins dropped?</td>
        <td>3</td>
    </tr>
</table>

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Loot-Object"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>