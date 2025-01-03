This page has resources that might help you understand the crafting system of Dungeons of Dredmor. Tags and values permitted are all included here.
1. [Recipes](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Crafting-System-Reference#recipes)
2. [See Also](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Crafting-System-Reference#see-also)

## Recipes
Crafting Recipes are added through the use of `<craft>` tags. The specific recipe must include ALL tags listed below.
<table>
 <tr>
  <th align="center" colspan="4">&lt;craft&gt;</th>
 </tr>
 <tr>
  <th align="center">Name</th>
  <th align="center">Input</th>
  <th align="center">Description</th>
  <th align="center">Example</th>
 </tr>
 <tr>
  <td>hidden</td>
  <td>boolean</td>
  <td>Whether thr recipe is hidden on the start of the game. Hidden recipes will be added to bookshelves.</td>
  <td>hidden="1"</td>
 </tr>
 <tr>
  <th align="center" colspan="4">&lt;output&gt;</th>
 </tr>
 <tr>
  <td>skill</td>
  <td>value</td>
  <td>The amount of crafting skill you need to craft to craft this version of the recipel The &lt;output&gt; tag with the skill equivalent (or, if not available, the highest one available) to the player's crafting skill.</td>
  <td>skill="6"</td>
 </tr>
 <tr>
  <td>name</td>
  <td>string</td>
  <td>The name of the item this version of the recipe will craft.</td>
  <td>name="Ingeniously Scythed Plastic Bolt"</td>
 </tr>
 <tr>
  <td>amount</td>
  <td>value</td>
  <td>The amount of those items this version of the recipe will craft. Only stackable items need this property.</td>
  <td>amount="11"</td>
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
  <th align="center" colspan="4">&lt;input&gt;</th>
 </tr>
 <tr>
  <td>name</td>
  <td>string</td>
  <td>The name of an item used in this recipe. You can have up to 4 of these tags.</td>
  <td>name="Cassiterite"</td>
 </tr>
</table>

## See Also:
[Encrust System Reference](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Encrust-System-Reference)

[Recipe Tutorials](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Recipe-Tutorials)