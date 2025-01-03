This page contains information about the whole Skill System, detailing how skills and abilities are made.

1. [Skilltree](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Skill-System-Reference#skilltree)
2. [Skill / Ability](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Skill-System-Reference#skill--ability)
3. [See Also](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Skill-System-Reference#see-also)

## Skilltree
The skilltree's name, subtype, achievement and description are customizable with the `<skill>` tag. The `<art>` tag is for the skilltree's image. `<loadout>` can be called multiple times to give more different items on skilltree select and gamestart.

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
  <td>Shows up in-game as the skill's name.</td>
  <td>name="Swords"</td>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Taken-Skill-ID's">id</a></td>
  <td>0 - inf</td>
  <td>Unique number, usually very high to not conflict with other skills.</td>
  <td>id="738001"</td>
 </tr>
 <tr>
  <td>skillName</td>
  <td>string</td>
  <td>Unique name, can be used instead of id.</td>
  <td>skillName="Swords"</td>
 </tr>
 <tr>
  <td rowspan="4"><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Levelling">type</a></td>
  <td>string</td>
  <td>What type of stats you earn on level up.</td>
  <td rowspan="4">type="warrior"</td>
 </tr>
 <tr>
  <td>"warrior"</td>
  <td>This skill earns you Warrior stats on level up.</td>
 </tr>
 <tr>
  <td>"rogue"</td>
  <td>Obviously, this'd earn you rogue stats.</td>
 </tr>
 <tr>
  <td>"wizard"</td>
  <td>... you get the idea.</td>
 </tr>
 <tr>
  <td>achievement</td>
  <td>string</td>
  <td>What achievement this skill will activate upon reaching the last perk. Not for use in modding.</td>
  <td>achievement="ACHIEVEMENT_SWORD_MASTERY"</td>
 </tr>
 <tr>
  <td>description</td>
  <td>string</td>
  <td>A funny/introductive/educative/informative description.</td>
  <td>description="Why walk all the way over to someone to stab them? The polearm is the lazy pweson's answer to melee combat.</td>
 </tr>
 <tr>
  <td>deprecated</td>
  <td>boolean</td>
  <td>The Gaslamp way of telling XML-readers that this skill will never show up in-game.</td>
  <td>deprecated="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;art&gt;</th>
 </tr>
 <tr>
  <td>icon</td>
  <td>path</td>
  <td>The path to this skill's icon (showing up on the skill selection screen and in-game).</td>
  <td>icon="skills/daggery64.png"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;loadout&gt;</th>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Types">type</a></td>
  <td>string</td>
  <td>Type of item you spawn with by taking this skill.</td>
  <td>type="weapon"</td>
 </tr>
 <tr>
  <td>subtype</td>
  <td>string</td>
  <td>Specific item name for the item type you want the player to spawn with.</td>
  <td>subtype="Iron Sword"</td>
 </tr>
 <tr>
  <td>amount</td>
  <td>0 - inf</td>
  <td>Amount of the specific item or item type you will spawn with.</td>
  <td>amount="4"</td>
 </tr>
 <tr>
  <td>always</td>
  <td>boolean</td>
  <td>If you always spawn with this item, or if you spawn only with your total archetype levels in that class exceed your archetype levels in.<br/>For example, if you don't use <code>always="1"</code> on the loadout for a Wizard skill, you'll only get that item if you have more Wizard skills than any other archetype.</td>
  <td>always="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;flags&gt;</th>
 </tr>
 <tr>
  <td>deprecated</td>
  <td>boolean</td>
  <td>A flag that shows that this skill is deprecated.</td>
  <td>deprecated="1"</td>
 </tr>
 <tr>
  <td>noFood</td>
  <td>boolean</td>
  <td>Makes it so that the player can't eat food. Used in the Vampirism skill.</td>
  <td>noFood="1"</td>
 </tr>
</table>

NOTE: `<loadout type="weapon" subtype="apple" amount="1" always="1"/>` WILL ABSOLUTELY SPAWN A WEARABLE APPLE-WEAPON. TYPE DOESN'T HAVE TO BE WHAT IT'S ACTUALLY GOING TO SPAWN.

## Skill / Ability
The `<ability>` tag is for actual skills. You can change the name and image, determine if it's the starting skill or how many times you have to level up to get it. The description for the spell can be changed and you can set buffs for it. You can also make it trigger spells on hit/kill/any event, or just add a spell with a percentage chance to cast.
<table>
 <tr>
  <th align="center" colspan="4">&lt;ability&gt;</th>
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
  <td>Name for the ablity.</td>
  <td>name="Swordplay"</td>
 </tr>
 <tr>
  <td>icon</td>
  <td>path</td>
  <td>Path to the ability's icon.</td>
  <td>icon="skills/skill_sword.png"</td>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Taken-Skill-ID's">skill</a></td>
  <td>0 - inf</td>
  <td>Number corresponding to the skilltree it has to be in(!!).</td>
  <td>skill="738001"</td>
 </tr>
 <tr>
  <td>startskill</td>
  <td>boolean</td>
  <td>Indicates if the skill is a startskill, a.k.a. get it from choosing the skilltree, a.k.a. <b><i>the second image in the skilltree</i></b>.</td>
  <td>startskill="1"</td>
 </tr>
 <tr>
  <td>level</td>
  <td>0 - 8</td>
  <td>How many level-ups this skill will cost you to get (if you only choose from the skilltree, of course).</td>
  <td>level="1"</td>
 </tr>
 <tr>
  <td>learnrecipe</td>
  <td>string</td>
  <td>Name of the crafting recipe that is obtained as you learn this skill.</td>
  <td>learnrecipe="Clockwork Power-limb"</td>
 </tr>
 <tr>
  <td>giveitem</td>
  <td>string</td>
  <td>Name of the item that is obtained when you learn this skill.</td>
  <td>giveitem="Aluminum Helmet"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;description&gt;</th>
 </tr>
 <tr>
  <td>text</td>
  <td>string</td>
  <td>The text that makes you laugh so hard behind your PC. Yes, we know about that.</td>
  <td>text="You can bottle fame, brew glory, even put a stopper on death."</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;recoverybuff&gt;</th>
 </tr>
 <tr>
  <td>amount</td>
  <td>0 - 100</td>
  <td>Adds a percentage chance to recover shot bolts and thrown weaponry.</td>
  <td>amount="10"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;flags&gt;</th>
 </tr>
 <tr>
  <td>vmtheft</td>
  <td>boolean</td>
  <td>Whether the player can steal one item from an unchecked vending machine.</td>
  <td>vmtheft="1"</td>
 </tr>
 <tr>
  <td>opendoors</td>
  <td>boolean</td>
  <td>Whether the player can open doors without a lockpick.</td>
  <td>opendoors="1"</td>
 </tr>
 <tr>
  <td>storetheft</td>
  <td>boolean</td>
  <td>Whether the player can rob one item from an unchecked store without being noticed.</td>
  <td>storetheft="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="4"><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#primary-buff">&lt;primarybuff&gt;</a></th>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Player-Statistics#primary-statistics">id</a></td>
  <td>0 - 5</td>
  <td>The primary stat increased with choosing this skill.</td>
  <td>id="2"</td>
 </tr>
 <tr>
  <td>amount</td>
  <td>integer</td>
  <td>How much will be increased of this particular stat.</td>
  <td>amount="3"</td>
 </tr>
 <tr>
  <th align="center" colspan="4"><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#secondary-buff">&lt;secondarybuff&gt;</a></th>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Player-Statistics#secondary-stats">id</a></td>
  <td>0 - 23</td>
  <td>The secondary stat increased with choosing it.</td>
  <td>id="14"</td>
 </tr>
 <tr>
  <td>amount</td>
  <td>integer</td>
  <td>How much the stat will be increased.</td>
  <td>amount="12"</td>
 </tr>
 <tr>
  <th align="center" colspan="4"><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#resist-buff">&lt;resistbuff&gt;</a></th>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types">damagetype</a></td>
  <td>-inf - inf</td>
  <td>How much the damage will increase/decrease with the type from choosing this skill.</td>
  <td>toxic="-14"</td>
 </tr>
 <tr>
  <th align="center" colspan="4"><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#hit-buffs">&lt;targetHitEffectBuff&gt;</a></th>
 </tr>
 <tr>
  <td>percentage</td>
  <td>0 - 100</td>
  <td>Percentage the skill will actually cast a spell.</td>
  <td>percentage="50"</td>
 </tr>
 <tr>
  <td>name</td>
  <td>string</td>
  <td>The spell to cast upon hitting an enemy with this skill</td>
  <td>name="Rockburst"</td>
 </tr>
 <tr>
  <td>after</td>
  <td>boolean</td>
  <td>Makes this happen after other combat calculations.</td>
  <td>after="1"</td>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Enemy-Types-(Taxa)">taxa</a></td>
  <td>string</td>
  <td>What kind of enemies are affected by this buff.</td>
  <td>taxa="Animal"</td>
 </tr>
 <tr>
  <th align="center" colspan="4"><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#hit-buffs">&lt;playerHitEffectBuff&gt;</a></th>
 </tr>
 <tr>
  <td>percentage</td>
  <td>0 - 100</td>
  <td>Percentage the skill will actually cast a spell.</td>
  <td>percentage="35"</td>
 </tr>
 <tr>
  <td>name</td>
  <td>string</td>
  <td>The spell to cast upon being hit having acquired this skill.</td>
  <td>name="Defend"</td>
 </tr>
 <tr>
  <td>after</td>
  <td>boolean</td>
  <td>Makes this happen after other combat calculations.</td>
  <td>after="1"</td>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Enemy-Types-(Taxa)">taxa</a></td>
  <td>string</td>
  <td>What kind of enemies are affected by this buff.</td>
  <td>taxa="Animal"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;spell&gt;</th>
 </tr>
 <tr>
  <td>name</td>
  <td>string</td>
  <td>The spell you learn from taking this skill level.</td>
  <td>name="Lead into Gold"</td>
 </tr>
 <tr>
  <th align="center" colspan="4"><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#kill-buffs">&lt;targetKillBuff&gt;</a></th>
 </tr>
 <tr>
  <td>percentage</td>
  <td>0 - 100</td>
  <td>Percentage that this will trigger on kill.</td>
  <td>percentage="20"</td>
 </tr>
 <tr>
  <td>name</td>
  <td>string</td>
  <td>Name of the buff to trigger upon kill.</td>
  <td>name="Killing Blow"</td>
 </tr>
 <tr>
  <td>after</td>
  <td>boolean</td>
  <td>Makes this happen after other combat calculations.</td>
  <td>after="1"</td>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Enemy-Types-(Taxa)">taxa</a></td>
  <td>string</td>
  <td>What kind of enemies are affected by this buff.</td>
  <td>taxa="Animal"</td>
 </tr>
</table>

## See also:
[Skill Tutorial](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Skill-Tutorial)