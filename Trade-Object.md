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
    	<td>offer</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Trade-Item-Object">Trade Item Object</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/conditional.png" width="80"></td>
        <td>The item that will be given to the player when traded. This must always be provided unless you are using "multiOffer"</td>
        <td></td>
    </tr>
    <tr>
    	<td>multiOffer</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Trade-Item-Object">Trade Item Object Array</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>If this is defined it will replace the "offer" object above. This is an array of "Trade Objects" and the mod will choose from one of these when generating the trade. This allows for several variants of the same trade without adding to the weight (how common the trade is)</td>
        <td></td>
    </tr>
    <tr>
    	<td>request</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Trade-Item-Object">Trade Item Object</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/conditional.png" width="80"></td>
        <td>The item that will be taken from the player when traded (slot 1). This must always be provided unless you are using "multiRequest"</td>
        <td></td>
    </tr>
    <tr>
    	<td>multiRequest</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Trade-Item-Object">Trade Item Object Array</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>If this is defined it will replace the "request" object above. This is an array of "Trade Objects" and the mod will choose from one of these when generating the trade. This allows for several variants of the same trade without adding to the weight (how common the trade is)</td>
        <td></td>
    </tr>
    <tr>
    	<td>additionalRequest</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Trade-Item-Object">Trade Item Object</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/conditional.png" width="80"></td>
        <td>The item that will be taken from the player when traded (slot 2). This must always be provided unless you are using "additionalMultiRequest"</td>
        <td></td>
    </tr>
    <tr>
    	<td>additionalMultiRequest</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Trade-Item-Object">Trade Item Object Array</a></td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>If this is defined it will replace the "additionalRequest" object above. This is an array of "Trade Objects" and the mod will choose from one of these when generating the trade. This allows for several variants of the same trade without adding to the weight (how common the trade is)</td>
        <td></td>
    </tr>
    <tr>
    	<td>tradeExp</td>
        <td>Whole Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td>The amount of experience the villager will gain for this trade</td>
        <td></td>
    </tr>
    <tr>
    	<td>maxUses</td>
        <td>Whole Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td>The number of times this trade can be done before requiring the villager to restock</td>
        <td>false</td>
    </tr>
    <tr>
    	<td>priceMultiplier</td>
        <td>Decimal Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Check out the <a href="https://minecraft.fandom.com/wiki/Trading">Minecraft Wiki</a> for an explanation on how multipliers work</td>
        <td>0.05</td>
    </tr>
    <tr>
    	<td>demand</td>
        <td>Whole Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>Check out the <a href="https://minecraft.fandom.com/wiki/Trading">Minecraft Wiki</a> for an explanation on how demand works</td>
        <td>0</td>
    </tr>
    <tr>
    	<td>tradeLevel</td>
        <td>Whole Number</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td>The villager level that this trade belongs to. You can only specify 1-5 (inclusive) unless you have a mod that changes this</td>
        <td></td>
    </tr>
    <tr>
    	<td>UTID</td>
        <td>String</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>The Unique Trade ID. This is used to identify the trade in commands. If undefined it will auto-generate on mod load</td>
        <td></td>
    </tr>
    <tr>
    	<td>isRare</td>
        <td>boolean</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/conditional.png" width="80"></td>
        <td>This is only for the wanderer and will have no effect on other trades. By default the wanderer generates with 5 common and 1 rare offers</td>
        <td>false</td>
    </tr>
</table>

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Custom-Villager-Trades"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>