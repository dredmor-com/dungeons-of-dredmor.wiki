In this tutorial, you'll be taught how to make the 'craftDB.xml' file, which tells the game what new recipes to add onto the available crafting stations, what is needed to output a certain item and how much skill a character needs to perform the crafting. This also applies to Encrusting, a way to upgrade your equipment _at a risk_.
1. [Crafting Recipes](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Recipe-Tutorials#crafting-recipes)<br/>
1.1. [Simple Recipes](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Recipe-Tutorials#simple-recipes)<br/>
1.2. [Multiple Outputs](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Recipe-Tutorials#multiple-outputs)<br/>
1.3.[Syntax](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Recipe-Tutorials#syntax)
2. [Encrusting Recipes](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Recipe-Tutorials#encrusting-recipes)<br/>
2.1. [Simple Encrusting](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Recipe-Tutorials#simple-encrusting)<br/>
2.2. [Adding Powers](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Recipe-Tutorials#adding-powers)<br/>
2.3. [Adding Buffs](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Recipe-Tutorials#adding-buffs)
3. [See Also](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Recipe-Tutorials#see-also)

## Crafting Recipes
After making a valid mod setup, both a [directory](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/How-to-start-creating-a-mod#directory-structure) and [basic mod data](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/The-mod.xml-File#structure-and-description), you'll perhaps want to add new crafting recipes for the game. If so, you can begin by creating a file named 'craftDB.xml' on your mod folder. When editing, make sure it starts with `<⁠craftDB>` and ends with `<⁠/craftDB>`, or the mod community might never see you back alive.

### Simple Recipes
In the game's XML files, recipes look like this:
```
<craft hidden="1">
   <output skill="4" name="Steeled Robe" amount="1" />
   <tool tag="alchemy"/>
   <input name="Robe" />
   <input name="Potion of Steeling" />
   <input name="Steel Ingot" />
</craft>
```
We can break this down in parts:
<table>
 <tr>
  <th align="center">Code</th>
  <th align="center">Explanation</th>
 </tr>
 <tr>
  <td><code>&lt;craft hidden="1"&gt;</code></td>
  <td>Each recipe starts with <b>&lt;craft&gt;</b> and ends with <b>&lt;/craft&gt;</b>, with each set of these counting as one recipe. Its <b>hidden</b> tag is a boolean to mark the recipe as hidden. In our case, it <i>will</i> be hidden.<br/>This means the user can only access it by "discovering" it, either through a bookshelf, the Paranormal Investigator skill or specific level-ups.</td>
 </tr>
 <tr>
  <td><code>&lt;output skill="4" name="Steeled Robe" amount="1"/&gt;</code></td>
  <td>The &lt;<b>output...</b>/&gt; tag determines what item is created when the "Craft!" button is pressed.<br/>'skill="1"' means that you'll need a skill of <i>1</i> to craft this. In the example, you'd need 4.<br/>'name="Steeled Robe"' will define the name of the item to output, in this case, a Steeled Robe.<br/>'amount="1"' means that this recipe will yield <i>1</i> item on the exchange. Omitting this will yield a single item by default, otherwise, you can adjust the number to your liking.</td>
 </tr>
 <tr>
  <td><code>&lt;tool tag="alchemy"/&gt;</code></td>
  <td>The &lt;<b>tool...</b>/&gt; tag indicates what tool is needed for crafting and what kind of skill should be verified via the 'tag' attribute. In this case, the player would need an Alchemy toolkit and their Alchemy level would be tested. There are other values for this tag, like "smithing", "tinkerer", etc.</td>
 </tr>
 <tr>
  <td><code>&lt;input name="Robe"/&gt;</code><br/><code>&lt;input name="Potion of Steeling"/&gt;</code><br/><code>&lt;input name="Steel Ingot"/&gt;</code></td>
  <td>Lastly, the &lt;<b>input...</b>/&gt; tags determine what items are needed to proceed with the craft. Each tag corresponds to <i>one and only one</i> item, with a maximum of <b>four</b> inputs.<br/>For example, to create a recipe for Deep Omelettes, you'd need to write <code>&lt;input name="Diggle Egg"/&gt;</code> four times.</td>
 </tr>
</table>

### Multiple Outputs
You may have outputs listed for a single recipe, even giving different items. Let's take a look at an example with Steel Bolts:
```
<craft>
   <output skill="0" name="Steel Bolt" amount="6"/>
   <output skill="1" name="Steel Bolt" amount="7"/>
   <output skill="2" name="Barbed Steel Bolt" amount="8"/>
   <output skill="3" name="Barbed Steel Bolt" amount="9"/>
   <output skill="4" name="Cruelly Barbed Steel Bolt" amount="10"/>
   <output skill="5" name="Cruelly Barbed Steel Bolt" amount="11"/>
   <output skill="6" name="Ingeniously Scythed Steel Bolt" amount="12"/>
   <output skill="7" name="Ingeniously Scythed Steel Bolt" amount="13"/>
   <tool tag="tinkerer" />
   <input name="Steel Ingot"/>
</craft>
```
As long as each **`<output.../>`** tag has a different skill level and the skill levels are listed in ascending order, the recipe will work. In this case, we have four different items being crafted at eight different quantities, depending on the player's Tinkering level.

### Syntax
Here, we shall explain how different tags and attributes work on a crafting recipe. Take a look at the recipe for Tesla's Bolt.
```
<craft hidden="1">
   <output skill="2" name="Tesla's Bolt" amount="1"/>
   <output skill="3" name="Tesla's Bolt" amount="2"/>
   <output skill="4" name="Tesla's Bolt" amount="3"/>
   <output skill="5" name="Tesla's Bolt" amount="4"/>
   <tool tag="tinkerer" />
   <input name="Iron Ingot"/>
   <input name="Copper Wire" />
   <input name="Voltaic Cell" />
</craft>
```
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Attribute</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>craft</td>
  <td>hidden="1"</td>
  <td>Determines if you can make this recipe from the get-go or if you must discover it first.</td>
 </tr>
 <tr>
  <td rowspan="3">output</td>
  <td>skill="2"</td>
  <td>The crafting level needed to make this recipe.</td>
 </tr>
 <tr>
  <td>name="Tesla's Bolt"</td>
  <td>The name of the output, this is, what the recipe is for. This should exist in an <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Creation-Tutorial#setting-your-mod-up">itemDB.xml</a> either in the base game or in a mod.</td>
 </tr>
 <tr>
  <td>amount="1"</td>
  <td>For stackable crafs like <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Creation-Tutorial#bolts-and-thrown-weaponry">bolts and thrown weapons</a>, this gives the quantity output for a given set of ingredients.</td>
 </tr>
 <tr>
  <td>tool</td>
  <td>tag="tinkerer"</td>
  <td>The crafting tool that's used to craft this recipe and also the skill type needed for it. Refer to the 'skill' argument above.</td>
 </tr>
 <tr>
  <td>input</td>
  <td>name="Iron Ingot"</td>
  <td>One of up to four items needed to craft this recipe.</td>
 </tr>
</table>

## Encrusting Recipes
If you possess Dungeons of Dredmor's third expansion pack, the Conquest of the Wizardlands, you'll have access to its Encrusting mechanic, alongside normal crafting. Its recipes are similar to crafting ones while also having the properties of spells. Here's an example from the game.
```
<encrust name="Hive Weapon">
   <description text="Turn any ordinary weapon into a nest for hungry Thaumites." />
   <tool tag="alchemy" />
   <slot type="weapon" />

   <input name="Potion of Mana" />
   <input name="Potion of Mana" />
   <input name="Aqua Vitae" />
   <input name="Arcane Wand" />

   <skill level="2" />

   <power name="Thaumite Infection" chance="0.10" />

   <encrustwith name="wickedly gleaming barbs" />

   <instability amount="10" />
</encrust>
```

### Simple Encrusting
Following the same setup from [Crafting Recipes](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Recipe-Tutorials#crafting-recipes), you can also create a file named 'encrustDB.xml' in your mod folder. It should start with `<encrustDB>` and end with `</encrustDB>`, lest your mod highly probably explodes your computer, and your neighbor's, for good measure.

Once this is done, every encrust needs to be sorrounded by the `<encrust>` tags, as above. Next up, some details:
<table>
 <tr>
  <th align="center">Code</th>
  <th align="center">Explanation</th>
 </tr>
 <tr>
  <td><code>&lt;encrust name="Hive Weapon"&gt;</code><br/><code>...  <-- Your code here</code><br/><code>&lt;/encrust&gt;</code></td>
  <td>In the opening tag, before your code, <b>name="Your Recipe Name"</b> is the name of the encrust you're making. You can also add the argument <b>hidden="1"</b> if you want this recipe to be found before being able to craft it.</td>
 </tr>
 <tr>
  <td><code>&lt;description text="Turn any ordinary weapon into a nest for hungry Thaumites./&gt;</code></td>
  <td>The <b>description</b> tag gives a description to show in-game. Its text attribute will be displayed when hovering over the recipe in the Encrusting menu.</td>
 </tr>
 <tr>
  <td><code>&lt;tool tag="alchemy"/&gt;</code></td>
  <td>This tag does the same as on the Crafting section above: it determines the toolset and skill level needed to use the encrust.</td>
 </tr>
 <tr>
  <td><code>&lt;slot type="weapon"/&gt;</code></td>
  <td>The <b>slot</b> tag wil determine which type of item can be encrusted with this recipe. Use one of these lines for each type of item you want to be able to encrust. The available values are 'weapon', 'shield', 'ranged', 'chest', 'legs', 'hands', 'waist', 'ring', 'neck', 'feet' and 'head'. This also determines the icon to be used in the Encrusting menu.</td>
 </tr>
 <tr>
  <td><code>&lt;input name="Potion of Mana"/&gt;</code></td>
  <td>This works just like in the Crafting section above. You can only use this tag up to four times per encrust. You must set the name of the input item and every item gets its own line and tag, even duplicates.</td>
 </tr>
 <tr>
  <td><code>&lt;skill level="2"/&gt;</code></td>
  <td>Like in Crafting, this tells you what skill level is needed to encrust the item. The type of skill is determined by the 'tool' tag.</td>
 </tr>
 <tr>
  <td><code>&lt;power name="Thaumite Infection" chance="0.10"/&gt;</code></td>
  <td>Power tags are reserved for <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Creation-Tutorial#weapons">weapons and crossbows</a>, along with any buffs. The <b>chance</b> argument indicates the chance that this item uses an especified power, in this case, 0.10 or 10%. More details <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Recipe-Tutorials#adding-powers">below</a>.</td>
 </tr>
 <tr>
  <td><code>&lt;encrustwith name="wickedly gleaming barbs"/&gt;</code></td>
  <td>The attribute of this argument will show up in the weapon's description text after the encrust is completed.</td>
 </tr>
 <tr>
  <td><code>&lt;instability amount="10"/&gt;</code></td>
  <td>Finally, this is how much Instability is added to the item when this recipe is used.For more on instability and how it works, check out <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Encrusting-Instability">the Instability mechanic</a>.</td>
 </tr>
</table>

### Adding Powers
Encrusts wouldn't be much good without effects! Here's what you can add with an encrusting recipe:

`<power name="Thaumite Infection" chance="0.10"/>`

Powers only apply to Melee Weapons and Crossbows. The **name** attribute must be the name of a power listed in [itemDB.xml](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Creation-Tutorial), either in the game's files, an existing mod or your own. The **chance** attribute must be a number between 0 and 1, which is multiplied by 100 to get a concrete percentage, which is the chance this power has to be activated upon attacking a foe.

In 'itemDB.xml', power tags look like this:

`<power name="Thaumite Infection" description="infects your enemies with ravenous thaumites." spell="Thaumite Infection"/>`

The **name** attribute must match the name provided in the encrusting recipe. The **description** attribute will be added to the weapon's description text. Finally, the **spell** attribute will cast the given spell when the weapon procs, and must point to a spell entry in 'spellDB.xml'. You may use an existing spell or one of your own. See the [Spell Tutorial](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Tutorial) for more information.

### Adding Buffs
You'll usually be adding buffs to your encrust, no matter what the item is. The buff tags will add stats to the item that will get added to (or substracted from) the item's base stats when encrusted.

The four possible buffs are **&lt;primarybuff&gt;** for the six primary stats, **&lt;secondarybuff&gt;** for calculated stats such as Counter or Sneakiness, **&lt;damagebuff&gt;** to affect damage added by the item and **&lt;resistbuff&gt;** to add (or substract) resistances.
```
<primarybuff id="2" amount="-3"/> <!-- -3 to Nimbleness -->
<secondarybuff id="10" amount="1"/> <!-- +1 to Armour Absorption -->
<damagebuff acidic="3" putrefying="3" /> <!-- +3 Acidic damage and +3 Putrefying damage -->
<resistbuff existential="4" /> <!-- +4 to Existential resistance -->
```
You can use as many of these as you want. See the pages on [Player Stats](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Player-Statistics) and [Damage Types](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Damage-Types) for what id's and damages to use.

## See Also:
[Crafting System Reference](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Crafting-System-Reference)