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
        <td>Possible Values:<br>"inLava"<br>"inRain"<br>"inWater"<br>"onBlock"<br>"isUsingMainHand"<br>"isUsingOffHand"<br>"inBiome" - This is not available in 1.16.5<br>"timeRange"<br>"moonPhase"<br>"inDimension"<br>"onFire"<br>"isRiding"<br>"yLevelRange"<br>"healthRange"<br>"hotkeyActive" This is only available in 1.21.1</td>
        <td></td>
    </tr>
    <tr>
    	<td>inverted</td>
        <td>Boolean</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>If set to true, the bonus will apply when the condition is NOT met</td>
        <td>false</td>
    </tr>
    <tr>
        <td>tooltipDescription</td>
        <td>String</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Specifically override the conditions text with your own string/translation key.</td>
        <td></td>
    </tr>
    <tr>
    	<td>extra</td>
        <td>String</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/conditional.png" width="80"></td>
        <td>If "type"="onBlock" then you must specify the block key (or tag key, prefixed with "#") in this field (eg. "minecraft:iron_block" or "#minecraft:dirt")<br><br>If "type"="inBiome" then you must specify the biome key in this field (eg. minecraft:plains) OR tag (eg: #forge:is_forest, #c:forest)<br><br>If "type"="inDimension" then you must specify the dimension key in this field (eg. minecraft:overworld)<br><br>If "type"="timeRange" then you must specify the time range in ticks, using a comma to separate them. Make sure there are no spaces. (eg. "0,10000")<br><br>If "type"="moonPhase" then you must specify one of the following:<br> - full<br> - waninggibbous<br> - lastquarter<br> - waningcresent<br> - new<br> - waxingcresent<br> - firstquarter<br> - waxinggibbous<br><br>If "type"="yLevelRange" then you must specify the upper and lower Y level value in this field, using a comma to separate them ("y1,y2")<br><br>If "type"="healthRange" then you must specify the upper and health value in this field, using a comma to separate them ("x,y")<br><br>If "type"="hotkeyActive" then you must specify the either "primary" or "secondary" to be used as a keybind, this is only available in 1.21.1<br><br></td>
        <td></td>
    </tr>
</table>

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Bonus-Object"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>