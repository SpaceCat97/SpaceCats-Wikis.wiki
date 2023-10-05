Bonus Object

***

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
        <td>The type of bonus to apply - "effect" or "attribute"</td>
        <td></td>
    </tr>
    <tr>
    	<td>name</td>
        <td>String</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td>The key of the effect/value. See this <a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Vanilla-Properties">list</a></td>
        <td></td>
    </tr>
    <tr>
    	<td>value</td>
        <td>Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td><b>Effect</b>: the level of the effect<br><b>Attribute</b>: the amount to add. If an attribute, this can be negative</td>
        <td></td>
    </tr>
    <tr>
    	<td>modifierUUID</td>
        <td>String</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/conditional.png" width="80"></td>
        <td>MUST be defined if "type"="attribute". This must be unique.</td>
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
</table>

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Armor-Set-Bonuses"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>