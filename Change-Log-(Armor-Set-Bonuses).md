# Change Log

<table>
  <tr>
    <th>Current Mod Version:</th>
    <td>13.0</td>
  </tr>
  <tr>
    <th>Current Minecraft Version(s):</th>
    <td>1.20+</td>
  </tr>
  <tr>
    <th>LTS Minecraft Version(s):</th>
    <td>1.16.5, 1.18.2, 1.19.2</td>
  </tr>
</table>
<i>"LTS" means "Long Term Support" - these versions will be maintained for bugfixes, but may not contain the latest features.</i>

***

### 14.0 <sub>(1.16.5, 1.18.2, 1.19.2, 1.20+)</sub>
> Fixed inBiome condition wording<br>
> Fixed inBiome condition not inverting<br>
> Fixed onBlock condition not applying when the player is on a block that is not full size<br>
> Fixed hideBonusDescription not applying to partial set bonuses<br>
> Fixed issue when there is only one enchantment and shouldHave = false<br>
> Added new condition onFire - is the entity on fire?<br>
> Added new condition isRiding - is the entity riding another entity?<br>
> Added new condition yLevelRange - is the entity between y1,y2? ("extra": "y1,y2")<br>
> Added new condition healthRange - is the entity's health between x,y? ("extra": "x,y")<br>
> Added new condition armorRange - is the entity's armor between x,y? ("extra": "x,y")<br>
> Updated inBiome condition to support tags (eg: #forge:is_forest, #c:forest)<br>
> Added "percentageChance" feature, when applying any bonus you can set it to apply with chance. This number should be between 0 (exclusive) and 100 (exclusive)<br>
> Added "tagData" field to SetPiece objects. You can now define a tag that the equipped item must have in order for the effect to apply. This can be in "or" or "and" mode. The tag must be an escaped JSON


### 13.0 <sub>(1.16.5, 1.18.2, 1.19.2, 1.20+)</sub>
> Added "inverted" option to conditions. If set to true, the bonus will apply when the condition is NOT met<br>
> Added "indimension" condition. Works the same as "inbiome" except it is for dimensions<br>
> Improved tooltip display - if description field is declared but empty, it will not add anything to the tooltip<br>
> Fixed moon phase condition check<br>
> Fixed moon phase condition tooltip text<br>
> Fixed time condition check<br>
> Reworked internal code for better backwards-compatibility<br>
> Reworked translation code to make it more efficient<br>
> Backported V13 to LTS versions. Please note that the inBiome condition **is not available in 1.16.5**


### 12.0 <sub>(1.20+)</sub>
> Fixed conditions not appearing on tooltips (despite applying correctly)<br>
> Fixed custom descriptions hiding the conditions tooltip text<br>
> Added "tooltipDescription" property for conditions, allows you to specifically override the conditions text with your own string/translation key<br>
> Added new conditions: Time Range, Moon Phase

### 11.0 <sub>(1.20+)</sub>
> Added new condition: In specific biome<br>
> Added check for enchantments<br>
> Changed all tooltips to use translation files. You can now translate!<br>- Bonus descriptions and custom tooltips also support translation keys.<br>- Take a look at this feature, even if you use english it allows you to change some of the tooltip text<br>
> Fixed armor set detection<br>
> Fixed amount of loaded/error sets reporting<br>
> Fabric only - changed how tooltips are added, should improve mod compatibility<br>
> Improved error reporting - config issues now also appear ingame


### 10.2 <sub>(1.16.5, 1.18.2, 1.19.2)</sub>
> Fixed armor set detection.<br>
> Fixed amount of loaded/error sets reporting.

### 10.1 - HOTFIX <sub>(1.16.5, 1.18.2, 1.19.2, 1.20.1, 1.20.2)</sub>
> Fixed mainHand validation logic.<br>
> Added another message to log detailing number of armor sets loaded and how many failed.

### 10.0 <sub>(1.16.5, 1.18.2, 1.19.2, 1.20.1, 1.20.2)</sub>
> Added "performanceMode" boolean option to ArmorSet config (default = true). Set to true to make the set only apply to players (and therefore reduce entity processing).<br>
> Added a limiter for amount of entity updates, armor sets will no longer apply every tick, instead they will apply every 10 ticks (twice per second).<br>
> Stopped ASB processing Animals, because that is a huge waste of time.<br>
> Reduced the amount of class casting the mod does, should have a huge impact to performance.
>
> In test cases, we've seen an improvement to this mod's performance of more than 75%!
>
> Backported to 1.16.5
> Updated to 1.20.1 and 1.20.2.

### 9.0 <sub>(1.18.2, 1.19.2)</sub>
> Reworked events so that immunities are blocked before being applied to the character.
>
> Added "onlyImmuneToNewEffects" to the bonus object. This is used for immunities. If set to true, the armor will only stop new effects applying to the character (meaning you can't remove effects by swapping armor). This is done on a per-bonus basis.<br>
> Added "mustBeEmpty" option to the set piece object (body armors and hand slots). Set to true to require that slot to be empty for the armor set to be valid.
> 
> Fixed conditions not working properly.<br>
> Fixed fabric modded item compatibility issues.<br>
> Fixed config validation.<br>
> Fixed leftover immunity issues.<br>
> Fixed leftover attribute issues.<br>
> Fixed conditions not applying.<br>
>
> Cleanup.
>
> Backported to 1.18.2

### 19.8.4 <sub>(1.19.2)</sub>
> Added new validation check: If partialBonusRequiredAmount is greater than 0 and no partial bonuses are set, it will throw an error.<br>
> Second attempt to fix concurrentmodification issue with immunities.

### 19.8.3 - HOTFIX <sub>(1.19.2)</sub>
> Fixed attribute crash and null pointers.<br>
> Fixed mainhand, offhand, and additional slot sets not working properly.<br>
> Fixed immunities crash.<br>
> Improved attack and interaction.<br>
> Cleanup + typo fixes.<br>

### 19.8.2 - HOTFIX <sub>(1.19.2)</sub>
> Sorted a few null pointers and crashes

### 19.8.1 - HOTFIX <sub>(1.19.2)</sub>
> Fixed item detection for modded items

### 19.8.0 <sub>(1.19.2)</sub>
> Changed logging slightly to log more than one issue when it comes to bonuses.<br>
> Changed how tooltips work to accomodate more complex bonuses (you must now use shift+control).
>
> Rewrote areas of the mod to allow for better management between Fabric and Forge.<br>
> Renamed "curiosSetPiece" to "additionalSetPieces" - YOU WILL NEED TO UPDATE YOUR CONFIGS FOR THIS.
>
> (Forge only) Added support for any livingentity to have bonuses applied (mobs now get bonuses too). This is only supported on forge.<br>
> (Fabric only) added support for the trinkets mod.
>
> Added conditions - bonuses will activate based on specified conditions. They will also display in the tooltip. Please see wiki for more info.

### V7 <sub>(1.16.5, 1.18.2, 1.19.2)</sub>
> Reworked armor set netcode to reduce how much is sent in one packet.

### V6 <sub>(1.16.5, 1.18.2)</sub>
> Added curios support due to popular demand.
> - To use, add a new field named "curios". This should be an array of objects.
> - Each entry in the array is the same as the setpiece, it also has mixAndMatch support, just like the other setpieces
> - There is no need to specify what curios slot to look in. The mod will search all available slots for your specified item.
> 
> Added "immunity" interactionType - you can now make your armor sets prevent potion effects from applying. Please note that this will remove any level of effect (for example, 'minecraft:poison' will remove 'Poison I' and 'Poison II'.<br>
> Added option to hide an effect from tooltips (if you want to apply a secret effect). This is a boolean that goes inside the bonus object.<br>
> Added config option "hideGeneratedTooltip" - setting this to true will remove all tooltips generated by this mod (for the armor set). This is a boolean that goes in the root level of the JSON. Useful if you want to make your own tooltips.<br>
> Added config option "customTooltips" - an array of strings you can add to the tooltips (works if "hideGeneratedTooltip" is true OR false - It will always add these tooltips). Every new entry in this array is a new line for the tooltip.
> 
> Improved tooltip descriptions slightly.<br>
> Changed default armor generator to do attribute for health boost on diamond set (instead of effect).

### V5 <sub>(1.16.5, 1.18.2)</sub>
> 1.16 - Fixed duplicate effects not applying - this was acheived by changing how effects are removed (they will now remove after their time has expired).<br>
>
> Both:<br>
> Changed the limitations for 'partialBonusRequiredAmount' to 1-5 (inclusive).<br>
> Added a check to make sure that the 'partialBonusRequiredAmount' must be less than the total armor pieces (basically another error message to help you work out what's gone wrong).<br>
> Fixed tooltips so they now synchronise per-level (client-server communication).

### V4 <sub>(1.16.5, 1.18.2)</sub>
> 1.18 - Fixed main and offhand not detecting.<br>
>
> Both:<br>
> Added 'interactionType' field - you can now decide how a bonus is applied to the player/another entity. See the wiki for more info (default = "self").<br>
> Added 'interactionDuration' field. This is intended to be used for potion effects applied to other entities.

### V3 <sub>(1.16.5, 1.18.2)</sub>
> Added detection for different attribute modification types.
> - To use this add "attributeOperation" field to the Bonus object.
> - Possible values:
>     - 0 = "ADDITION"
>     - 1 = "MULTIPLY_BASE"
>     - 2 = "MULTIPLY_TOTAL"
> - If not declared, this will default to addition.
>
> Fixed server crashes caused by clientside value in event (oops...)
> <br>
> Increased time between tooltip changes.
> <br>
> Fixed potion effects applying weirdly causing erratic behaviour. <br>
> Fixed serverside crashes

### V2 - HOTFIX <sub>(1.16.5, 1.17.1, 1.18.2)</sub>
> Fixed serverside crashes

### V2 <sub>(1.16.5, 1.17.1, 1.18.2)</sub>
> Fixed issue with partial armor sets.<br>
> Fixed full armor sets with less than 4 pieces not working.<br>
> Fixed attributes not getting checked.<br>
> Reworked a load of verification logic so it is less restrictive.<br>
> <br>
> Added support for mainHand and offHand SetPieces. These are added the same way as the rest.<br>
> Added line break after set descriptions.<br>

### V1.2 - HOTFIX <sub>(1.16.5, 1.17.1)</sub>
> Fixed typo with default leather armorset description.<br>
> Fixed modded items check - compatibility with mods should now work.<br>
> Removed alpha test message from console.

### V1.1 <sub>(1.16.5, 1.17.1)</sub>
> Bonus value can now be a decimal

### V1 <sub>(1.16.5, 1.17.1)</sub>
> First release!

***

<a href="https://github.com/SpaceCat97/SpaceCats-Wikis/wiki/Armor-Set-Bonuses"><img src="https://github.com/SpaceCat97/SpaceCats-Wikis/blob/main/textures/back.png" width="200"></a>