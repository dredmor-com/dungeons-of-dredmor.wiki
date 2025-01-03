Spells are stored in spellDB.xml. They are actually used for several things in Dungeons of Dredmor:
- Actual magical spells
- Any activated abilities gained from Skills
- Special monster attacks
- Special effects of items, wands and weapons
- Sub-effects of the spells themselves

Quite the handful! Because of this, the syntax for spells can be quite inconsistent at times. Let's try a few examples.
1. [Previous Setup](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Tutorial#previous-setup)
2. [Magic Spell](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Tutorial#magic-spell)
3. [Buffs](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Tutorial#buffs)
4. [Spell Mines](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Tutorial#spell-mines)
5. [Templates](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Tutorial#templates)
6. [Cooldown Ability](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Tutorial#cooldown-ability)
7. [Monster Spells](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Tutorial#monster-spells)
8. [See Also](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Tutorial#see-also)

## Previous Setup
Firstly, you'll need to setup a [directory](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/How-to-start-creating-a-mod#directory-structure) and [mod.xml](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/The-mod.xml-File#first-things-first) file. Afterwards, make a 'spellDB.xml' file. Make sure it starts with `<spellDB>` and ends with `</spellDB>`, or the XML bears will come get you. Now, you'll add one or more **spells** to this file. In keeping with the Holy Writ of XML, they each have to start with `<spell>` and end with `</spell>`. Pretty much nothing in the spells will be magically given away to your adventurer unless it's tied to an [item](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Creation-Tutorial), [ability](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Skill-Tutorial) or [monster](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Monster-Tutorial), so look up those tutorials if needed.

## Magic Spell
This is the Obvious Fireball spell from Promethean Magic:
```
<spell name="Obvious Fireball" type="missile" icon="skills/spells/fireball32.png" wand="1" >
	<requirements mp="18" savvyBonus="0.15" mincost="8"/>
	<effect type="damage" blasting="4" blastingF="0.2" affectscaster="1" />
	<anim sprite="sprites/sfx/flame_buff_loop/flame_buff_loop" frames="6" framerate="50" sfx="flame" />
	<impact sprite="sprites/sfx/fireball/fireball" frames="7" firstframe="0" framerate="90" centerEffect="1" sfx="explosion" />
	<effect type="trigger" spell="Flamefield 1" amount="0" />
	<effect type="trigger" spell="Fireball Effect" amount="0" />
	<description text="It's a giant fireball. It goes BOOM. Then with the burning. Oh god, the burning. What more do you want?" />
</spell>
```
Which isn't too obvious by itself. Let's take it one step at a time.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Attribute</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td rowspan="4">spell</td>
  <td>name="Obvious Fireball"</td>
  <td>The name of the spell. Other XML files will use this to call it.</td>
 </tr>
 <tr>
  <td>type="missile"</td>
  <td>This defines both what this spell can target and how it behaves once it's used. 'missile' targets any floor tile and shoots a missile at the target.</td>
 </tr>
 <tr>
  <td>icon="skills/spells/fireball32.png"</td>
  <td>Only used if the player has this spell as an ability. This icon appears on the Ability Bar.</td>
 </tr>
 <tr>
  <td>wand="1"</td>
  <td>Does absolutely nothing. This is why you keep your code tidy, children.</td>
 </tr>
 <tr>
  <td rowspan="3">requirements</td>
  <td>mp="18"</td>
  <td>MP (Mana) cost for this spell if it's an ability.</td>
 </tr>
 <tr>
  <td>savvyBonus="0.15"</td>
  <td>Each point of user's Savvy will reduce the MP cost by this much. In this case, 20 Savvy will reduce the MP cost to 18.<br/><br/>18 + ( 20 * 0.15 ) = 18 - 3 = 15</td>
 </tr>
 <tr>
  <td>mincost="8"</td>
  <td>Minimum MP cost of this spell, no matter how much Savvy the user has.</td>
 </tr>
 <tr>
  <td rowspan="4">effect</td>
  <td>type="damage"</td>
  <td>Effect is the most common tag in spells, being used for a variety of... effects. In this case, the effect is to deal direct damage to whatever it hits. More effects can be found on the <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Effects">Spell Effects</a> page.</td>
 </tr>
 <tr>
  <td>blasting="4"</td>
  <td>Each type of damage is described by its own name, so this does 4 Blasting damage.</td>
 </tr>
 <tr>
  <td>blastingF="0.2"</td>
  <td>Each point of the users Magic Power will add 0.2 damage to the effect.</td>
 </tr>
 <tr>
  <td>affectscaster="1"</td>
  <td>If the caster is dimwitted enough to target their own tile with this, they will take damage.</td>
 </tr>
 <tr>
  <td rowspan="4">anim</td>
  <td>sprite="..."</td>
  <td>The directory with the images that will make up the animation for this spell.</td>
 </tr>
 <tr>
  <td>frames="6"</td>
  <td>There are 6 images in the used directory. To use another number would call madness.</td>
 </tr>
 <tr>
  <td>framerate="50"</td>
  <td>Just how fast these images will be cycling around.</td>
 </tr>
 <tr>
  <td>sfx="flame"</td>
  <td>One of the items from soundfx.xml, defines the sound this spell makes.</td>
 </tr>
 <tr>
  <td rowspan="3">impact</td>
  <td>sprite="..."</td>
  <td>'impact' is only used for missile spells. In this case, 'anim' will play while the missile is flying through the air, and 'impact' will play when the spell actually hits.</td>
 </tr>
 <tr>
  <td>firstframe="0"</td>
  <td>The first frame for this animation. In most tidily ordered animations, the starting frame is zero, so it's actually unclear why this attribute was implemented.</td>
 </tr>
 <tr>
  <td>centerEffect="1"</td>
  <td>For sizable animations, center the graphics on the targt square.</td>
 </tr>
 <tr>
  <td rowspan="3">effect</td>
  <td>type="trigger"</td>
  <td>The "trigger" effect is the programmer's friend. It lets you call another spell from within this spell.</td>
 </tr>
 <tr>
  <td>spell="Flamefield 1"</td>
  <td>The spell that will be called, in this case, Flamefield 1: a "spell mine" that blankets the area around the target in flames.</td>
 </tr>
 <tr>
  <td>amount="0"</td>
  <td>'amount' means different things for each effect tag. For 'trigger' effects, it means to wait a given amount of turns before triggering the spell or, in this case, it will take immediate effect.</td>
 </tr>
 <tr>
  <td>description</td>
  <td>text="..."</td>
  <td>This also only appears if the player were to equip this as an ability. Describes the spell when you mouse over it on the Ability bar.</td>
 </tr>
</table>

## Buffs
Buffs have their own special syntax inside the spells. We'll review a monster attack that grants a debuff, the alarming Diggle Plague.
```
<spell name="Diggle Plague" type="target" icon="skills/diggle_plague32.png" >
	<buff useTimer="1" time="24" allowstacking="0" stacksize="1" self="0" icon="skills/diggle_plague64.png" smallicon="skills/diggle_plague32.png" bad="1" >
		<primarybuff id="0" amount="-3"/> <!-- Burliness -->
		<primarybuff id="1" amount="-3"/> <!-- Sagacity -->
		<primarybuff id="2" amount="-3"/> <!-- Nimbleness -->
		<secondarybuff id="0" amount="-5"/> <!-- hp -->
		<secondarybuff id="6" amount="-5"/> <!-- dodge -->
		<resistbuff crushing="-1" hyperborean="-1" toxic="-1" />
		<!-- oh yes, it'll get nasty -->
		<targetHitEffectBuff percentage="10" name="Diggle Plague" />
		<playerHitEffectBuff percentage="5" name="Diggle Plague" />
	</buff>
	<description text="It's the dreaded Diggle Plague! Run away and blast it with fireballs: it's the only way to be sure." />
</spell>
```
This one is used as a monster ability (and sometimes triggered by being hit), so it doesn't have an ability icon or MP cost. It does not have effects other than the buff, otherwise they'd be either before or after the `<buff></buff>` block. Let's look at the structure of the buff bit.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Attribute</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td rowspan="7">buff</td>
  <td>useTimer="1"</td>
  <td>A boolean indicating if the debuff fades away after some time. In this case, it will disappear after the 'time' attribute tells it to.</td>
 </tr>
 <tr>
  <td>time="24"</td>
  <td>When 'useTimer' is set to '1', this is the amount of turns it will take to disappear. Right here, it indicates the debuff will run out after 24 turns.</td>
 </tr>
 <tr>
  <td>allowstacking="0"</td>
  <td>A boolean to determine if this debuff has stacking effects or not. In here, we're telling it not to stack.</td>
 </tr>
 <tr>
  <td>stackSize="1"</td>
  <td>When 'allowstacking' is '1', this determines how big the stack can be before it stops increasing. Here, we're saying the maximum allowed stack size is '1', although it doesn't do much when we already said we don't want to stack this debuff.</td>
 </tr>
 <tr>
  <td>icon="skills/diggle_plague64.png"</td>
  <td>The icon the player sees when they're affected by this buff.</td>
 </tr>
 <tr>
  <td>smallicon="skills/diggle_plague32.png"</td>
  <td>The icon that appears on a monster's description when affected by this buff.</td>
 </tr>
 <tr>
  <td>bad="1"</td>
  <td>A boolean to say whether this is a buff or a debuff. It's important for items that remove debuffs, like Potions of Purity or Zodiac Wands. In this case, it's a debuff and these rules will apply.</td>
 </tr>
 <tr>
  <td rowspan="2">primarybuff</td>
  <td>id="0"</td>
  <td rowspan="2">This specific tag can only appear inside 'buff' tags. It denotes a buff to one of the six primary stats by a given amount. In this case, a 3 point <b><i>decrease</i></b> to the P. Stat. with id '0' (Burliness).</td>
 </tr>
 <tr>
  <td>amount="-3"</td>
 </tr>
 <tr>
  <td rowspan="2">secondarybuff</td>
  <td>id="0"</td>
  <td rowspan="2">Much like the latter, only for the 'buff' tag section. This time, it's for the secondary stats, given an specific id and amount. For this case, a 5 point <b><i>decrease</i></b> to the S. Stat. with id '0' (Maximum HP).</td>
 </tr>
 <tr>
  <td>amount="-5"</td>
 </tr>
 <tr>
  <td>resistbuff</td>
  <td>crushing="-1"</td>
  <td>Buffs/debuffs defenses. 'damagebuff' has exactly the same syntax, but affects damage instead. It uses keywords for typing, like 'crushing'. In our case, it reduces Crushing Resistance by 1. There's more values with an easily discernible similarity.</td>
 </tr>
 <tr>
  <td rowspan="2">targetHitEffectBuff</td>
  <td>percentage="10"</td>
  <td rowspan="2">This was also mentioned in the <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Skill-Tutorial>Skill Tutorial</a>. In fact, any of the buffs present there should be usable. 'percentage' indicates the chance of triggering the spell given in 'name' to the target. In this case, a 10% chance to trigger Diggle Plague. Keep in mind that spells that haven't been declared yet in the XML file won't trigger, so it's suggested that you declare them beforehand.</td>
 </tr>
 <tr>
  <td>name="Diggle Plague"</td>
 </tr>
</table>

## Spell Mines
Spell mines are used for magical "traps" that lay waiting until an enemy steps on them, an Area of Effect spells that hits everything in a given radius, or both - traps that explode into a huge area when stepped on! Some of these effects are also achievable with templates, so pick your poison.

## Templates
Spells with the type "template" will take in a predefined 'manual template' from the [manTemplates.xml](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Templates) file, triggering once for each marked square in the template. This is mainly used for 'spherical' and 'conical' spells in the original game, but nothing stops you from making insanely shaped spells.
```
<spell name="Dragon's Breath" type="template" templateID="30" anchored="1" icon="skills/spells/dragons_breath32.png" wand="1">
	<requirements mp="10" savvyBonus="0.26" mincost="3" />
	<effect burn="1" type="damage" conflagratory="4" conflagratoryF="0.20" blasting="2" blastingF="0.1" />
	<effect type="trigger" spell="Dragon's Breath 1" amount="0" />
	<effect type="trigger" spell="Dragon's Breath 2" amount="0" />
	<anim sprite="sprites/sfx/combust_hit/combust_hit" frames="7" firstframe="2" framerate="35" sfx="flame" centerEffect="1"/>
        <description text="You can belch forth a jet of flame, not unlike that incident with the wager involving an entire barrel of Dwarven Rum. It sets anything in the way, including the floor, on fire."/>
</spell>
```
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Attribute</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td rowspan="3">spell</td>
  <td>type="template"</td>
  <td>This spell will use a given template and trigger effects based on that template's tiles.</td>
 </tr>
 <tr>
  <td>templateID="30"</td>
  <td>Template ID 30, for instance, is a tile in front fo the player, later triggering spells with templates 31 and 32 on the same turn for a "moving wave of fire" effect.</td>
 </tr>
 <tr>
  <td>anchored="1"</td>
  <td>Centers the spell on the player and rotates it to the player's direction. The original templates are always drawn facing "north", or upwards on the screen.</td>
 </tr>
</table>

## Cooldown Ability
An ability on a cooldown is mostly the same as a spell, except it loses the `<requirements>` portion and gets the `downtime` attribute. As an example, here is the Obvious Fireball spell if it was an ability that cost no MP and took 32 turns to be usable again:
```
<spell name="Obvious Fireball" type="missile" icon="skills/spells/fireball32.png" downtime="32" >
	<effect type="damage" blasting="4" blastingF="0.2" affectscaster="1" />
	<anim sprite="sprites/sfx/flame_buff_loop/flame_buff_loop" frames="6" framerate="50" sfx="flame" />
	<impact sprite="sprites/sfx/fireball/fireball" frames="7" firstframe="0" framerate="90" centerEffect="1" sfx="explosion" />
	<effect type="trigger" spell="Flamefield 1" amount="0" />
	<effect type="trigger" spell="Fireball Effect" amount="0" />
	<description text="It's a giant fireball. It goes BOOM. Then with the burning. Oh god, the burning. What more do you want?" />
</spell>
```

## Monster Spells
Spells usable by monsters typicalle have no mana cost or downtime, since monsters just use them randomly, and a couple of extra fields.
```
<spell name="Corrupt Equipment" type="target" icon="skills/spells/radiant_aura32.png" wand="0">
   <anim sprite="sprites/sfx/acid_bolt/acid_bolt" frames="3" framerate="80" sfx="missile" />
   <effect type="corrupt" amount="1"/>
   <description text="Used by blobbies to grind your equipment to dust." monsterText="corrupts your equipment!"/>
   <ai hint="target"/>
</spell>
```
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Attribute</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>description</td>
  <td>mosnterText="corrupts your equipment!"</td>
  <td>This text will appear on the text log at the top of the screen (known as a Ticker) when this spell is used.</td>
 </tr>
 <tr>
  <td>ai</td>
  <td>hint="target"</td>
  <td>A hint to the monster AI on how to use this spell. The available values are 'target', 'ally' or 'self'.</td>
 </tr>
</table>

## See Also:
[Spell Effects](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Effects)