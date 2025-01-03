This page displays tags and attributes related to buffs and how to use them.

1. [Attack Buffs](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#attack-buffs)<br/>
1.1. [Hit Buffs](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#hit-buffs)<br/>
1.2. [Kill Buffs](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#kill-buffs)
2. [Stat Buffs](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#stat-buffs)<br/>
2.1. [Primary Buff](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#primary-buff)<br/>
2.2. [Secondary Buff](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#secondary-buff)<br/>
2.3. [Resist Buff](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#resist-buff)<br/>
2.4. [Damage Buff](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#damage-buff)
3. [The Rest](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#the-rest)
4. [See Also](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs#see-also)

## Attack Buffs

### Hit Buffs
Hit buffs are cast upon hitting an enemy or getting hit. You can change the name and percentage, as well as what taxa triggers the spell.
<table>
 <tr>
  <th align="center" colspan="4">&lt;targetHitEffectBuff&gt;</th>
 </tr>
 <tr>
  <th align="center">Name</th>
  <th align="center">Input</th>
  <th align="center">Description</th>
  <th align="center">Example</th>
 </tr>
 <tr>
  <td>percentage</td>
  <td>0 - 100</td>
  <td>Percentage the spell will be cast upon hitting an enemy.</td>
  <td>percentage="50"</td>
 </tr>
 <tr>
  <td>name</td>
  <td>string</td>
  <td>The spell to cast upon hitting an enemy.</td>
  <td>name="Rockburst"</td>
 </tr>
 <tr>
  <td>after</td>
  <td>1 - inf</td>
  <td>N.A.</td>
  <td>after="1"</td>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Enemy-Types-(Taxa)">taxa</a></td>
  <td>string</td>
  <td>What kind of enemies are affected by this targetHitEffectBuff.</td>
  <td>taxa="Animal"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;playerHitEffectBuff&gt;</th>
 </tr>
 <tr>
  <th align="center">Name</th>
  <th align="center">Input</th>
  <th align="center">Description</th>
  <th align="center">Example</th>
 </tr>
 <tr>
  <td>percentage</td>
  <td>0 - 100</td>
  <td>Percentage the spell will be cast upon getting hit.</td>
  <td>percentage="35"</td>
 </tr>
 <tr>
  <td>name</td>
  <td>string</td>
  <td>The spell to cast upon getting hit.</td>
  <td>name="Defend"</td>
 </tr>
 <tr>
  <td>after</td>
  <td>1 - inf</td>
  <td>N.A.</td>
  <td>after="1"</td>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Enemy-Types-(Taxa)">taxa</a></td>
  <td>string</td>
  <td>What kind of enemies will trigger this spell upon hitting you.</td>
  <td>taxa="Other"</td>
 </tr>
</table>

### Kill Buffs
Kill buffs are cast on enemy kill and playerkill.
<table>
 <tr>
  <th align="center" colspan="4">&lt;targetKillBuff&gt;</th>
 </tr>
 <tr>
  <th align="center">Name</th>
  <th align="center">Input</th>
  <th align="center">Description</th>
  <th align="center">Example</th>
 </tr>
 <tr>
  <td>percentage</td>
  <td>0 - 100</td>
  <td>Percentage that it will trigger on kill.</td>
  <td>percentage="20"</td>
 </tr>
 <tr>
  <td>name</td>
  <td>string</td>
  <td>Name of the buff to trigger upon enemy kill.</td>
  <td>name="Killing Blow"</td>
 </tr>
 <tr>
  <td>after</td>
  <td>1 - inf</td>
  <td>N.A.</td>
  <td>after="1"</td>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Enemy-Types-(Taxa)">taxa</a></td>
  <td>string</td>
  <td>What kind of enemy will trigger the buff.</td>
  <td>taxa="Animal"</td>
 </tr>
</table>

## Stat Buffs

### Primary Buff
Primary buffs alter the player's [primary stats](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Player-Statistics#primary-statistics).
<table>
 <tr>
  <th align="center" colspan="4">&lt;primaryBuff&gt;</th>
 </tr>
 <tr>
  <th align="center">Name</th>
  <th align="center">Input</th>
  <th align="center">Description</th>
  <th align="center">Example</th>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Player-Statistics#primary-statistics">id</a></td>
  <td>0 - 5</td>
  <td>The primary stat changed</td>
  <td>id="2"</td>
 </tr>
 <tr>
  <td>amount</td>
  <td>-inf - inf</td>
  <td>How much will be increased or decreased from this particular stat.</td>
  <td>amount="3"</td>
 </tr>
</table>

### Secondary Buff
Secondary buffs alter the player's [secondary stats](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Player-Statistics#secondary-stats).
<table>
 <tr>
  <th align="center" colspan="4">&lt;secondaryBuff&gt;</th>
 </tr>
 <tr>
  <th align="center">Name</th>
  <th align="center">Input</th>
  <th align="center">Description</th>
  <th align="center">Example</th>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Player-Statistics#secondary-stats">id</a></td>
  <td>0 - 23</td>
  <td>The secondary stat changed</td>
  <td>id="14"</td>
 </tr>
 <tr>
  <td>amount</td>
  <td>-inf - inf</td>
  <td>How much will be increased or decreased from this particular stat.</td>
  <td>amount="12"</td>
 </tr>
</table>

### Resist Buff
<table>
 <tr>
  <th align="center" colspan="4">&lt;resistbuff&gt;</th>
 </tr>
 <tr>
  <th align="center">Name</th>
  <th align="center">Input</th>
  <th align="center">Description</th>
  <th align="center">Example</th>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types#damage-per-floor">damagetype</a></td>
  <td>value</td>
  <td>How much the damage resistance will increase/decrease from the damagetype chosen.</td>
  <td>toxic="-14"</td>
 </tr>
</table>

### Damage Buff
<table>
 <tr>
  <th align="center" colspan="4">&lt;damagebuff&gt;</th>
 </tr>
 <tr>
  <th align="center">Name</th>
  <th align="center">Input</th>
  <th align="center">Description</th>
  <th align="center">Example</th>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types#damage-per-floor">damagetype</a></td>
  <td>value</td>
  <td>How much the damage will increase/decrease from the damagetype chosen.</td>
  <td>conflagratory="4"</td>
 </tr>
</table>

## The Rest
The other buffs only use 'percentage' and 'name', which respond to the percentage chance to cast a spell of a given name.
<table>
 <tr>
  <th align="center">Name</th>
  <th align="center">Activates On</th>
  <th align="center">Works in &lt;buff&gt;</th>
  <th align="center">Works on Items</th>
 </tr>
 <tr>
  <td>blockBuff</td>
  <td>Blocking enemy attack</td>
  <td>yes</td>
  <td>yes</td>
 </tr>
 <tr>
  <td>boozeBuff</td>
  <td>Drinking booze</td>
  <td>yes</td>
  <td>no</td>
 </tr>
 <tr>
  <td>consumeBuff</td>
  <td>Consuming (food, booze, potion)</td>
  <td>no</td>
  <td>no</td>
 </tr>
 <tr>
  <td>counterBuff</td>
  <td>Counter of enemy attack</td>
  <td>yes</td>
  <td>yes</td>
 </tr>
 <tr>
  <td>criticalBuff</td>
  <td>Critical hit on enemy</td>
  <td>yes</td>
  <td>yes</td>
 </tr>
 <tr>
  <td>crossbowShotBuff</td>
  <td>Shooting a crossbow</td>
  <td>no</td>
  <td>yes</td>
 </tr>
 <tr>
  <td>dodgeBuff</td>
  <td>Dodging an enemy attack</td>
  <td>yes</td>
  <td>yes</td>
 </tr>
 <tr>
  <td>foodBuff</td>
  <td>Eating food</td>
  <td>yes</td>
  <td>no</td>
 </tr>
 <tr>
  <td>thrownBuff</td>
  <td>Throwing</td>
  <td>no</td>
  <td>yes</td>
 </tr>
 <tr>
  <td>triggerOnCast</td>
  <td>Casting a mage skill</td>
  <td>no</td>
  <td>yes</td>
 </tr>
 <tr>
  <td>triggerOnDodge</td>
  <td>Dodging an enemy attack</td>
  <td>no</td>
  <td>yes</td>
 </tr>
</table>

(compatibility with items not tested)

## See Also:
[Skill System Reference](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Skill-System-Reference)

[Item System Reference](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-System-Reference)

[Damage](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types)

[Statistics](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Player-Statistics)