Spell effects are effects of spell in the spellDB.xml file. A spell effect is added by having the tag `<effect type="type"/>`, where type is the name of the effect.
<table>
 <tr>
  <th align="center">Name</th>
  <th align="center">Description</th>
  <th align="center">Parameters</th>
 </tr>
 <tr>
  <td>All Effects</td>
  <td>N.A.</td>
  <td>
   <ul>
    <li><i>percent</i>: a number between 0 and 100 that is the percent chance to activate the effect.</li>
    <li><i>taxa</i>: the effect will only take place if the target has a taxa value of this. In 1.0.10 or later, this can be applied to monster names or family names such as Diggle or Sickly Diggle.</li>
    <li><i>affectsCorpses</i>: whether the effect affects corpses</li>
    <li><i>self</i>: denotes on some effects whether it affects the caster or the target.</li>
    <li><i>bad</i>: whether this should be cleansed by items such as Potions of Purity, Zodiac Wands, etc.</li>
    <li><i>bleed</i>: target will bleed</li>
    <li><i>burn</i>: target will burn</li>
    <li><i>sfx</i>: plays a specific sound effect</li>
    <li><i>secondaryScale</i>: (1.0.10) secondary stat to scale on instead of magic power</li>
    <li><i>primaryScale</i>: (1.0.10) primary stat to scale instead of magic power</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>ascenddungeonlevel</td>
  <td>(1.1.1) Moves the player up to the next highest floor if possible.</td>
  <td></td>
 </tr>
 <tr>
  <td>bleed</td>
  <td>Causes target to bleed.</td>
  <td></td>
 </tr>
 <tr>
  <td>blind</td>
  <td>Blinds the target for a short time.</td>
  <td></td>
 </tr>
 <tr>
  <td>blink</td>
  <td>Causes caster to blink</td>
  <td><li><i>skipanimation</i>: (1.1.1) if 1, do not play the defualt teleport animation.</li></td>
 </tr>
 <tr>
  <td>charm</td>
  <td>Charms target enemy as an ally for an amount of time.</td>
  <td><li><i>turns</i>: number of turns to charm.</li></td>
 </tr>
 <tr>
  <td>cleanseartifact</td>
  <td>Removes all corruption from target artifact.</td>
  <td></td>
 </tr>
 <tr>
  <td>confuse</td>
  <td>Confuses target for a short time</td>
  <td><li><i>amount</i>: unknown</li></td>
 </tr>
 <tr>
  <td>consumebooze</td>
  <td>Removes some booze from the player's inventory.</td>
  <td></td>
 </tr>
 <tr>
  <td>consumefood</td>
  <td>Removes some food from the player's inventory.</td>
  <td></td>
 </tr>
 <tr>
  <td>consumeanything</td>
  <td>(1.1.1) Consumes target item, applying effects if it's consumable. Otherwise, gives a random amount of food.</td>
  <td></td>
 </tr>
 <tr>
  <td>corrupt</td>
  <td>Adds a negative enchantment to a random enchanted item the player is wearing.</td>
  <td><li><i>amount</i>: unknown</li></td>
 </tr>
 <tr>
  <td>create</td>
  <td>Creates an impassable object</td>
  <td><ul>
    <li><i>turns</i>: number of turns for the object to stay</li>
    <li><i>objectSprite</i>: Path to image file of object</li>
  </ul></td>
 </tr>
 <tr>
  <td>damage</td>
  <td>Deals an amount of damage to the target.</td>
  <td>
   <ul>
    <li><i><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types">type</a></i>: the name and amount of a specific damage type</li>
    <li><i><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types">type</a>F</i>: the name and factor to multiply by some stat to apply bonus damage. Said stats can be defined by either of these:
     <ul>
      <li><i>primaryScale</i>: when present, uses the ID of a primary stat for calculation.</li>
      <li><i>secondaryScale</i>: when present, uses the ID of a secondary stat for calculation.</li>
      <li>default: if neither of the above are present, uses Magic Power for calculation.</li>
     </ul>
    </li>
    <li><i>affectsCaster</i>: if 0, the effect will not activate on the caster, if 1, the contrary will happen. Defaults to 0.</li>
    <li>midas<i></i>: creates zorkmids with an amount equal to the amount of damage dealt times the "midas scalar" tweak</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>dig</td>
  <td>Destroys targeted wall tiles.</td>
  <td><li><i>regenGFX</i>: if 1, all tiles' graphics will be regenerated, if 0, only the adjacent tiles will be.</li></td>
 </tr>
 <tr>
  <td>displace</td>
  <td>Causes the target to blink</td>
  <td></td>
 </tr>
 <tr>
  <td>drunkenness</td>
  <td>(1.1.1) Causes the target to become more drunk.</td>
  <td><li><i>amount</i>: the amount of drunkenness to give</li></td>
 </tr>
 <tr>
  <td>dot</td>
  <td>Activates a spell every turn for a short time.</td>
  <td>
   <ul>
    <li><i>spell</i>: name of the spell to activate</li>
    <li><i>amount</i>: number of turns for dot to last</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>drain</td>
  <td>Acts exactly like damage but heals the caster for the total amount of damage dealt.</td>
  <td>
   <ul>
    <li><i><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types">type</a></i>: the name and amount of a specific damagetype</li>
    <li><i><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types">type</a>F</i>: The name and factor to multiply with Magic Power to calculate bonus damage</li>
    <li><i>affectsCaster</i>: if 0, the effect will not affect the caster, if 1, it will affect them. 0 by default.</li>
    <li><i>midas</i>: creates zorkmids with an amount equal to the amount of damage dealt times the "midas scalar" tweak</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>drainMana</td>
  <td>Drains a certain percent of mana from the target if it is the player.</td>
  <td><li><i>amount</i>: percentage of mana to drain</li></td>
 </tr>
 <tr>
  <td>drainCasterMana</td>
  <td>Drains a certain percent of mana from the player</td>
  <td><li><i>amount</i>: percentage of mana to drain</li></td>
 </tr>
 <tr>
  <td>dropItem</td>
  <td>(1.1.1) Drops a random item from the player's belt</td>
  <td></td>
 </tr>
 <tr>
  <td>fear</td>
  <td>Causes fear</td>
  <td><li><i>amount</i>: number of turns to cause fear for</li></td>
 </tr>
 <tr>
  <td>findrecipe</td>
  <td>(1.1.1) Causes the player to be granted a random hidden recipe</td>
  <td></td>
 </tr>
 <tr>
  <td>grabitem</td>
  <td>(1.1.1) Picks up a target item on the floor and places it in the player's inventory.</td>
  <td></td>
 </tr>
 <tr>
  <td>grantxp</td>
  <td>Gives the player experience points.</td>
  <td><li><i>amount</i>: the amount of experience points the effect grants.</li></td>
 </tr>
 <tr>
  <td>heal</td>
  <td>Heals the target</td>
  <td>
   <ul>
    <li><i>amount</i>: base amount to heal</li>
    <li><i>amountF</i>: amount to be multiplied by Magic Power to get a number for healing</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>knock</td>
  <td>Knocks back the target 1 - 3 tiles from the caster</td>
  <td><li><i>amount</i>: no noticeable effect</li></td>
 </tr>
 <tr>
  <td>lockdown</td>
  <td>Roots the target to the spot for a certain amount of time.</td>
  <td><li><i>amount</i>: number of turns to lock down</li></td>
 </tr>
 <tr>
  <td>magicmapping</td>
  <td>Reveals the map of the entire dungeon floor</td>
  <td></td>
 </tr>
 <tr>
  <td>manipulateobject</td>
  <td>(1.1.1) Activates a lever, opens an unlocked door or chest, or closes a door</td>
  <td></td>
 </tr>
 <tr>
  <td>moverandomcurse</td>
  <td>(1.1.0) Moves a random debuff on the caster to the target</td>
  <td><li><i>buffTag</i>: if given, move only debuffs with this tag</li></td>
 </tr>
 <tr>
  <td>movecurses</td>
  <td>(1.1.0) Moves all debuffs from the caster to the target</td>
  <td><li><i>buffTag</i>: if given, move only debuffs with this tag</li></td>
 </tr>
 <tr>
  <td>oil</td>
  <td>Puts oil on targets, the effect of that oil is unknown</td>
  <td><li><i>amount</i>: unknown</li></td>
 </tr>
 <tr>
  <td>pacify</td>
  <td>Causes the target to become peaceful and stop attacking the player</td>
  <td><li><i>amount</i>: unknown</li></td>
 </tr>
 <tr>
  <td>paralyze</td>
  <td>Paralyzes the target for a certain time if not resisted</td>
  <td>
   <ul>
    <li><i>amount</i>: this effect might cast once out of every given amount.</li>
    <li><i>turns</i>: number of turns to paralyze for</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>randomizeartifact</td>
  <td>After a dialog box asking if the player wants to randomize an artifact, randomizes the stats of the enchantments if it does not fail</td>
  <td></td>
 </tr>
 <tr>
  <td>randomizewand</td>
  <td>Changes targeted wand into any other wand, keeping the same charge</td>
  <td></td>
 </tr>
 <tr>
  <td>randomuncurse</td>
  <td>(1.1.1) Removes a random debuff from the target</td>
  <td><li><i>buffTag</i>: if given, move only debuffs with this tag</li></td>
 </tr>
 <tr>
  <td>rechargeanvil</td>
  <td>Recharges an Anvil of Krong if it has not already been recharged</td>
  <td></td>
 </tr>
 <tr>
  <td>removemonster</td>
  <td>(1.1.1) Immediately removes a monster without killing it (disabled for named monsters)</td>
  <td></td>
 </tr>
 <tr>
  <td>resetrandomcooldown</td>
  <td>(1.1.1) Resets the cooldown of a random spell that is on cooldown</td>
  <td></td>
 </tr>
 <tr>
  <td>resetcooldowns</td>
  <td>(1.1.1) Resets the cooldowns of all spells on cooldown</td>
  <td></td>
 </tr>
 <tr>
  <td>rechargewand</td>
  <td>Deprecated and useless as of 1.08, previously removed all entropy from targeted wand</td>
  <td></td>
 </tr>
 <tr>
  <td>removebuffbyname</td>
  <td>(1.0.10) removes any number of stacks of a buff from the target</td>
  <td>
   <ul>
    <li><i>name</i>: name of the buff</li>
    <li><i>amount</i>: number of stacks to remove. 0 removes all.</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>removeinvisibility</td>
  <td>Causes target enemy or trap to become visible permanently</td>
  <td></td>
 </tr>
 <tr>
  <td>rift</td>
  <td>Summons a rift object as in Tenebrous Rift</td>
  <td></td>
 </tr>
 <tr>
  <td>root</td>
  <td>Paralyzes the target for a certain time if not resisted</td>
  <td></td>
 </tr>
 <tr>
  <td>sacrificeartifact</td>
  <td>After opening a dialog box asking of the player wants to send targeted artifact to museum, removes targeted artifact if agreed and gives experience based on its value</td>
  <td></td>
 </tr>
 <tr>
  <td>shout</td>
  <td>Causes target monster to detect the player</td>
  <td></td>
 </tr>
 <tr>
  <td>sleep</td>
  <td>Puts the target to sleep if not resisted</td>
  <td>
   <ul>
    <li><i>amount</i>: this effect might work once out of every given amount.</li>
    <li><i>turns</i>: number of turns to cause sleep for</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>spawn</td>
  <td>Gives the player a specific item</td>
  <td>
   <ul>
    <li><i>itemname</i>: the item to give. Can be one of the following:
     <ul>
      <li>A specific item</li>
      <li>randomgem: gives a random gem</li>
      <li>randommushroom: gives a random mushroom</li>
      <li>randomrind: gives a random ring</li>
     </ul>
    </li>
    <li><i>amount</i>: amount of said item to spawn</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>spawnitematlocation</td>
  <td>Places an item at target location</td>
  <td>
   <ul>
    <li><i>itemName</i>: name of the item to spawn</li>
    <li><i>amount</i>: amount of said item to spawn</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>spawnitemfromlist</td>
  <td>spawns an item from the options given at item location</td>
  <td><li>Uses none, instead using <code>&lt;option nam=""/&gt;</code> child tags, where 'name' is the name of an item.</li></td>
 </tr>
 <tr>
  <td>spellpoints</td>
  <td>Grants the player an amount of mana</td>
  <td>
   <ul>
    <li><i>amount</i>: base amount of mana to give</li>
    <li><i>amountF</i>: amount to be multiplied by Magic Power to get a number of mana to give</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>suction</td>
  <td>Pulls target monster to a space adjacent to the player. May cause bleeding.</td>
  <td></td>
 </tr>
 <tr>
  <td>summon</td>
  <td>Summons a monster of specific type as a pet of the player</td>
  <td>
   <ul>
    <li><i>monsterType</i>: name of the monster to spawn</li>
    <li><i>amount</i>: max number to spawn (will not spawn if summons is greater than or equal to this</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>summonhostile</td>
  <td>(1.0.10) Summons a monster of a specific type that is neither hostile to nor a pet of the player</td>
  <td><li><i>monsterType</i>: name of monster to spawn</li></td>
 </tr>
 <tr>
  <td>swapwithmonster</td>
  <td>(1.1.1) Swaps the players' place with target monster. If the monster is above or in water, the player will drown.</td>
  <td><li><i>skipanimation</i>: if 1, do not play the default teleport animation</li></td>
 </tr>
 <tr>
  <td>targetblink</td>
  <td>Blinks the caster without animation</td>
  <td></td>
 </tr>
 <tr>
  <td>teleport</td>
  <td>Teleports to target tile</td>
  <td><li><i>skipanimation</i>: (1.1.1) if 1, do not play the default teleport animation</li></td>
 </tr>
 <tr>
  <td>transformmonster</td>
  <td>(1.1.1) Transforms monster into another random monster for this floor (disabled for named monsters)</td>
  <td></td>
 </tr>
 <tr>
  <td>trigger</td>
  <td>Activates another spell</td>
  <td>
   <ul>
    <li><i>spell</i>: name of the spell to activate</li>
    <li><i>amount</i>: turns to delay activation of effect</li>
    <li><i>requirebuffontrigger</i>: (1.0.11) a boolean value, 1 or 0 that tells that a buff is required for the spell to trigger</li>
    <li><i>requirebuffontriggername</i>: (1.0.11) if requirebuccontrigger is 1, the name of a buff that is required on the caster for the spell to trigger</li>
    <li><i>requirebuffonnoytrigger</i>: (1.0.11) a boolean value, 1 or 0 that tells that a buff is required not to be active for the spell to trigger</li>
    <li><i>requirebuffonnottriggername</i>: (1.0.11) if requirebuccontrigger is 1, the name of a buff that is required not to be on the caster for the spell to trigger</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>triggerfromlist</td>
  <td>triggers one of the spells given</td>
  <td><li>Uses none, instrad uses child tags <code>&lt;option name=""/&gt;</code> where name's value is the name of a spell</li></td>
 </tr>
 <tr>
  <td>uncurse</td>
  <td>Removes all active bad buffs and DOTs from the target if it is the player</td>
  <td>
   <ul>
    <li><i>amount</i>: unknown</li>
    <li><i>buffTag</i>: (1.1.1) if given, remove only debuffs with this tag</li>
   </ul>
  </td>
 </tr>
</table>

## See Also
[Spell Types](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Types)

[Templates](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Templates)