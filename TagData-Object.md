# JSON Specification

Here's an example JSON file: https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/ASB/Example%20TagData

<table>
	<tr>
    	<th>Field Name</th>
        <th>Data Type</th>
        <th>Required</th>
        <th>Description</th>
        <th>Default Value</th>
    </tr>
    <tr>
    	<td>orMode</td>
        <td>Boolean</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/optional.png" width="80"></td>
        <td>If set to true, only one of the tags have to be on the item in order for the set to be complete. If false, all must be on the item.</td>
        <td>false</td>
    </tr>
    <tr>
    	<td>tags</td>
        <td>String Array</td>
        <td><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/required.png" width="80"></td>
        <td>This string array object must contain STRINGIFIED JSON tags in order to apply correctly. Please google what that means...</td>
        <td></td>
    </tr>
</table>

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/SetPiece-Object"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>