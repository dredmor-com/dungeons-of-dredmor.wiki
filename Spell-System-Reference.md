This page aims to explain the details behind the spell system and how to use them when analyzing code or making a mod.

1. [Normal Spells](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-System-Reference#normal-spells)
2. [Buffs](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-System-Reference#buffs)
3. [See Also](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-System-Reference#see-also)

## Normal Spells
<table>
 <tr>
  <th align="center" colspan="4">&lt;skill&gt;</th>
 </tr>
 <tr>
  <th align="center">Name</th>
  <th align="center">Input</th>
  <th align="center">Description</th>
  <th align="center">Example</th>
 </tr>
 <tr>
  <td>name</td>
  <td>string</td>
  <td>Shows up in-game as the spell's name.</td>
  <td>name="Obvious Fireball"</td>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Types">type</a></td>
  <td>string</td>
  <td>What the spell targets</td>
  <td>type="missile"</td>
 </tr>
 <tr>
  <td>icon</td>
  <td>path</td>
  <td>The icon that appears on the ability bar.</td>
  <td>icon="skills/spells/fireball32.png"</td>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Templates">templateID</a></td>
  <td>templateID</td>
  <td>What template is used for the spell's effect.</td>
  <td>templateID="30"</td>
 </tr>
 <tr>
  <td>anchored</td>
  <td>boolean</td>
  <td>Whether the template is anchored to its position or rotates with the player's direction.</td>
  <td>anchored="1"</td>
 </tr>
 <tr>
  <td>downtime</td>
  <td>value</td>
  <td>The alternative to spells costing mana. Takes the given amount of turns to recast.</td>
  <td>downtime="32"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;requirements&gt;</th>
 </tr>
 <tr>
  <td>mp</td>
  <td>value</td>
  <td>How much mana the spell costs.</td>
  <td>mp="18"</td>
 </tr>
 <tr>
  <td>savvyBonus</td>
  <td>value</td>
  <td>Each point of user's Savvy will reduce the Mana cost by this much.</td>
  <td>savvyBonus="0.15"</td>
 </tr>
 <tr>
  <td>mincost</td>
  <td>value</td>
  <td>Minimal mana cost of the skill, no matter how much Savvy the user has.</td>
  <td>mincost="8"</td>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Types#weapon-types">weapon</a></td>
  <td>value</td>
  <td>What weapontype(!) is required to continue this spell.</td>
  <td>weapon="1"</td>
 </tr>
 <tr>
  <td>shield</td>
  <td>boolean</td>
  <td>Whether you need a shield to continue the spell.</td>
  <td>shield="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;effect&gt;</th>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Effects">type</a></td>
  <td>string</td>
  <td>What the spell will cause on targets.</td>
  <td>type="damage"</td>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types">damagetype</a></td>
  <td>value</td>
  <td>Each point of What damagetype this spell will cause.</td>
  <td>blasting="4"</td>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types">damagetype</a>F</td>
  <td>value</td>
  <td>Each point of Magic Power will add a given amount of damage to the spell.</td>
  <td>blastingF="0.2"</td>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Player-Statistics#primary-statistics">primaryScale</a></td>
  <td>0 - 5</td>
  <td>What primary stat the damage will scale on.</td>
  <td>primaryScale="0"</td>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Player-Statistics#secondary-stats">secondaryScale</a></td>
  <td>0 - 24</td>
  <td>What secondary stat (0 - 21) or character class (22 - 24) will the damage scale on.</td>
  <td>secondaryScale="6"</td>
 </tr>
 <tr>
  <td>affectscaster</td>
  <td>boolean</td>
  <td>If the spell will hurt the player.</td>
  <td>affectscaster="1"</td>
 </tr>
 <tr>
  <td>bleed</td>
  <td>boolean</td>
  <td>If the spell will cause bleed on target.</td>
  <td>bleed="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;anim&gt;</th>
 </tr>
 <tr>
  <td>sprite</td>
  <td>path</td>
  <td>What filename the animation image has (without 0000).</td>
  <td>sprite="sprites/sfx/flame_buff_loop/flame_buff_loop"</td>
 </tr>
 <tr>
  <td>frames</td>
  <td>values</td>
  <td>How many frames the filename has (0000 to 9999)</td>
  <td>frames="6"</td>
 </tr>
 <tr>
  <td>firstFrame</td>
  <td>value</td>
  <td>At what frame the animation will start (only when not 0).</td>
  <td>firstFrame="2"</td>
 </tr>
 <tr>
  <td>framerate</td>
  <td>value</td>
  <td>At what framerate the animation will play (milliseconds).</td>
  <td>framerate="50"</td>
 </tr>
 <tr>
  <td>sfx</td>
  <td>string</td>
  <td>What sound effect will play whenever the animation plays.</td>
  <td>sfx="flame"</td>
 </tr>
 <tr>
  <td>centerEffect</td>
  <td>boolean</td>
  <td>Whether the animation will always be played in the center of the target's sprite.</td>
  <td>centerEffect="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;description&gt;</th>
 </tr>
 <tr>
  <td>text</td>
  <td>string</td>
  <td>The text that shows up on mouse-over when the player puts the spell in the ability bar.</td>
  <td>text="It's a giant fireball. It goes BOOM. Then with the burning. Oh god, the burning. What more do you want?"</td>
 </tr>
 <tr>
  <td>monsterText</td>
  <td>string</td>
  <td>The text that appears in the text log in the upper left corner (ticker) when a monster uses this spell.</td>
  <td>monsterText="corrupts your equipment!"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;ai&gt;</th>
 </tr>
 <tr>
  <td rowspan="5">hint</td>
  <td>string</td>
  <td>If a monster uses this spell, what they should use it as.</td>
  <td rowspan="5">hint="self"</td>
 </tr>
 <tr>
  <td>"self"</td>
  <td>The monster will use this spell on itself.</td>
 </tr>
 <tr>
  <td>"ally"</td>
  <td>The monster will use this spell on an ally.</td>
 </tr>
 <tr>
  <td>"target"</td>
  <td>The monster will use this spell on YOU!</td>
 </tr>
 <tr>
  <td>"mine"</td>
  <td>The monster will avoid this spellmine.</td>
 </tr>
</table>

## Buffs
Buffs can be one of many types: Infinite (e.g. stances), timed, brittle or "attacks", manaUpkeep (with time = x), zorkmidUpkeep (also with time = x).
<table>
 <tr>
  <th align="center" colspan="4">&lt;buff&gt;</th>
 </tr>
 <tr>
  <th align="center">Name</th>
  <th align="center">Input</th>
  <th align="center">Description</th>
  <th align="center">Example</th>
 </tr>
 <tr>
  <td>usetimer</td>
  <td>value</td>
  <td>Determines whether or not this buff runs out based on rounds passed (requires next value; defaults to 1, which can screw you up if you don't forget to override the default.)</td>
  <td>usetimer="1"</td>
 </tr>
 <tr>
  <td>time</td>
  <td>value</td>
  <td>The time this buff will stay on your character.</td>
  <td>time="49"</td>
 </tr>
 <tr>
  <td>stacksize</td>
  <td>value</td>
  <td>The biggest stack you can get of these buffs.</td>
  <td>stacksize="3"</td>
 </tr>
 <tr>
  <td>brittle</td>
  <td>value</td>
  <td>Amount of hits it will take monster to knock this buff out of you.</td>
  <td>brittle="5"</td>
 </tr>
 <tr>
  <td>attacks</td>
  <td>value</td>
  <td>Amount of attacks this buff will stay on your character.</td>
  <td>attacks="6"</td>
 </tr>
 <tr>
  <td>self</td>
  <td>boolean</td>
  <td>Whether the buff works on your character or not.</td>
  <td>self="1"</td>
 </tr>
 <tr>
  <td>icon</td>
  <td>path</td>
  <td>The 64*64 icon, seen left in the hid, when this buff is activated.</td>
  <td>icon="skills/burning64.png"</td>
 </tr>
 <tr>
  <td>smallicon</td>
  <td>path</td>
  <td>The 32*32 icon seen in a monster's info text, when this buff is activated on him.</td>
  <td>smallicon="skills/burning32.png"</td>
 </tr>
 <tr>
  <td>allowstacking</td>
  <td>boolean</td>
  <td rowspan="2">Whether the buff can be stacked or not.</td>
  <td>allowstacking="0"</td>
 </tr>
 <tr>
  <td>stackable</td>
  <td>boolean</td>
  <td>stackable="0"</td>
 </tr>
 <tr>
  <td>bad</td>
  <td>boolean</td>
  <td>Whether this buff is a bad thing, in other words, if it can be "cured".</td>
  <td>bad="1"</td>
 </tr>
 <tr>
  <td>removable</td>
  <td>boolean</td>
  <td>Whether this buff is removable.</td>
  <td>removable="1"</td>
 </tr>
 <tr>
  <td>manaUpkeep</td>
  <td>value</td>
  <td>The amount of mana you'll have to pay to keep this buff active every given amount of turns.</td>
  <td>manaUpkeep="8"</td>
 </tr>
 <tr>
  <td>zorkmidUpkeep</td>
  <td>value</td>
  <td>The amount of Zorkmids you'll have to pay to keep this buff active every given amount of turns.</td>
  <td>zorkmidUpkeep="15"</td>
 </tr>
 <tr>
  <td>tag</td>
  <td>string</td>
  <td>Identifies what kind of buff it is; used with removecurse effects to tell them to only remove debuffs of a particular kind.</td>
  <td>tag="bankster"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;halo&gt;</th>
 </tr>
 <tr>
  <td>name</td>
  <td>path</td>
  <td>Path to the file used for the halo animation.</td>
  <td>name="sprites/sfx/burnD/burnD"</td>
 </tr>
 <tr>
  <td>first</td>
  <td>value</td>
  <td>First frame in the animation, will need to be 0 to start at animation0000.png</td>
  <td>first="0"</td>
 </tr>
 <tr>
  <td>num</td>
  <td>value</td>
  <td>The amount of frames in the animation.</td>
  <td>num="5"</td>
 </tr>
 <tr>
  <td>frameRate</td>
  <td>value</td>
  <td>The framerate in ms.</td>
  <td>frameRate="100"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;sightbuff&gt;</th>
 </tr>
 <tr>
  <td>amount</td>
  <td>value</td>
  <td>The amount of sight this buff will increase while active. Functionally identical to <code>&lt;secondaryBuff id="18" amount="X"&gt;</code>.</td>
  <td>amount="2"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;invisible&gt;</th>
 </tr>
 <tr>
  <td>amount</td>
  <td>boolean</td>
  <td>Whether the buff makes you invisible. !!!OPTIONAL!!!</td>
  <td>amount="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;senseWallsFlag&gt;</th>
 </tr>
 <tr>
  <td>amount</td>
  <td>boolean</td>
  <td>Whether the buff makes it possible to see through walls. !!!OPTIONAL!!!</td>
  <td>amount="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;senseTrapFlag&gt;</th>
 </tr>
 <tr>
  <td>amount</td>
  <td>boolean</td>
  <td>Whether the buff makes you see traps. !!!OPTIONAL!!!</td>
  <td>amount="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;senseMapFlag&gt;</th>
 </tr>
 <tr>
  <td>amount</td>
  <td>boolean</td>
  <td>Whether the buff reveals the whole map. !!!OPTIONAL!!!</td>
  <td>amount="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;mute&gt;</th>
 </tr>
 <tr>
  <td>amount</td>
  <td>boolean</td>
  <td>Whether the buff "mutes" you, impeding spellcasting. !!!OPTIONAL!!!</td>
  <td>amount="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;polymorph&gt;</th>
 </tr>
 <tr>
  <td>name</td>
  <td>monster name</td>
  <td>What monster to polymorph in with this buff active.</td>
  <td>name="Batty"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;payback&gt;</th>
 </tr>
 <tr>
  <td>secondaryScale</td>
  <td rowspan="2">id</td>
  <td rowspan="2">Tells PaybackF stat to multiply itself by a given amount to determine the number of Zorkmids you get when you take damage. Use either secondaryScale or primaryScale, not both.</td>
  <td>secondaryScale="0"</td>
 </tr>
 <tr>
  <td>primaryScale</td>
  <td>primaryScale="0"</td>
 </tr>
 <tr>
  <td>paybackF</td>
  <td>amount</td>
  <td>Multiplies itself by the stat identified above and gives you the resulting amount of Zorkmids whenever you take damage.</td>
  <td>paybackF="0.1"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;zorkmidAbsorption&gt;</th>
 </tr>
 <tr>
  <td>zorkmidsPerDamage</td>
  <td>amount</td>
  <td>The amount of Zorkmids one has to pay per 1 damage.</td>
  <td>zorkmidsPerDamage="30"</td>
 </tr>
 <tr>
  <td>damageCap</td>
  <td>amount</td>
  <td>The maximal amount of damage one has to pay zorkmidsPerDamage for. Damage above the damageCap is not absorbed and not paid for.</td>
  <td>damageCap="20"</td>
 </tr>
 <tr>
  <td>maxRatio</td>
  <td>amount</td>
  <td>Specifies a maximum percentage of damage to be absorbed by the ability. In the sample next, it would absorb no more than 50% of the damage taken.</td>
  <td>maxRatio="0.5"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;description&gt;</th>
 </tr>
 <tr>
  <td>text</td>
  <td>text</td>
  <td>The description.</td>
  <td>text="The overcharged blast has overloaded your Baromatic Pulse Device causing you to vent steam."</td>
 </tr>
</table>

Note: Any amount of [buff tags](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs) can be added inside a `<buff>`.

## See Also:
[Spell Effects](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Effects)

[Spell Types](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Types)

[Templates](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Templates)