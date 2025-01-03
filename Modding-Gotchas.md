Dredmor's XML modding is inconsistent code-wise. The following gotchas will help you debug your code without extensive testing.

1. [Gotchas](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Modding-Gotchas#gotchas)<br/>
1.1. [Dungeon Levels](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Modding-Gotchas#dungeon-levels)<br/>
1.2. [Item Levels](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Modding-Gotchas#item-levels)<br/>
1.3. [Percent, Percentage or Amount?](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Modding-Gotchas#percent-percentage-or-amount)<br/>
1.4. [Skill Levels](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Modding-Gotchas#skill-levels)

## Gotchas
### Dungeon Levels
Let's say we want to assign something between dungeon levels 1 and 10. This is done differently across XML files:
<table>
 <tr>
  <th></th>
  <th align = "center">Floor 1</th>
  <th align = "center">Floor 10</th>
 </tr>
 <tr>
  <td>monsterDB.xml</td>
  <td><code>&lt;monster level="0"/&gt;</code></td>
  <td><code>&lt;monster level="9"/&gt;</code></td>
 </tr>
 <tr>
  <td>rooms.xml</td>
  <td><code>&lt;flags minLevel="0" maxLevel="0"/&gt;</code></td>
  <td><code>&lt;flags minLevel="9" maxLevel="9"/&gt;</code></td>
 </tr>
 <tr>
  <td>itemDB.xml<sup>1</sup></td>
  <td><code>&lt;item level="1"/&gt;</code></td>
  <td><code>&lt;item level="10"/&gt;</code></td>
 </tr>
</table>
<sup>1</sup>see Item Levels for armour levels

### Item Levels
Non-armour items need the `level=""` parameter in its `<item>`-tag, e.g. `<item name="Bronze Dagger" level="3"/>`.<br/>
On the other hand, all Armour has its own tag and parameter: `<armour level=""/>`.

### Percent, Percentage or Amount?
<table>
 <tr>
  <th align = "center">Type</th>
  <th align = "center">Code</th>
  <th align = "center">Value Type</th>
  <th align = "center">Example</th>
 </tr>
 <tr>
  <td>Most spell effects</td>
  <td><code>percent=""</code></td>
  <td>A percentage (0-100)</td>
  <td><code>&lt;effect type="trigger" spell="Target Sleep" percent="50"/&gt;</code></td>
 </tr>
 <tr>
  <td>Buffs</td>
  <td><code>percentage=""</code></td>
  <td>A percentage (0-100)</td>
  <td><code>&lt;targetHitEffectBuff percentage="50" name="Target Sleep"/&gt;</code></td>
 </tr>
 <tr>
  <td>Some spell effects</td>
  <td><code>amount=""</code></td>
  <td>A whole amount (1, 2, 3...)</td>
  <td><code>&lt;effect type="sleep" amount="2"/&gt;</code></td>
 </tr>
</table>

### Skill Levels
Skilltrees consist of several levels, `startSkill="1"` and `level="0"` to `level="7"`.
<table>
 <tr>
  <th align = "center">Code</th>
  <th align = "center">Level-Ups Needed</th>
  <th align = "center">Description</th>
 </tr>
 <tr>
  <td><code>startSkill="1"</code></td>
  <td>None</td>
  <td>The icon to the far left of the Skill Book, with a description of the skill tree.</td>
 </tr>
 <tr>
  <td><code>level="0"</code></td>
  <td>None</td>
  <td>The skill you get when taking the skill tree, a.k.a. Starting Skill.</td>
 </tr>
 <tr>
  <td><code>level="n"</code></td>
  <td>n</td>
  <td>The 'n+1'th skill in the Skill Book. The biggest value of 'n' is 7, for a maximum of 8 skills in 
 the skill tree.</td>
 </tr>
</table>
