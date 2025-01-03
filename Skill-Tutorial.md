Skill mods are the most common kind of mod. Adding a skill mod to the game can vastly change the gameplay experience, so it's important to keep in mind that skills sit on a finer balance point than other moddable items.
1. [Basic Setup](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Skill-Tutorial#basic-setup)
2. [Blank Template](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Skill-Tutorial#blank-template)
3. [See Also](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Skill-Tutorial#see-also)

## Basic Setup
You'll need, as a minimum, a [proper directory](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/How-to-start-creating-a-mod) and three XML files: [mod.xml](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/The-mod.xml-File), skillDB.xml and [spellDB.xml](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Tutorial). This tutorial will revolve around the 'skillDB.xml' file, so if you need prior setup, you can use the links provided.

'skillDB.xml' is where the game determines which abilities are from what skill trees, and the order in which they're acquired. Yours should look something like this:
```
<skillDB>
 <skill name="Clutch of Midas" id="200" type="warrior" description="Midas may or may not have been one of your ancestors. Who knows? Dude got around.">
   <art icon="sprites/skills/midas/regal64.png"/>
   <loadout type="reagent" subtype="Gold Ingot" always="1" amount="2"/>
   </skill>

 <ability startSkill="1" name="Clutch of Midas" icon="sprites/skills/midas/regal64.png" skill="200" >
    <description text="Some people say you have a heart of gold. You know that's true."/>
    </ability>
 <ability name="Blood of Kings" icon="sprites/skills/midas/selfrighteous_aura64.png" skill="200" level="0">
    <description text="In your veins flows the blood of kings!"/>
    <primarybuff id="2" amount="-2"/> <!-- Nimbleness -->
    <secondarybuff id="0" amount="1"/> <!-- hp -->
    <resistbuff existential="3"/>
    </ability>
 <ability name="Body of Gold" icon="sprites/skills/midas/regal64.png" skill="200" level="1">
    <description text="Your body consists of mostly gold. While a pliable metal, it's certainly more durable than regular flesh. It is, however, somewhat more conductive and harder to move."/>
    <primarybuff id="2" amount="-2"/> <!-- Nimbleness -->
    <secondarybuff id="0" amount="2"/> <!-- hp -->
    <damagebuff crushing="1"/>
    <resistbuff slashing="1" piercing="1" crushing="1" blasting="1" voltaic="-1"/>
    </ability>
 <ability name="The Bad Touch" icon="sprites/skills/midas/spell_earth4_64.png" skill="200" level="2">
    <description text="You and me baby ain't nothin' but metals, so let's turn you into something I can sell for a kettle."/>
    <targetHitEffectBuff percentage="20" name="Midas" />
    <primarybuff id="2" amount="-2"/> <!-- Nimbleness -->
    <secondarybuff id="0" amount="3"/> <!-- hp -->
    <damagebuff transmutative="1"/>
    <resistbuff slashing="1" piercing="1" crushing="1" blasting="1" voltaic="-1"/>
    </ability>
 <ability name="Lead Into Gold" icon="sprites/skills/midas/skill_antiques_dealer2_64.png" skill="200" level="3">
    <description text="Contrary to popular belief, you can turn more than lead into gold."/>
    <spell name="Lead Into Gold"/>
    <primarybuff id="2" amount="-2"/> <!-- Nimbleness -->
    <secondarybuff id="0" amount="4"/> <!-- hp -->
    <secondarybuff id="21" amount="1" /> <!-- alchemy -->
    <damagebuff transmutative="1"/>
    <resistbuff slashing="1" piercing="1" crushing="1" blasting="1" voltaic="-1"/>
    </ability>
 <ability name="The Worse Touch" icon="sprites/skills/midas/curse_of_midas64.png" skill="200" level="4">
    <description text="You and me baby ain't nothin' but gold, so let's oh screw it MONEYYYYY"/>
    <targetHitEffectBuff percentage="30" name="Midas" />
    <primarybuff id="2" amount="-2"/> <!-- Nimbleness -->
    <secondarybuff id="0" amount="5"/> <!-- hp -->
    <damagebuff transmutative="1"/>
    <resistbuff slashing="1" piercing="1" crushing="1" blasting="1" voltaic="-1"/>
    </ability>
 <ability name="Body of Molten Gold" icon="sprites/skills/midas/infernal64.png" skill="200" level="5">
    <description text="Your body glows with terrible molten energies."/>
    <primarybuff id="2" amount="-2"/> <!-- Nimbleness -->
    <secondarybuff id="0" amount="6"/> <!-- hp -->
    <damagebuff conflagratory="4" transmutative="3"/>
    <resistbuff conflagratory="4" voltaic="-1"/>
    </ability>
 <ability name="Cashblast" icon="sprites/skills/midas/digging_ray64.png" skill="200" level="6">
    <description text="You understand the truth of the universe: that all creatures can be bled for money!"/>
    <primarybuff id="2" amount="-2"/> <!-- Nimbleness -->
    <secondarybuff id="0" amount="7"/> <!-- hp -->
    <resistbuff slashing="1" piercing="1" crushing="1" blasting="1" voltaic="-1"/>
    <spell name="Cashblast"/>
    </ability>
 </skillDB>
```
This might be a lot to digest, so we should split it up.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Attribute</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td><code>&lt;skillDB&gt;
...
&lt;/skillDB&gt;</code></td>
  <td></td>
  <td>Every skillDB.xml should use those tags for opening and closing.</td>
 </tr>
 <tr>
  <td rowspan="5"><code>&lt;skill ...&gt;
...
&lt;/skill&gt;</td>
  <td></td>
  <td>These tags mark the beginning and ending of a skill implementation.</td>
 </tr>
 <tr>
  <td>name="Clutch of Midas"</td>
  <td>Every skill has a name, preferably a unique and descriptive one, to avoid confusion. This name, for example, demands to be taken seriously, since it's related to King Midas, and also helps intuit that it has to do something with turning stuff into gold, including Monsters, by force.</td>
 </tr>
 <tr>
  <td>id="200"</td>
  <td>The ID number is a twofold mechanism: The first thing it does is tell the game which abilities go with this skill. The other function is to keep two mods from colliding. If two mods have the same ID, the game will get confused and probably crash. Thankfully, you can also use the <i>skillName=</i> attribute instead, which accepts text, so this skill's ID could just as easily be "midas"</td>
 </tr>
 <tr>
  <td>type="warrior"</td>
  <td>This determines what class of skill this is:
   <ul>
    <li>Warriors gain HP, Melee Power, Block, Counter, Critical and Resist quickly.</li>
    <li>Rogues get HP, Dodge, EDR, Counter, Sneak, Critical and Haywire quickly.</li>
    <li>Wizards obtain Mana, Magic Power, Block, Sneak, Haywire and Resist quickly.</li>
   </ul>
  You can get a complete breakdown of stats per level type <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Levelling">here</a>.</td>
 </tr>
 <tr>
  <td>description="..."</td>
  <td>This is a short description of your skill. It will appear on the skill select screen in the description window at the bottom.</td>
 </tr>
 <tr>
  <td>art</td>
  <td>icon="..."</td>
  <td>This is the art file for your mod. It <i>must</i> be a 64x64 RGB PNG file (more information about RGB vs indexed PNGs <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/XML-Spriting">here</a>).</td>
 </tr>
 <tr>
  <td rowspan="5">loadout</td>
  <td></td>
  <td>This determines what your initial inventory will be when you take this skill. If you don't want your skill to give anything special at the start, you can easily omit this. Similarly, if you want to include multiple different items, you can include multiple lines - one per item.</td>
 </tr>
 <tr>
  <td>type="reagent"</td>
  <td>The type field determines what kind of object you're starting with. The 'reagent' type means that the item is used in crafting. Other available values are:
   <ul>
    <li>weapon</li>
    <li>armour (including things like rings, shields and necklaces)</li>
    <li>wand</li>
    <li>gem</li>
    <li>mushroom</li>
    <li>potion</li>
    <li>food</li>
    <li>booze</li>
    <li>artifact</li>
    <li>toolkit</li>
    <li>misc (used for lockpicks and not much else</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>subtype="Gold Ingot"</td>
  <td>This determines the specific item you'll start with. It must be the full name of the item you're including. "Hatchet" won't work, but "Fancy Hatchet" will. If you don't want a specific item, you can omit this field and it will give a random item of the correct type.</td>
 </tr>
 <tr>
  <td>always="1"</td>
  <td>A boolean (0 or 1) indicating if you always start with this item or not. If it's 0, you'll have a chance of it appearing on your inventory.</td>
 </tr>
 <tr>
  <td>amount="2"</td>
  <td>This determines how many copies of the item appear in your initial inventory.</td>
 </tr>
 <tr>
  <td rowspan="6">ability</td>
  <td></td>
  <td>The rest of this skill's pieces start and end with this tag.</td>
 </tr>
 <tr>
  <td>startSkill="1"</td>
  <td>This boolean value means that this ability will be a "non-ability": This appears on the leftmost column as the ability root.</td>
 </tr>
 <tr>
  <td>name="..."</td>
  <td>The name of this ability/level. If 'startSkill' is set to 1, please use the skill's name. Otherwise, you can use a descriptive name for it.</td>
 </tr>
 <tr>
  <td>icon="..."</td>
  <td>This is the ability's icon. If 'startSkill' is set to 1, you should probably use the same one you used for the skill.</td>
 </tr>
 <tr>
  <td>skill="200"</td>
  <td>Similar to the ID field for the 'skill' tag, this works as an identifier for the game so it can match the skills with their correct abilities. If you used an 'id' value, set the same value here. Otherwise, if you used 'skillName', you should use it again here.</td>
 </tr>
 <tr>
  <td>level="0"</td>
  <td>Once the 'startSkill' value is set, all other abilities inside the skill should use the 'level' attribute instead. Level is a value between 0 and 7 that determines its placement in the skill tree.
   <ul>
    <li>If it's '0', this is a skill that the player starts the game knowing.</li>
    <li>Values from 1 to 7 indicate how much the player should level up this skill to obtain.</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>description</td>
  <td>text="..."</td>
  <td>The description of the skill, which appears on the mouseover text. It differs from what appears on the ability bar, which is taken from <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Tutorial">spellDB.xml</a>.</td>
 </tr>
 <tr>
  <td rowspan="2">primarybuff</td>
  <td>id="2"</td>
  <td rowspan="2">A constant passive <b>buff</b> to a <b><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Player-Statistics#primary-statistics">primary stat</a></b> that this ability gives. It can be positive or negative. In this case, we're reducing P. Stat ID 2 (Nimbleness) by 2 points.</td>
 </tr>
 <tr>
  <td>amount="-2"</td>
 </tr>
 <tr>
  <td rowspan="2">secondarybuff</td>
  <td>id="0"</td>
  <td rowspan="2">A constant passive <b>buff</b> to a <b><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Player-Statistics#secondary-stats">secondary stat</a></b> that this ability gives. It can be positive or negative. In this case, we're increasing S. Stat ID 0 (Max HP) by 1 point.</td>
 </tr>
 <tr>
  <td>amount="1"</td>
 </tr>
 <tr>
  <td>resistbuff</td>
  <td>existential="3"</td>
  <td>A constant passive <b>buff</b> to a <b><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types">resistance</a></b> that this ability gives. It can be positive or negative. In this case, we're increasing Existential Resistance by 3 points.</td>
 </tr>
 <tr>
  <td>damagebuff</td>
  <td>conflagratory="1"</td>
  <td>A constant passive <b>buff</b> to a <b><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types">damage type</a></b> that this ability gives. It can be positive or negative. In this case, we're increasing Conflagratory Damage by 1 point.</td>
 </tr>
 <tr>
  <td rowspan="2">targetHitEffectBuff</td>
  <td>percentage="20"</td>
  <td rowspan="2">This is a passive ability that will activate 20% of the time when you strike an opponent. The spell will determine targeting and resulting effect. 'name' must match the name of a spell in a <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Tutorial">spellDB</a>, either the game's or a mod's, maybe yours.</td>
 </tr>
 <tr>
  <td>name="Midas"</td>
 </tr>
 <tr>
  <td rowspan="2">playerHitEffectBuff</td>
  <td>percentage="20"</td>
  <td rowspan="2">This is a passive ability that will activate 20% of the time when an enemy strikes you. The spell will determine targeting and resulting effect. 'name' must match the name of a spell in a spellDB, either the game's or a mod's, maybe yours.</td>
 </tr>
 <tr>
  <td>name="Midas"</td>
 </tr>
 <tr>
  <td>spell</td>
  <td>name="Lead into Gold"</td>
  <td>This is an activated ability. Despite being called 'spell', this is the syntax used for <i>any</i> activated ability, even one with a cooldown. 'name' must match the name of a spell in spellDB, either the game's or a mod's, maybe yours.</td>
 </tr>
 <tr>
  <td rowspan="4">targetKillBuff</td>
  <td>percentage="20"</td>
  <td rowspan="2">This is a passive ability which triggers 20% of the time after killing an enemy. the spell will determine targeting and resultant effect. 'name' must match the name of a spell in spellDB, either the game's or a mod's, maybe yours.</td>
 </tr>
 <tr>
  <td>name="Killing Blow"</td>
 </tr>
 <tr>
  <td>after="1"</td>
  <td>Necessary when a spell (like Killing Blow) is limited by a number of attacks. Without it, it will count the attack that has just been done as one of the limited attacks.</td>
 </tr>
 <tr>
  <td>taxa="..."</td>
  <td>An option to specify a monster type (Animal, Demon, Vegetable, ...) for this skill to trigger on.</td>
 </tr>
 <tr>
  <td rowspan="2">crossbowShotBuff</td>
  <td>percentage="20"</td>
  <td rowspan="2">This is a passive ability that will trigger 20% of the time upon shooting an enemy with your crossbow. 'name' must match the name of a spell in spellDB, either the game's or a mod's, maybe yours. The spell will determine targeting and the resultant effect. If the activated spell's type is 'target', the creature shot will be the target.</td>
 </tr>
 <tr>
  <td>name="Midas"</td>
 </tr>
 <tr>
  <td rowspan="2">thrownBuff</td>
  <td>percentage="20"</td>
  <td rowspan="2">This is a passive ability that will trigger 20% of the time upon hitting an enemy with a thrown weapon. 'name' must match the name of a spell in spellDB, either the game's or a mod's, maybe yours. The spell will determine targeting and the resultant effect. If the activated spell's type is 'target', the creature hit will be the target.</td>
 </tr>
 <tr>
  <td>name="Midas"</td>
 </tr>
 <tr>
  <td rowspan="2">triggerOnCast</td>
  <td>percentage="20"</td>
  <td rowspan="2">This is a passive ability that will trigger 20% of the time upon casting a spell. 'name' must match the name of a spell in spellDB, either the game's or a mod's, maybe yours. The spell will determine targeting and the resultant effect. If the activated spell's type is 'target', the creature targeted will be the target.</td>
 </tr>
 <tr>
  <td>name="Midas"</td>
 </tr>
 <tr>
  <td rowspan="2">dodgeBuff</td>
  <td>percentage="20"</td>
  <td rowspan="2">This is a passive ability that will trigger 20% of the time upon a successful dodge. 'name' must match the name of a spell in spellDB, either the game's or a mod's, maybe yours. The spell will determine targeting and the resultant effect. If the activated spell's type is 'target', the attacker will be the target.</td>
 </tr>
 <tr>
  <td>name="Midas"</td>
 </tr>
 <tr>
  <td rowspan="2">boozeBuff</td>
  <td>percentage="20"</td>
  <td rowspan="2">This is a passive ability that will trigger 20% of the time upon drinking (booze or potion). 'name' must match the name of a spell in spellDB, either the game's or a mod's, maybe yours. The spell will determine targeting and the resultant effect. If the activated spell's type is 'target', the creature hit will be the player.</td>
 </tr>
 <tr>
  <td>name="Midas"</td>
 </tr>
 <tr>
  <td rowspan="2">foodBuff</td>
  <td>percentage="20"</td>
  <td rowspan="2">This is a passive ability that will trigger 20% of the time upon eating. 'name' must match the name of a spell in spellDB, either the game's or a mod's, maybe yours. The spell will determine targeting and the resultant effect. If the activated spell's type is 'target', the creature hit will be the player.</td>
 </tr>
 <tr>
  <td>name="Midas"</td>
 </tr>
 <tr>
  <td rowspan="2">consumeBuff</td>
  <td>percentage="20"</td>
  <td rowspan="2">This is a passive ability that will trigger 20% of the time upon eating or drinking, effectively a combination of boozeBuff and foodBuff. 'name' must match the name of a spell in spellDB, either the game's or a mod's, maybe yours. The spell will determine targeting and the resultant effect. If the activated spell's type is 'target', the creature hit will be the player.</td>
 </tr>
 <tr>
  <td>name="Midas"</td>
 </tr>
 <tr>
  <td rowspan="2">criticalBuff</td>
  <td>percentage="20"</td>
  <td rowspan="2">This is a passive ability that will trigger 20% of the time upon successfully landing a critical hit. 'name' must match the name of a spell in spellDB, either the game's or a mod's, maybe yours. The spell will determine targeting and the resultant effect.</td>
 </tr>
 <tr>
  <td>name="Midas"</td>
 </tr>
 <tr>
  <td rowspan="2">counterBuff</td>
  <td>percentage="20"</td>
  <td rowspan="2">This is a passive ability that will trigger 20% of the time upon a successful counter. 'name' must match the name of a spell in spellDB, either the game's or a mod's, maybe yours. The spell will determine targeting and the resultant effect. If the activated spell's type is 'target', the creature hit will be the attacker.</td>
 </tr>
 <tr>
  <td>name="Midas"</td>
 </tr>
 <tr>
  <td rowspan="2">blockBuff</td>
  <td>percentage="20"</td>
  <td rowspan="2">This is a passive ability that will trigger 20% of the time upon blocking an attack. 'name' must match the name of a spell in spellDB, either the game's or a mod's, maybe yours. The spell will determine targeting and the resultant effect. If the activated spell's type is 'target', the creature hit will be the attacker.</td>
 </tr>
 <tr>
  <td>name="Midas"</td>
 </tr>
 <tr>
  <td>recoveryBuff</td>
  <td>amount="20"</td>
  <td>This is a passive ability that increases the ammo recovery chance of bolts and thrown weapons. This is an additive effect, not multiplicative, so the base 5% recovery would be increased by 20% for a 25% recovery rate.</td>
 </tr>
</table>

## Blank Template
For those who understand how to create a skill sheet and don't want to accidentally leave a but of a different skill in their new mod, here is a blank skill template for you. Simply add however many skills you need.
```
<skillDB>

 <skill name="" id="" type="" description="">
   <art icon=""/>
   </skill>

 <ability startSkill="1" name="" icon="" skill="" >
    <description text=""/>
    </ability>

<ability name="" icon="" skill="" level="0">
    <description text=""/>
    </ability>

 </skillDB>
```

## See Also:
[Skill System Reference](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Skill-System-Reference)