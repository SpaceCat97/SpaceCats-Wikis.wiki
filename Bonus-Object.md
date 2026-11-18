# Important notes

- The modifierUUID must be unique, you can use this website to generate one: [https://www.uuidtools.com/minecraft](https://legacy.curseforge.com/linkout?remoteUrl=https%253a%252f%252fwww.uuidtools.com%252fminecraft)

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
        <td>MUST be defined if "type"="attribute". <b>This must be unique.</b></td>
        <td></td>
    </tr>
    <tr>
    	<td>description</td>
        <td>String</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Set a custom tooltip description for the effect. This can be a translation key if you'd like to use your own lang file. If defined as an empty string, the description will not be added to the tooltip</td>
        <td></td>
    </tr>
    <tr>
    	<td>attributeOperation</td>
        <td>Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Change how the attribute is modified.<br>0 = "ADDITION"<br>1 = "MULTIPLY_BASE"<br>2 = "MULTIPLY_TOTAL"</td>
        <td>0</td>
    </tr>
    <tr>
    	<td>interactionType</td>
        <td>String</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Change who the bonus is applied to. Possible values:<br>"self"<br>"attack"<br>"interact"<br>"immunity"<br>"aoe" (not yet implemented).</td>
        <td>Self</td>
    </tr>
    <tr>
    	<td>interactionDuration</td>
        <td>Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Set a custom duration (in ticks), intended for use when the interactionType is not "self".</td>
        <td>300</td>
    </tr>
    <tr>
    	<td>hideBonusDescription</td>
        <td>Boolean</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Hides this bonus entry from the tootip. Useful for secret effects.</td>
        <td>false</td>
    </tr>
    <tr>
    	<td>onlyImmuneToNewEffects</td>
        <td>Boolean</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>If set to true, the armor will only stop new effects applying to the character (meaning you can't remove effects by swapping armor)</td>
        <td>false</td>
    </tr>
    <tr>
    	<td>conditions</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Condition-Object">Condition Object Array</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>In-game conditions that must be met to trigger the bonus</td>
        <td></td>
    </tr>
    <tr>
    	<td>percentageChance</td>
        <td>Whole Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>When applying any bonus you can set it to apply with chance. This number should be between 0 (exclusive) and 100 (exclusive)</td>
        <td>100</td>
    </tr>
    <tr>
    	<td>partialBonusRequiredAmount</td>
        <td>Integer</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/conditional.png" width="80"></td>
        <td>How many pieces of a set need to be required to trigger this partial bonus? Must be less than the amount of pieces the set has. Condition: is this entry a child of "partialSetBonuses"?</td>
        <td></td>
    </tr>
</table>

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Armor-Set-Bonuses"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>