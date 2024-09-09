# Config Specification

<table>
    <tr>
    	<th>Field Name</th>
        <th>Data Type</th>
        <th>Description</th>
        <th>Default Value</th>
    </tr>
    <tr>
    	<td>emabled</td>
        <td>Boolean</td>
        <td>Is this job enabled?</td>
        <td>true</td>
    </tr>
    <tr>
    	<td>quotaTarget</td>
        <td>Whole Number</td>
        <td>The target quota that must be met</td>
        <td>middle</td>
    </tr>
    <tr>
    	<td>quotaIncreaseModifier</td>
        <td>Decimal</td>
        <td>The amount that the quota contribution will be increased by per level (quota earned = baseQuota + (baseQuota * (level * quotaIncreaseModifier))</td>
        <td>0.2</td>
    </tr>
    <tr>
    	<td>experienceTarget</td>
        <td>Decimal</td>
        <td>The target experience to level up the job</td>
        <td>200</td>
    </tr>
    <tr>
    	<td>experienceTargetMultiplier</td>
        <td>Decimal</td>
        <td>The amount that experienceTarget will be multiplied by per level (actualExperienceTarget = experienceTarget + (experienceTarget * (level * experienceTargetMultiplier))</td>
        <td>0.05</td>
    </tr>
    <tr>
    	<td>quotaCompletedActions</td>
        <td><a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Job-Reward-Object">Reward Object Array</a></td>
        <td>The rewards given for completing the quota target</td>
        <td>1 iron ingot</td>
    </tr>
    <tr>
    	<td>quotaBlocks</td>
        <td>String, Double key value pair</td>
        <td>The blocks that contribute to the completion of this job when broken. The key can either be a block key, or a block tag. The value will be added to the currentQuota when broken</td>
        <td>See default example</td>
    </tr>
</table>

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Dot-Coin-Mod"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>