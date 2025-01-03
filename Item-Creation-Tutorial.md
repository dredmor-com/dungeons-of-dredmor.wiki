⁠⁠Here, you'll be taught to create any item you might want to introduce in your mod. Let's get started!

1. [Setting your mod up](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Creation-Tutorial#setting-your-mod-up)
2. [Food and Drink](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Creation-Tutorial#food-and-drink)
3. [Weapons](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Creation-Tutorial#weapons)
4. [Armour](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Creation-Tutorial#armour)
5. [Bolts and Thrown Weaponry](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Creation-Tutorial#bolts-and-thrown-weaponry)
6. [Potions](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Creation-Tutorial#potions)
7. [Traps](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Creation-Tutorial#traps)
8. [Crafting Materials](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Creation-Tutorial#crafting-materials)
9. [See Also](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Creation-Tutorial#see-also)

## Setting your mod up
Before anything, you'll need a [proper directory structure](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/How-to-start-creating-a-mod#directory-structure) prepared and a valid [mod.xml](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/The-mod.xml-File) file built. You can follow those links if you need to set this up.

Otherwise, you'll now need to make a file named 'itemDB.xml' in the 'mod' directory. When you start to edit it, make sure it starts with `<itemDB>` and ends with `</itemDB>`, or your mother will be very disappointed. You can then start to add more **items** to the file. According to the XML Prophecy, each item starts with `<item>` and ends with `</item>`.

## Food and Drink
For starters, we can begin with Food and Booze. The following is an implementation of the Cheese and Dwarven Gut Rot items.
```
<item name="Cheese" iconFile="items/food_cheese.png" level="3">
    <price amount="30"/>
    <food hp="7" meat="1"/>
    <description text="This is what happens when someone leaves the milk out."/>
</item>

<item name="Dwarven Gut Rot" iconFile="items/booze_gutrot.png" level="6">
    <price amount="94"/>
    <food mp="27" effect="Lingering Weakness"/>
    <description text="God only knows how they stomach this stuff."/>
</item>
```
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Attribute</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td rowspan="3">item</td>
  <td>name="Cheese"</td>
  <td>The item's name. Other XMl files will use this to call it.</td>
 </tr>
 <tr>
  <td>iconFile="items/food_cheese.png"</td>
  <td>The icon for the item. What it appears as in-game.</td>
 </tr>
 <tr>
  <td>level="3"</td>
  <td>What level this item appears most often in. It can appear on other levels less frequently.</td>
 </tr>
 <tr>
  <td>price</td>
  <td>amount="30"</td>
  <td>The item's price. Depending on difficulty, purchase price will be higher and sell price, lower.</td>
 </tr>
 <tr>
  <td rowspan="4">food</td>
  <td>hp="7"</td>
  <td>This item will be used as food and animated as such. It will place a "recover HP" buff for 7 turns once consumed.</td>
 </tr>
 <tr>
  <td>meat="1"</td>
  <td><b><i>OPTIONAL!</i></b> A boolean indicating if the item is vegan or not, for purposes of the Vegan skill tree.</td>
 </tr>
 <tr>
  <td>mp="27"</td>
  <td>This item will be used as booze and animated as such. It will place a "recover Mana" buff for 27 turns on consume.</td>
 </tr>
 <tr>
  <td>effect="Lingering Weakness"</td>
  <td><b><i>OPTIONAL!</i></b> When this item is used, the spell Lingering Weakness is cast on the user. More about spells on the <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Tutorial">Spell Tutorial</a>.</td>
 </tr>
 <tr>
  <td>description</td>
  <td>text="..."</td>
  <td>The humorous and/or descriptive text that appears when you mouse over an item.</td>
 </tr>
</table>

## Weapons
Weapons have some more tags pertaining to their weapon-ness. Let's see the Axetar.
```
<item name="Axetar" iconFile="items/axe_axetar.png" level="7" type="1" artifact="1">
    <price amount="7440"/>
    <weapon slashing="11"/>
    <artifact quality="2"/>
    <targetHitEffectBuff percentage="20" name="Rockburst"/>
    <description text="Wielded by awesome bards that journey the lands, this axetar will totally shred your enemies with sharp-feeling rocks."/>
</item>
```
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Attribute</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td rowspan="2">item</td>
  <td>type="1"</td>
  <td>The type of weapon. Read more about it <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Types#weapon-types">here</a>.</td>
 </tr>
 <tr>
  <td>artifact="1"</td>
  <td><b><i>OPTIONAL!</i></b> A boolean to rename the item. Here, the item will not get a fancy randomly-generated name, even if it has artifact enchantments.</td>
 </tr>
 <tr>
  <td>weapon</td>
  <td>slashing="11"</td>
  <td>This tag determines the item is a weapon. After that, there's damage attributes: This axe deals 11 Slashing Damage (plus melee bonuses).</td>
 </tr>
 <tr>
  <td>artifact</td>
  <td>quality="2"</td>
  <td><b><i>OPTIONAL!</i></b> When generated, this item gets 2 randomly-generated bonuses.</td>
 </tr>
 <tr>
  <td rowspan="2">targetHitEffectBuff</td>
  <td>percentage="20"</td>
  <td rowspan="2">This tag is <b><i>OPTIONAL!</i></b> When you hit a target, you'll get a bonus effect. In particular, when this weapon hits, it has a 20% chance to cast the Rockburst spell on the target. More information on the <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Skill-Tutorial">Skill</a> and <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Tutorial">Spell</a> tutorials.</td>
 </tr>
 <tr>
  <td>effect="Rockburst"</td>
 </tr>
</table>
Weapons can also have the 'primarybuff', 'secondarybuff' and 'resistbuff' tags featured in Armour, as well as 'damagebuff'. More about this later on.

## Armour
As is tradition of Dredmor modding, the syntax for armor is slightly different from the one for weapons. Just slightly.

Note: When modding, use armo**U**r, not armor.
```
<item name="Knight's Helmet" iconFile="items/helm_knights.png">
    <price amount="1600"/>
    <armour level="6" type="head"/>
    <primarybuff id="2" amount="-1"/>
    <secondarybuff id="9" amount="-2"/> <!-- edr -->
    <secondarybuff id="10" amount="3"/> <!-- armour absorption -->
    <secondarybuff id="7" amount="4"/> <!-- block -->
    <secondarybuff id="3" amount="-2"/> <!-- magic power -->
    <secondarybuff id="14" amount=".2"/> <!-- mana regen -->
    <resistbuff piercing="1"/>
    <secondarybuff id="18" amount="-1"/>
    <description text="This knight's helm looks a lot like a bucket if a bucket had a hole cut in it for you to see through and a visor you could raise to eat through. These features would not be useful on most buckets, however."/>
</item>
```
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Attribute</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td rowspan="2">armour</td>
  <td>level="6"</td>
  <td>Yes, the level attribute is now on the armour tag. Don't ask why.</td>
 </tr>
 <tr>
  <td>type="head"</td>
  <td>Where the armor piece is placed (either head, chest, legs, hands, feet, neck, ring, shield and, most importantly, <b>sleeve</b>)</td>
 </tr>
 <tr>
  <td rowspan="2">primarybuff</td>
  <td>id="2"</td>
  <td rowspan="2">This tag is <b><i>OPTIONAL!</i></b> When equipped, this will debuff the primary stat of id 2 (Nimbleness) by -1.</td>
 </tr>
 <tr>
  <td>amount="-1"</td>
 </tr>
 <tr>
  <td rowspan="2">secondarybuff</td>
  <td>id="10"</td>
  <td rowspan="2">This tag is <b><i>OPTIONAL!</i></b> When equipped, this will buff the secondary stat of id 10 (Armour Absorption) by 3.</td>
 </tr>
 <tr>
  <td>amount="3"</td>
 </tr>
 <tr>
  <td>resistbuff</td>
  <td>piercing="1"</td>
  <td><b><i>OPTIONAL!</i></b> When equipped, this item grants 1 point of Piercing Resistance.</td>
 </tr>
</table>

## Bolts and Thrown Weaponry
These are written up like weapons, with a specific type (5 for Thrown Weapons, 6 for Bolts) and some additional attributes.
```
<item name="Clockwork Drill Bolt" iconFile="items/bolt_drill.png" level="8" type="6" maxstack="5">
    <price amount="259"/>
    <weapon piercing="8" hit="Clockwork Drill Hit"/>
    <description text="Originally invented to assist in long-range carpentry, the tragic prototype test results spurred unintended breakthroughs in weapon technologies."/>
</item>

<item name="Hand Grenade" iconFile="items/thrown_grenade.png" level="8" type="5" maxstack="3">
    <price amount="350"/>
    <weapon crushing="4" thrown="items/thrown_grenade.png" hit="Grenade Center" canTargetFloor="1"/>
    <description text="You're going to blow someone's eye up with this."/>
</item>
```
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Attribute</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>item</td>
  <td>maxstack="5"</td>
  <td>How many of these appear in a single stack. They can be stacked in larger numbers in the player's inventory.</td>
 </tr>
 <tr>
  <td rowspan="3">weapon</td>
  <td>hit="Clockwork Drill Hit"</td>
  <td>This spell is cast on the target when the weapon hits it. It is unclear whether or not it works on melee weapons, too, but it is unlikely.</td>
 </tr>
 <tr>
  <td>thrown="items/thrown_grenade.png"</td>
  <td>Use this if you want a fancy graphic for your item when it is thrown. You can use the same icon you use for a regular item, as shown here.</td>
 </tr>
 <tr>
  <td>canTargetFloor="1"</td>
  <td>A boolean to indicate if this weapon can target an empty floor tile. In our case, that's a 'yes'.</td>
 </tr>
</table>

## Potions
Potions are almost identical to food and booze, only with the `<potion>` tag instead of the `<food>` one.
```
<item name="Potion of Lively Regeneration" iconFile="items/potion_regen0.png" level="3">
    <price amount="260"/>
    <potion spell="Medium Regen"/>
    <description text="This flask is filled to the brim with cheerful pinkiness."/>
</item>
```
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Attribute</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>potion</td>
  <td>spell="Medium Regen"</td>
  <td>This potion casts the spell "Medium Regen" on the target when used. Read more on the <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Tutorial">Spell Tutorial</a>.</td>
 </tr>
</table>

## Traps
Traps are the only items that do anything when stepped on, and the only ones that can't be taken from the floor arbitrarily.
```
<item name="Shoddy Dwarven IED" iconFile="dungeon/trap_tnt.png">
    <price amount="100"/>
    <trap trigger="once" casts="Makeshift Bomb Center" level="1"/>
    <description text="This is a sub-par Dwarven IED design. All craftsdwarfship is pretty lousy, actually."/>
</item>

<item name="Gargoyle Arrow Trap" iconFile="dungeon/trap_pressure_plate0.png">
    <price amount="100"/>
    <trap origin="dungeon/trap_wall_gargoyle0.png" originFacing="south" originMount="wall" trigger="always" casts="Gargoyle Arrow" level="1"/>
    <description text="Triggering this plate causes a Gargoyle to spit a large spinning arrow at you. Ow!"/>
</item>
```
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Attribute</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td rowspan="7">trap</td>
  <td>trigger="once"</td>
  <td>This trap triggers once, then disappears.</td>
 </tr>
 <tr>
  <td>trigger="always"</td>
  <td>This trap will trigger every time it's stepped on, until removed.</td>
 </tr>
 <tr>
  <td>casts="Makeshift Bomb Center"</td>
  <td>This spell is casted when the trap is triggered. As always, more info at the <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Tutorial">Spell Tutorial</a>.</td>
 </tr>
 <tr>
  <td>level="1"</td>
  <td>The trap level, aside from telling you what level it appears most in, defines how hard it is to disarm.</td>
 </tr>
 <tr>
  <td>origin="dungeon/trap_wall_gargoyle0.png"</td>
  <td>This kind of trap spawns a gargoyle head to the north of it.</td>
 </tr>
 <tr>
  <td>originFacing="south"</td>
  <td>The direction the spawned mechanism is oriented. It's unclear if anything other than "south" works, although it's very likely.</td>
 </tr>
 <tr>
  <td>originMount="wall"</td>
  <td>Where the trap spawns its spell. While "wall" is currently the only option available, "floor" was also intended to work, but it currently isn't.</td>
 </tr>
</table>

## Crafting Materials
The simplest items in the game, by structure. Keep in mind they won't do much until added to '[craftDB.xml](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Crafting-Recipes)' as well.
```
<item name="Zinc Ingot" iconFile="items/ingot_zinc.png" alchemical="1" craftoutput="1">
    <price amount="90"/>
    <description text="Zinc - one of the three Forbidden Metals."/>
</item>
```
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Attribute</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td rowspan="2">item</td>
  <td>alchemical="1"</td>
  <td>This item appears in the Crafty-Crafts vending machines.</td>
 <tr>
  <td>craftoutput="1"</td>
  <td>This does absolutely nothing.</td>
 </tr>
</table>

## See Also:
[Item System Reference](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-System-Reference)
