Quest items and blockers have to be placed in **quests.xml**, between the **&lt;questDB&gt;** tags.

1. [Quest Items](Quest-System-Reference#quest-items)
2. [Quest Blockers](Quest-System-Reference#quest-blockers)
3. [See Also](Quest-System-Reference#see-also)

## Quest Items
Quest items are the items you have to occasionally find and sometimes have to bring to a quest blocker.
<table>
 <tr>
  <th align="center" colspan="4">&lt;item&gt;</th>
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
  <td>The in-game quest item name.</td>
  <td>name="Goat Figurine"</td>
 </tr>
 <tr>
  <td>sprite</td>
  <td>path</td>
  <td>Path to the item's image, what it appears as in-game.</td>
  <td>sprites="items/quest_goat_figurine.png"</td>
 </tr>
</table>

## Quest Blockers
Quest blockers are places to drop quest items off in certain quests.
<table>
 <tr>
  <th align="center" colspan="4">&lt;blocker&gt;</th>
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
  <td>The in-game blocker name.</td>
  <td>name="Eyeball Shrine"</td>
 </tr>
 <tr>
  <td>sprite</td>
  <td>path</td>
  <td>Path to the blocker's image, the in-game appearance.</td>
  <td>sprite="dungeon/shrine1.spr"</td>
 </tr>
 <tr>
  <td>text</td>
  <td>string</td>
  <td>The always fitting and unnaturally hilarious flavor text when you hover over the blocker.</td>
  <td>text="The eyeball shrine stares at you with millions of creepy little eyeballs."</td>
 </tr>
</table>

## See Also:
[Item System Reference](Item-System-Reference)

[Room System Reference](Room-System-Reference) - ['element'](Room-System-Reference#element)