This page will explain the system behind the Monster tag and its different components.
1. [Monster Tag](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Monster-System-Reference#monster-tag)
2. [Notes](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Monster-System-Reference#notes)
3. [See Also](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Monster-System-Reference#see-also)

## Monster Tag

<table>
 <tr>
  <th align="center" colspan="4">&lt;monster&gt;</th>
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
  <td>The reference name for the monster. Shows up in-game as if there's no <i>displayName</i> given.</td>
  <td>name="Diggle"</td>
 </tr>
 <tr>
  <td>displayName</td>
  <td>string</td>
  <td>The in-game name for the monster. Has priority over <i>name</i>.</td>
  <td>displayName="Summoned Slime"</td>
 </tr>
 <tr>
  <td>level</td>
  <td>value</td>
  <td>The dungeon level (minus one) this creature spawns in.</td>
  <td>level="0"</td>
 </tr>
 <tr>
  <td>maxspawns</td>
  <td>value</td>
  <td>The upper limit to the amount of times this monster can spawn on a floor.</td>
  <td>maxspawns="1"</td>
 </tr>
 <tr>
  <td rowspan="5">splat</td>
  <td>value</td>
  <td>What kind of gibs this monster splashes around when hurt or dead. They can be the following:</td>
  <td rowspan="5">splat="blood"</td>
 </tr>
 <tr>
  <td>blood</td>
  <td>The gibs are red.</td>
 </tr>
 <tr>
  <td>goo</td>
  <td>The gibs are green.</td>
 </tr>
 <tr>
  <td>ichor</td>
  <td>The gibs are black.</td>
 </tr>
 <tr>
  <td>ectoplasm</td>
  <td>The gibs are white/lightblue.</td>
 </tr>
 <tr>
  <td rowspan="4">terrain</td>
  <td>value</td>
  <td>The kind of terrain this monster can traverse. It can be one of the following:</td>
  <td rowspan="4">terrain="2"</td>
 </tr>
 <tr>
  <td>0</td>
  <td>Function unknown...</td>
 </tr>
 <tr>
  <td>1</td>
  <td>This monster is restricted to water tiles.</td>
 </tr>
 <tr>
  <td>2</td>
  <td>This monser can fly over water and lava.</td>
 </tr>
 <tr>
  <td>branch</td>
  <td>value</td>
  <td>Function unknown, although it is used on Lord Dredmor, its Tougher version and Brax with value -1)</td>
  <td>branch="-1"</td>
 </tr>
 <tr>
  <td>nobenefits</td>
  <td>boolean</td>
  <td>Function unknown, although it's used on the Gas Canister with value 1.</td>
  <td>nobenefits="1"</td>
 </tr>
 <tr>
  <td>horde</td>
  <td>boolean</td>
  <td>Whether this monster can show up in a <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#horde">horde object record</a>.</td>
  <td>horde="0"</td>
 </tr>
 <tr>
  <td>tiny</td>
  <td>boolean</td>
  <td>Whether an arrow will appear above this creature when it's behind a wall.</td>
  <td>tiny="1"</td>
 </tr>
 <tr>
  <td>special</td>
  <td>boolean</td>
  <td>Whether the monster will spawn without specifically being asked to.</td>
  <td>special="1"</td>
 </tr>
 <tr>
  <td>diggleHell</td>
  <td>boolean</td>
  <td>Whether the monster will show up in Diggle Hell.</td>
  <td>diggleHell="1"</td>
 </tr>
 <tr>
  <td>named</td>
  <td>boolean</td>
  <td>Named monsters have a halo around them, and their name won't be replaced with generated gibberish.</td>
  <td>named="1"</td>
 </tr>
 <tr>
  <td>taxa</td>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Enemy-Types-(Taxa)">taxa</a></td>
  <td>The taxa of the monster. This can also be a custom taxa like <a href="https://archive-community.dredmor.com/threads/sneaky-modding-tricks.3389/#post-37066">Avatar</a>.</td>
  <td>taxa="animal"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;pallete&gt;</th>
 </tr>
 <tr>
  <td>tint</td>
  <td>degrees</td>
  <td><a href="https://archive-community.dredmor.com/threads/can-someone-expansd-the-mod-wikis-articles-on-monster-editing.6769/">The hueshift in degrees from the parent sprite</a>. Only add if you want to hueshift a monster.</td>
  <td>tint="165"</td>
 </tr>
 <tr>
  <td>name</td>
  <td>path</td>
  <td>Function unknown...</td>
  <td>name="sprites/monster/deth/grim_deth.pal"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;idleSprite&gt;</th>
 </tr>
 <tr>
  <td>left</td>
  <td>path</td>
  <td>Path to the animation displayed when the monster is walking to the left. NOTE: there is no actual "idle" state for anyone but the player.</td>
  <td>left="sprites/monster/blobby/blobby_run_l.spr"</td>
 </tr>
 <tr>
  <td>right</td>
  <td>path</td>
  <td>Same as above, but for right.</td>
  <td>right="sprites/monster/blobby/blobby_run_r.spr"</td>
 </tr>
 <tr>
  <td>up</td>
  <td>path</td>
  <td>Same as above, but for up.</td>
  <td>up="sprites/monster/blobby/blobby_run_u.spr"</td>
 </tr>
 <tr>
  <td>down</td>
  <td>path</td>
  <td>Same as above, but for down.</td>
  <td>down="sprites/monster/blobby/blobby_run_d.spr"</td>
 </tr>
  <th align="center" colspan="4">&lt;attackSprite&gt;</th>
 </tr>
 <tr>
  <td>left</td>
  <td>path</td>
  <td>Path to the animation displayed when the monster attacks to the left.
  <td>left="sprites/monster/blobby/blobby_atk_l.spr"</td>
 </tr>
 <tr>
  <td>right</td>
  <td>path</td>
  <td>Same as above, but for right.</td>
  <td>right="sprites/monster/blobby/blobby_atk_r.spr"</td>
 </tr>
 <tr>
  <td>up</td>
  <td>path</td>
  <td>Same as above, but for up.</td>
  <td>up="sprites/monster/blobby/blobby_atk_u.spr"</td>
 </tr>
 <tr>
  <td>down</td>
  <td>path</td>
  <td>Same as above, but for down.</td>
  <td>down="sprites/monster/blobby/blobby_atk_d.spr"</td>
 </tr>
  <th align="center" colspan="4">&lt;beamSprite&gt;</th>
 </tr>
 <tr>
  <td>left</td>
  <td>path</td>
  <td>Path to the animation displayed when the monster is uses a beam spell to the left.</td>
  <td>left="sprites/monster/fire/fire_Atk_l.spr"</td>
 </tr>
 <tr>
  <td>right</td>
  <td>path</td>
  <td>Same as above, but for right.</td>
  <td>right="sprites/monster/fire/fire_Atk_r.spr"</td>
 </tr>
 <tr>
  <td>up</td>
  <td>path</td>
  <td>Same as above, but for up.</td>
  <td>up="sprites/monster/fire/fire_Atk_u.spr"</td>
 </tr>
 <tr>
  <td>down</td>
  <td>path</td>
  <td>Same as above, but for down.</td>
  <td>down="sprites/monster/fire/fire_Atk_d.spr"</td>
 </tr>
  <th align="center" colspan="4">&lt;hitSprite&gt;</th>
 </tr>
 <tr>
  <td>left</td>
  <td>path</td>
  <td>Path to the animation displayed when the monster gets hit from the left.</td>
  <td>left="sprites/monster/blobby/blobby_hit_l.spr"</td>
 </tr>
 <tr>
  <td>right</td>
  <td>path</td>
  <td>Same as above, but for right.</td>
  <td>right="sprites/monster/blobby/blobby_hit_r.spr"</td>
 </tr>
 <tr>
  <td>up</td>
  <td>path</td>
  <td>Same as above, but for up.</td>
  <td>up="sprites/monster/blobby/blobby_hit_u.spr"</td>
 </tr>
 <tr>
  <td>down</td>
  <td>path</td>
  <td>Same as above, but for down.</td>
  <td>down="sprites/monster/blobby/blobby_hit_d.spr"</td>
 </tr>
  <th align="center" colspan="4">&lt;morphSprites&gt;</th>
 </tr>
 <tr>
  <td>eatSprite</td>
  <td>path</td>
  <td>Path to the eating animation when the player is in monster morph.</td>
  <td>eatSprite="sprites/monster/diggle/diggle_eat.xml"</td>
 </tr>
 <tr>
  <td>drinkSprite</td>
  <td>path</td>
  <td>Same as above, but when drinking.</td>
  <td>drinkSprite="sprites/monster/diggle/diggle_drink.xml"</td>
 </tr>
 <tr>
  <td>levelupmSprite</td>
  <td>path</td>
  <td>Same as above, but when a male character levels up.</td>
  <td>levelupmSprite="sprites/monster/diggle/diggle_levelup_male.xml"</td>
 </tr>
 <tr>
  <td>levelupfSprite</td>
  <td>path</td>
  <td>Same as above, but for a female character.</td>
  <td>levelupfSprite="sprites/monster/diggle/diggle_levelup_female.xml"</td>
 </tr>
 <tr>
  <td>vanishSprite</td>
  <td>path</td>
  <td>Path to the animation when the player transforms back from its moprh.</td>
  <td>vanishSprite="sprites/monster/diggle/diggle_vanish.xml"</td>
 </tr>
 <tr>
  <td>longidleSprite</td>
  <td>path</td>
  <td>Same as <i>eatSprite</i>, but when the player stays idle for long enough.</td>
  <td>longidleSprite="sprites/monster/diggle/diggle_long_idle.xml"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;digSprites&gt;</th>
 </tr>
 <tr>
  <td>downSprite</td>
  <td>path</td>
  <td>Path to the animation displayed when the monster digs into the floor.</td>
  <td>downSprite="sprites/monster/diggle/diggle_dig.xml"</td>
 </tr>
 <tr>
  <td>upSprite</td>
  <td>path</td>
  <td>Same as above, but when the monster returns from below.</td>
  <td>upSprite="sprites/monster/diggle/diggle_pop.xml"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;castSpellSprite&gt;</th>
 </tr>
 <tr>
  <td>name</td>
  <td>path</td>
  <td>Path to the animation displayed when a monster casts a spell.</td>
  <td>name="sprites/monster/octo/Octo_cast.spr"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;dieSprite&gt;</th>
 </tr>
 <tr>
  <td>name</td>
  <td>path</td>
  <td>Path to the animation displayed when the monster dies.</td>
  <td>name="sprites/monster/blobby/blobby_die.spr"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;sfx&gt;</th>
 </tr>
 <tr>
  <td>attack</td>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Sound-Effects">sfx</a></td>
  <td>soundfx.xml name for the attack sound effect.</td>
  <td>attack="agar_attack"</td>
 </tr>
 <tr>
  <td>hit</td>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Sound-Effects">sfx</a></td>
  <td>Same as above, but for getting hit.</td>
  <td>hit="agar_damage"</td>
 </tr>
 <tr>
  <td>die</td>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Sound-Effects">sfx</a></td>
  <td>Same as above, but for death.</td>
  <td>die="agar_die"</td>
 </tr>
 <tr>
  <td>spell</td>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Sound-Effects">sfx</a></td>
  <td>Same as above, but for spell casts.</td>
  <td>spell="agar_cast"</td>
 </tr>
 <tr>
  <td>dig_in</td>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Sound-Effects">sfx</a></td>
  <td>Same as above, but when a monster burrows.</td>
  <td>dig_in="diggle_digs_in"</td>
 </tr>
 <tr>
  <td>dig_out</td>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Sound-Effects">sfx</a></td>
  <td>Same as above, but when a monster resurfaces.</td>
  <td>dig_out="diggle_digs_out"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;ai&gt;</th>
 </tr>
 <tr>
  <td>aggressiveness</td>
  <td>value</td>
  <td>Function unknown...</td>
  <td>aggressiveness="3"</td>
 </tr>
 <tr>
  <td>span</td>
  <td>value</td>
  <td>The maximal amount of turns the monster will chase the player without seeing him.</td>
  <td>span="4"</td>
 </tr>
 <tr>
  <td>spellPercentage</td>
  <td>percent</td>
  <td>How many times out of a hundred a monster will cast a spell on the &lt;spell&gt; tag on any turn.</td>
  <td>spellPercentage="5"</td>
 </tr>
 <tr>
  <td>stealgold</td>
  <td>boolean</td>
  <td>Function unknown...</td>
  <td>stealgold="1"</td>
 </tr>
 <tr>
  <td>stealPercentage</td>
  <td>percent</td>
  <td>Function unknown...</td>
  <td>stealPercentage="20"</td>
 </tr>
 <tr>
  <td>invisible</td>
  <td>boolean</td>
  <td>Whether this monster is permanently invisible.</td>
  <td>invisible="1"</td>
 </tr>
 <tr>
  <td>chicken</td>
  <td>boolean</td>
  <td>Whether the monster will run away from combat without a fear effect.</td>
  <td>chicken="1"</td>
 </tr>
 <tr>
  <td>cancharm</td>
  <td>boolean</td>
  <td>Whether the monster can be charmed.</td>
  <td>cancharm="0"</td>
 </tr>
 <tr>
  <td>canparalyze</td>
  <td>boolean</td>
  <td>Whether the monster can be paralyzed.</td>
  <td>canparalyze=20"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;spell&gt;</th>
 </tr>
 <tr>
  <td>name</td>
  <td>string</td>
  <td>The name of a spell that could be casted when a <i>spellPercentage</i> roll is successful. You can add multiple of this tag.</td>
  <td>name="Weak Electrobolt"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;onhit&gt;</th>
 </tr>
 <tr>
  <td>spell</td>
  <td>string</td>
  <td>Function unknown...</td>
  <td>spell="Weak Acid Pool"</td>
 </tr>
 <tr>
  <td>onechancein</td>
  <td>value</td>
  <td><i>spell</i> might trigger on a 1/value chance.</td>
  <td>onechancein="5"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;ondeath&gt;</th>
 </tr>
 <tr>
  <td>spell</td>
  <td>string</td>
  <td>The spell cast on monster death.</td>
  <td>spell="Fungal Death Spawn"</td>
 </tr>
 <tr>
  <td>percent</td>
  <td>percent</td>
  <td>The percent chance that <i>spell</i> is triggered on death.</td>
  <td>percent="45"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;stats&gt;</th>
 </tr>
 <tr>
  <td>numFig</td>
  <td>value</td>
  <td>The amount of levels the monster has in Fighter skills.</td>
  <td>numFig="2"</td>
 </tr>
 <tr>
  <td>numRog</td>
  <td>value</td>
  <td>Same, but in Rogue.</td>
  <td>numRog="2"</td>
 </tr>
 <tr>
  <td>numWiz</td>
  <td>value</td>
  <td>Same, but in Wizard.</td>
  <td>numWiz="2"</td>
 </tr>
 <tr>
  <td>xpValue</td>
  <td>value</td>
  <td>The amount of XP gained from slaying this monster.</td>
  <td>value="5"</td>
 </tr>
 <tr>
  <td>steal</td>
  <td>boolean</td>
  <td>Function unknown...</td>
  <td>steal="1"</td>
 </tr>
 <tr>
  <td>stealgold</td>
  <td>boolean</td>
  <td>Function unknown...</td>
  <td>stealgold="1"</td>
 </tr>
 <tr>
  <td>zomby</td>
  <td>boolean</td>
  <td>Whether this monster is a zomby, used to target Zomby's with the target_zombie <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Types">spell type</a>.</td>
  <td>zomby="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;sight&gt;</th>
 </tr>
 <tr>
  <td>cone</td>
  <td>degrees</td>
  <td>The size of the monster's sightcone angle.</td>
  <td>cone="270"</td>
 </tr>
 <tr>
  <td>modifier</td>
  <td>value</td>
  <td>Function unknown...</td>
  <td>modifier="2.2"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;drop&gt;</th>
 </tr>
 <tr>
  <td>name</td>
  <td>item name</td>
  <td>The item this monster could drop on death.</td>
  <td>name="Tentacular Wand"</td>
 </tr>
 <tr>
  <td>type</td>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Types">item type</a></td>
  <td>The item type this monster could drop on death.</td>
  <td>type="artifact"</td>
 </tr>
 <tr>
  <td>percent</td>
  <td>percent</td>
  <td>The percent chance this item will drop on monster death.</td>
  <td>percent="35"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;damage&gt;</th>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types">damagetype</a></td>
  <td>value</td>
  <td>Function unknown...</td>
  <td>crushing="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;resistances&gt;</th>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types">damagetype</a></td>
  <td>value</td>
  <td>The monster's resistance to certain damagetypes.</td>
  <td>acidic="3"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;info&gt;</th>
 </tr>
 <tr>
  <td>latin</td>
  <td>string</td>
  <td>Deprecated parameter.</td>
  <td>latin="()"</td>
 </tr>
 <tr>
  <td>text</td>
  <td>string</td>
  <td>The monster description visible when hovering over it in-game.</td>
  <td>text="It's a blob of animated slime, possibly from an adventurer's armpit."</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;dig&gt;</th>
 </tr>
 <tr>
  <td>mindistance</td>
  <td>value</td>
  <td>Function unknown...</td>
  <td>mindistance="5"</td>
 </tr>
 <tr>
  <td>percent</td>
  <td>percent</td>
  <td>Function unknown...</td>
  <td>percent="5"</td>
 </tr>
 <tr>
  <td>ambushpercent</td>
  <td>percent</td>
  <td>Function unknown...</td>
  <td>ambushpercent="5"</td>
 </tr>
 <tr>
  <td>blockedpercent</td>
  <td>percent</td>
  <td>Function unknown...</td>
  <td>blockedpercent="100"</td>
 </tr>
 <tr>
  <td>minturns</td>
  <td>value</td>
  <td>Function unknown...</td>
  <td>minturns="3"</td>
 </tr>
 <tr>
  <td>maxTurns</td>
  <td>value</td>
  <td>Function unknown...</td>
  <td>maxTurns="3"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;charge&gt;</th>
 </tr>
 <tr>
  <td>chance</td>
  <td>percent</td>
  <td>The chance the monster will perform a charge.</td>
  <td>chance="10"</td>
 </tr>
 <tr>
  <td>turns</td>
  <td>value</td>
  <td>Function unknown...</td>
  <td>turns="5"</td>
 </tr>
 <tr>
  <td>spell</td>
  <td>string</td>
  <td>Function unknown...</td>
  <td>spell="Nightmare"</td>
 </tr>
 <tr>
  <td>interruptable</td>
  <td>boolean</td>
  <td>Function unknown...</td>
  <td>interruptable="1"</td>
 </tr>
 <tr>
  <td>blockaction</td>
  <td>boolean</td>
  <td>Function unknown...</td>
  <td>blockaction="1"</td>
 </tr>
 <tr>
  <td>range</td>
  <td>value</td>
  <td>Function unknown...</td>
  <td>range="5"</td>
 </tr>
 <tr>
  <td>targetself</td>
  <td>boolean</td>
  <td>Whether the monster targets itself with this charge or not.</td>
  <td>targetself="0"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;dash&gt;</th>
 </tr>
 <tr>
  <td>hitspell</td>
  <td>string</td>
  <td>The spell cast when the dash hits its target.</td>
  <td>hitspell="Toxic Dash Attack Crush"</td>
 </tr>
 <tr>
  <td>missspell</td>
  <td>string</td>
  <td>The spell cast when the dash misses its target.</td>
  <td>missspell="Medium Dash Attack Fail</td>
 </tr>
 <tr>
  <td>chance</td>
  <td>percent</td>
  <td>The percent chance the dash will hit its target.</td>
  <td>chance="75"</td>
 </tr>
 <tr>
  <td>interruptable</td>
  <td>boolean</td>
  <td>Function unknown...</td>
  <td>interruptable="1"</td>
 </tr>
 <tr>
  <td>speed</td>
  <td>value</td>
  <td>Function unknown...</td>
  <td>speed="3"</td>
 </tr>
 <tr>
  <td>mindistance</td>
  <td>value</td>
  <td>The minimal distance the monster has to be away from its target to execute this dash.</td>
  <td>mindistance="2"</td>
 </tr>
</table>

## Notes
1. monDB.xml is structured in a way of parent and child monsters. It's not clear which aspects from the parent monsters are inherited into the child monster's stats.
2. Many monsters have `<secondaryBuff>` tags in their definition. It's not tested whether `<primaryBuff>` tags work (please do so? please?).
3. You can add any amount of `<secondaryBuff>` tags in `<monster>` tags to finetune its stats.
4. The `<damage>` and `<resistances>` tags work exactly like `<damagebuff>` and `<resistbuff>`.

## See Also:
[Taxa](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Enemy-Types-(Taxa))

[Sound Effects](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Sound-Effects)