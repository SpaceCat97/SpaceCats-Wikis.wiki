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
    	<td>tin</td>
        <td>Whole Number</td>
        <td>Droprate for tin coins</td>
        <td>0</td>
    </tr>
    <tr>
    	<td>nickel</td>
        <td>Whole Number</td>
        <td>Droprate for nickel coins</td>
        <td>0</td>
    </tr>
    <tr>
    	<td>silver</td>
        <td>Whole Number</td>
        <td>Droprate for silver coins</td>
        <td>0</td>
    </tr>
    <tr>
    	<td>steel</td>
        <td>Whole Number</td>
        <td>Droprate for steel coins</td>
        <td>0</td>
    </tr>
    <tr>
    	<td>bronze</td>
        <td>Whole Number</td>
        <td>Droprate for bronze coins</td>
        <td>0</td>
    </tr>
    <tr>
    	<td>brass</td>
        <td>Whole Number</td>
        <td>Droprate for brass coins</td>
        <td>0</td>
    </tr>
    <tr>
    	<td>osmium</td>
        <td>Whole Number</td>
        <td>Droprate for osmium coins</td>
        <td>0</td>
    </tr>
    <tr>
    	<td>diamond</td>
        <td>Whole Number</td>
        <td>Droprate for diamond coins</td>
        <td>0</td>
    </tr>
    <tr>
    	<td>emerald</td>
        <td>Whole Number</td>
        <td>Droprate for emerald coins</td>
        <td>0</td>
    </tr>
    <tr>
    	<td>ruby</td>
        <td>Whole Number</td>
        <td>Droprate for ruby coins</td>
        <td>0</td>
    </tr>
    <tr>
    	<td>sapphire</td>
        <td>Whole Number</td>
        <td>Droprate for sapphire coins</td>
        <td>0</td>
    </tr>
    <tr>
    	<td>topaz</td>
        <td>Whole Number</td>
        <td>Droprate for topaz coins</td>
        <td>0</td>
    </tr>
    <tr>
    	<td>dropboostHealth</td>
        <td>Whole Number Array</td>
        <td>If healthDroprates are enabled, drop rates will change according to the calculation outlined on the wiki home page. This correlates to the "coinConversionOrder" configuration option</td>
        <td>[20,40,60,80]</td>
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