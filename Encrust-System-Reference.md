This page will teach you some of the particularities around the encrusting system. Encrusts are similar to craft recipes, with some added complexity added to them.
1. [Encrusts](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Encrust-System-Reference#encrusts)
2. [Unstable Effects](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Encrust-System-Reference#unstable-effects)
3. [See Also](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Encrust-System-Reference#see-also)

## Encrusts
Encrusting recipes are added through use of the `<encrust>` tags. Please note that you can use most to all of the [Buffs](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Buffs) in the recipes, too.
<table>
 <tr>
  <th align="center" colspan="4">&lt;encrust&gt;</th>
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
  <td>Name of the encrust.</td>
  <td>name="Polymer Shell"</td>
 </tr>
 <tr>
  <td>hidden</td>
  <td>boolean</td>
  <td>Whether the recipe is hidden on the start of the game. Hidden recipes will be added to bookshelves.</td>
  <td>hidden="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;description&gt;</th>
 </tr>
 <tr>
  <td>text</td>
  <td>string</td>
  <td>Description you get on hovering over it in the encrust section of your Crafting menu.</td>
  <td>text="This wreath of unruly vines sways lazily. That's just the wind, right?"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;tool&gt;</th>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Types#crafting-tool-tags">tag</a></td>
  <td>string</td>
  <td>The crafting station and skill used to craft this item.</td>
  <td>tag="tinkerer"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;slot&gt;</th>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Types">type</a></td>
  <td>string</td>
  <td>The type of item this encrust can be used on. Multiple slots can be added to make an encrust available for multiple item types.</td>
  <td>type="weapon"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;input&gt;</th>
 </tr>
 <tr>
  <td>name</td>
  <td>string</td>
  <td>The name of an item used in this recipe. You can have up to 4 of these tags.</td>
  <td>name="Potion of Lively Regeneration"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;power&gt;</th>
 </tr>
 <tr>
  <td>name</td>
  <td>string</td>
  <td>The [power name] <code>(itemDB.xml =&gt; &lt;power name='name'&lt;)</code> added through this tag.</td>
  <td>name="Grenadier"</td>
 </tr>
 <tr>
  <td>chance</td>
  <td>percentage</td>
  <td>The chance (between 0 and 1) that this effect will trigger when the encrust is added to an item.</td>
  <td>chance="0.10"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;encrustwith&gt;</th>
 </tr>
 <tr>
  <td>name</td>
  <td>string</td>
  <td>The material name added to the item after it's encrusted, ingame <code>"It's encrusted with " + name</code>. Having lors of these will randomly choose one for the tooltip.</td>
  <td>name="profane images"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;instability&gt;</th>
 </tr>
 <tr>
  <td>amount</td>
  <td>value</td>
  <td>The amount of instability added to the item through this encrust.</td>
  <td>amount="8"</td>
 </tr>
</table>

## Unstable Effects
The 'instability' tag previously explained, and as seen in the [Instability] page, is a possibly adverse spell effect that your equipment might acquire if you apply too many encrusts. This spell may trigger when you hit an enemy and viceversa, which might possibly make your dungeoneering life hell on earth.
<table>
 <tr>
  <th align="center" colspan="4">&lt;unstableEffect&gt;</th>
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
  <td>Name of the Instability.</td>
  <td>name="Exploder"</td>
 </tr>
 <tr>
  <td>spell</td>
  <td>string</td>
  <td>The spell added by this instability.</td>
  <td>spell="Grenade Self"</td>
 </tr>
</table>

## See Also:
[Craft System Reference](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Crafting-System-Reference)

[Recipe Tutorials](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Recipe-Tutorials)