In this page, all of the available spell types are described. You can use these when declaring spells.

<table>
 <tr>
  <th align="center">Name</th>
  <th align="center">Available Targets</th>
  <th align="center">Notes</th>
 </tr>
 <tr>
  <td>adjacent</td>
  <td>Any adjacent tile</td>
  <td></td>
 </tr>
 <tr>
  <td>adjacentwall</td>
  <td>An adjacent wall tile</td>
  <td></td>
 </tr>
 <tr>
  <td>area</td>
  <td>All monsters or objects a certain radius from the player</td>
  <td>uses radius="x" to determine how many squares out from the player it goes</td>
 </tr>
 <tr>
  <td>beam</td>
  <td>Any floor tile (affects all floor tiles in a line between the targeted point and the player)</td>
  <td></td>
 </tr>
 <tr>
  <td>beammissile</td>
  <td>Any floor tile (triggers effects on every tile in the line firing a missile, anims/effects are played at the time the missile pases through a tile)</td>
  <td></td>
 </tr>
 <tr>
  <td>cone</td>
  <td>All tiles in a 90-degree arc from the player</td>
  <td>uses radius="x" to determine how many squares out from the player it goes</td>
 </tr>
 <tr>
  <td>diggingbeam</td>
  <td>Any floor or wall tile (affects all floor an wall tiles in a line between the player and the targeted point, then regenerates those tiles' graphics)</td>
  <td></td>
 </tr>
 <tr>
  <td>fireball</td>
  <td>All tiles in a radius from any floor tile</td>
  <td>uses radius="x" to determine how many squares out from the target it goes</td>
 </tr>
 <tr>
  <td>item</td>
  <td>Item in inventory</td>
  <td>consumeItem="x" and consumeItemType="x" define the item type and whether the item is consumed. This is notoriously finnicky.</td>
 </tr>
 <tr>
  <td>knightlyleap</td>
  <td>Any floor tile a knight's leap away (2 tiles out and 1 tile to the side of the player)</td>
  <td></td>
 </tr>
 <tr>
  <td>missile</td>
  <td>Any floor tile (collides with monsters or objects or upon reaching targeted tile, affecting that tile)</td>
  <td>anim is used for the missile: use impact tag to define the animation when it hits</td>
 </tr>
 <tr>
  <td>rook</td>
  <td>Any floor tile orthogonal to the player</td>
  <td></td>
 </tr>
 <tr>
  <td>self</td>
  <td>Player (autotargets)</td>
  <td></td>
 </tr>
 <tr>
  <td>target</td>
  <td>Any monster or object</td>
  <td></td>
 </tr>
 <tr>
  <td>targetadjacentcorpse</td>
  <td>Adjacent corpse</td>
  <td></td>
 </tr>
 <tr>
  <td>targetcorpse</td>
  <td>Any corpse; the corpse is removed after spell cast</td>
  <td></td>
 </tr>
 <tr>
  <td>targetemptyfloor</td>
  <td>Any floor tile that has no monster or object</td>
  <td></td>
 </tr>
 <tr>
  <td>targetfloor</td>
  <td>Any floor tile</td>
  <td></td>
 </tr>
 <tr>
  <td>targetflooritem</td>
  <td>Any item on the floor (anything that can use item should be able to use this)</td>
  <td></td>
 </tr>
 <tr>
  <td>targetmonster</td>
  <td>Any monster</td>
  <td></td>
 </tr>
 <tr>
  <td>target_zombie</td>
  <td>Zombys, just Zombys</td>
  <td></td>
 </tr>
 <tr>
  <td>[template]</td>
  <td>Any flor tile, or direction if anchored</td>
  <td>uses templateID="x" to determine a template and anchored="x" to determine if the template's anchored to the player's position.</td>
 </tr>
</table>

## See Also:
[Spell Effects](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-Effects)

[Spell System Reference](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Spell-System-Reference)

[Templates](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Templates)