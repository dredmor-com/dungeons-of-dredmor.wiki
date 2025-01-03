This page will inform you about the ins and outs of room creation in Dungeons of Dredmor. There's quite the amount of events, so fasten your seatbelt.

1. [Basic Syntax](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#basic-syntax)<br/>
1.1. [Room Map](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#room-map)<br/>
1.2. [Room Flags](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#room-flags)
2. [Room Object Records](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#room-object-records)<br/>
2.1. [clock](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#clock)<br/>
2.2. [customblocker](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#customblocker)<br/>
2.3. [custombreakable](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#custombreakable)<br/>
2.4. [customengraving](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#customengraving)<br/>
2.5. [element](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#element)<br/>
2.6. [horde](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#horde)<br/>
2.7. [lever](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#lever)<br/>
2.8. [loot](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#loot)<br/>
2.9. [monster](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#monster)<br/>
2.10. [pedestal](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#pedestal)<br/>
2.11. [trap](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#trap)
3. [Room Script Conditions](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#room-script-conditions)<br/>
3.1. [activated](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#activated)<br/>
3.2. [activated_changed](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#activated_changed)<br/>
3.3. [at](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#at)<br/>
3.4. [entered](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#entered)<br/>
3.5. [event](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#event)<br/>
3.6. [exited](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#exited)<br/>
3.7. [isalive](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#isalive)<br/>
3.8. [isdead](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#isdead)<br/>
3.9. [started](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#started)<br/>
3.10. [stopped](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#)
4. [Room Script Actions](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#room-script-actions)<br/>
4.1. [create](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#create)<br/>
4.2. [move](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#move)<br/>
4.3. [remove](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#remove)<br/>
4.4. [set](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#set)<br/>
4.5. [spell](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#spell)<br/>
4.6. [trigger](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Room-System-Reference#trigger)

## Basic Syntax
All rooms start with an entry similar to this:
```<room width="11" height="21" name="My cool room">```
And is closed with a `</room>` line. In between those entries, you'll place an ascii map of the room, your codes for objects and spawns, and any scripts the room runs.

The width and height are defined in number of tiles in-game, which also correspond to number of characters in the room map for width, and number of rows in the room map for height. The count here includes the first character and first row, which is important to nite because the coordinate system in the room map itself doesn't include the first ones and thus starts at 0,0.

Room name is mostly irrelevant, and used only for seeds in branchDB and for debugging purposes. DoD 1.0.8 had several rooms with the same name, but didn't seem to be particularily bothered by it.

### Room Map
<table>
 <tr>
  <th align="center">Symbol</th>
  <th align="center">In-game representation</th>
 </tr>
 <tr>
  <td align="center">#</td>
  <td>Wall</td>
 </tr>
 <tr>
  <td align="center">.</td>
  <td>Floor</td>
 </tr>
 <tr>
  <td align="center">W</td>
  <td>Water</td>
 </tr>
 <tr>
  <td align="center">L</td>
  <td>Lava</td>
 </tr>
 <tr>
  <td align="center">I</td>
  <td>Ice</td>
 </tr>
 <tr>
  <td align="center">G</td>
  <td>Goo</td>
 </tr>
 <tr>
  <td align="center">D</td>
  <td>Door (Up/Down). (This designates the center of the door.)</td>
 </tr>
 <tr>
  <td align="center">d</td>
  <td>Door (Left/Right). (This designates the center of the door).</td>
 </tr>
 <tr>
  <td align="center">S</td>
  <td>Shopkeeper</td>
 </tr>
 <tr>
  <td align="center">s</td>
  <td>Shopkeeper Block Area. This is used like a door and a shop must be built as if it's a room within the room.</td>
 </tr>
 <tr>
  <td align="center">!</td>
  <td>Destructible Wall</td>
 </tr>
 <tr>
  <td align="center">X</td>
  <td>Impassable tile</td>
 </tr>
 <tr>
  <td align="center"></td>
  <td>Empty space outside teh room. (Used for non-rectangular rooms.)</td>
 </tr>
 <tr>
  <td align="center">P</td>
  <td>Wall, plus a random Painting or Tapestry (note, will not always be placed).</td>
 </tr>
 <tr>
  <td align="center">@</td>
  <td>Random Blocker (note, will not always be placed).</td>
 </tr>
 <tr>
  <td align="center">^</td>
  <td>Random Floor Decoration (note, will not always be placed).</td>
 </tr>
 <tr>
  <td align="center">i</td>
  <td>Sales pedestal (only for use within stores).</td>
 </tr>
</table>

The above symbols are used basically to draw a map of the room, where # symbols are walls, and so on, as explained in the chart. A few important twists and turns you should know about:
- W, L, I and G usually correspond to Water, Lava, Ice and Goo, respectively, but not always. Individual floors can override them. If you use W in a room, for example, it will show up as Water on the first floor, but as Ice on the frozen level. IIRC, that's set up in branchDB.xml.
- P, @ and ^ will often lie dormant and not do anything. If "P" is dominant, it will appear (and function= as just a normal wall. The others appear as empty floor when dormant. They are triggered by random name of the room. In text.xml, you can associate PNG files with specific words. If those words end up in the name of the room, they will cause the associated image to spawn in that position. So if you're in "the Chapel of Cake", you'll find a cake statue where the @ is and a framed painting of a cake where the "P" is.
- X makes an impassable tile that looks like normal dungeon floor. It's mainly used when plscing a customblocker that's 2-tiles high and supposed to represent a north-south running object (such as a north-south coffin or sarcophagus). It prevents the player from walking through the second space. It can also be used to make invisible walls, but that's evil and totally happening in Interior Dredmorating 2.0. You read it here first.
- S, s and i are all Brax-related. "S" is where he stands normally. "s" is where he moves when you pick up an object from a sales pedestal. All the shops in the main game feature the following customengraving with the x and y coordinates set to match the "S" space: `<customengraving name="Small Carpet" x="8" y="6" passable="1" png="dungeon/rug_small.spr"/>`. Be careful when placing Brax. Ideally, there should not be a straight line of "."s between Brax and the door. Otherwise, you run the risk of a gargoyle (or other wall-based) trap spawning outside the hsop and causing the gargoyle head to spawn in line with Brax. If this happens, a random monster stepping on the trap will injure Brax and make him hostile to the player.
- The x and y coordinates of objects (see below) placed in the room reference the room map. The upper left corner is x="0" y="0". Each point of x value indicates one space further right/east. Each point of y value increments one space further down/south.
- In addition to the symbols mentioned above, the digits 0 to 9 may be placed on the map. These must be defined later in the room block, and can be used with the `at=` tag to place objects in liew of using `x=` and `y=`. If you leave them undefined, the game will default to placing walls at the places on the map marked by numbers. If you're testing a room and you find a wall where there isn't supposed to be one, that probably means you vailed to define a number or `at=` entry.
- Whenever possible, all walls should be two tiles high. If you're going to place one "#", there should be another of the same symbol directly above or below it. This is to leep the dungeon looking uniform and to prevent the player from seeing diagonally through the walls into other rooms. Ideally, the only places where a "#" appears without another directly above or below it is on the two spaces horizontally adjacent to a "D".

### Room Flags
These are contained within a data section marked `<flags/>`. Most room flags are boolean data, where 0 is false and 1 is true. In most cases, you need only put the flag if the value is 1. Any flag not listed for the room defaults to 0.

<table>
 <tr>
  <th align="center">Flag</th>
  <th align="center">Arguments</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>special</td>
  <td>boolean, optional</td>
  <td>Set to 1 to prevent the room from spawning more than once per floor.</td>
 </tr>
 <tr>
  <td>nomonsters</td>
  <td>boolean, optional</td>
  <td>Set to 1 to prevent the monsters from being in the room when the door is first opened.</td>
 </tr>
 <tr>
  <td>notraps</td>
  <td>boolean, optional</td>
  <td>Set to 1 to prevent traps from spawning in the room.</td>
 </tr>
 <tr>
  <td>notreasure</td>
  <td>boolean, optional</td>
  <td>Set to 1 to prevent loot from spawning in the room.</td>
 </tr>
 <tr>
  <td>noblockers</td>
  <td>boolean, optional</td>
  <td>Set to 1o to prevent vending machines, uberchests, ets from spawning in the room. Used to make sure narrow passaged don't get obstructed.</td>
 </tr>
 <tr>
  <td>minLevel</td>
  <td>integer</td>
  <td>Defines the earliest dungeon floor this room can start appearing on. The floor the player spawns on in a new game is "0", despite common sense making you think that would be floor 1. In general, all level numbers are 1 less than what you probably expect them to be.</td>
 </tr>
 <tr>
  <td>maxLevel</td>
  <td>integer</td>
  <td>Defines the deepest dungeon level this room can appear in. See notes on minLevel.</td>
 </tr>
 <tr>
  <td>shop</td>
  <td>boolean, optional</td>
  <td>Set to one to make the room a shop. See below.</td>
 </tr>
 <tr>
  <td>zoo</td>
  <td>boolean, optional</td>
  <td>Set to one to make the room a zoo. See below.</td>
 </tr>
</table>

A few things you need to know:
- Nomonsters, notraps, notreasure and noblockers all misbehave sometimes. They're about 98% effective, but will surprise you from time to time by just getting skipped when the level is generated, and there's nothing you can do about it. Your very clean and spartan room will, from time to time, be packed to the gills with traps and loot. Learn to live with it.
- The `special="1"` flag sometimes misbehaves as well. When it does, it causes the room to spawn twice on a single level. This is rare.
- Shops have some special rules. You'll need an "S", an "s" and multiple "i" entrues on the room map to tell the game where to spawn Brax and his loot. Never put monsters in a room with Brax. It has been demonstrated that putting the `<monster>` or `<horde>` command inside a shop will sometimes cause Brax to glitch out, randomly grow hostile, look like another monster or completely vanish. It's uncontrollable, and sometimes causes the items and shop pedestals to vanish as well.
- Zoos turn the entire rectangular area defined by the map and height and width tags into a giant zoo. Every "." space inside that area will have a high chance of generating a monster. All "." and " " tiles within the map space will be revealed when the player first vains line-of-sight to any of them. Oddly-shaped zoos tend to misbehave. It is strongly recommended that all zoos have a rectangular outer border, otherwise you'll get crazy bugs and ripple effects.
- Remember, the floor the player starts on in a new game is numbered "0", not "1", but only in rooms.xml. The first floor uses rooms with minLevel="0", but monsters with level="1" and items with quality="1". Go figure.

## Room Object Records
This section details all the nifty objects you can put in a room, from vending machines and treasure to teleport levers and diggle gods.

### clock
Clock creates an object which displays next to the ticker each turn based on how many turns remain and then stops itself when it reaches 0, which can be checked for in scripts. The animation of the sprite has no bearing on which turn it is.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>at</td>
  <td>point, required</td>
  <td rowspan="2">Tile at (X,Y) where the game object will be created. You may use either of these two.</td>
 </tr>
 <tr>
  <td>'x' and 'y'</td>
  <td>integers, required</td>
 </tr>
 <tr>
  <td>percent</td>
  <td>integer, optional</td>
  <td>percent chance this item will appear in the dungeon (default is 100).</td>
 </tr>
 <tr>
  <td>can_push</td>
  <td>integer, optional</td>
  <td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, optional</td>
  <td>string label uniquely identiying this game object within the current room.</td>
 </tr>
 <tr>
  <td>name</td>
  <td>string, optional</td>
  <td>the short name of this object (shown, for example, in tooltips).</td>
 </tr>
 <tr>
  <td>description</td>
  <td>string, optional</td>
  <td>the long description of this object (shown in tooltips).</td>
 </tr>
 <tr>
  <td>passable</td>
  <td>boolean, optional</td>
  <td>set to 1 if the player can walk over this object, 0 if not.</td>
 </tr>
 <tr>
  <td>visblock</td>
  <td>boolean, optional</td>
  <td>set to 1 if this object blocks the player's visibility, 0 if not.</td>
 </tr>
 <tr>
  <td>png</td>
  <td rowspan="2">sprite, required</td>
  <td rowspan="2">sprite to show for this custom object. You may use either of the options presented.</td>
 </tr>
 <tr>
  <td>
   <ul>
    <li>pngSprite</li>
    <li>pngFirst</li>
    <li>pngNum</li>
    <li>pngRate</li>
    <li>(sometimes) pngAnimate</li>
  </td>
 </tr>
 <tr>
  <td>initial</td>
  <td>integer, required</td>
  <td>the number of ticks on the clock face initially.</td>
 </tr>
 <tr>
  <td>remaining</td>
  <td>integer, optional</td>
  <td>the number of ticks on the clock face remaining (default is same as initial).</td>
 </tr>
 <tr>
  <td>started</td>
  <td>boolean, optional</td>
  <td>set to 1 if the lever should be started and counting down to 0, 0 if not (default is 1 meaning clock is not started).</td>
 </tr>
</table>

### customblocker
Creates objects that restrict movement and sometimes line of sight.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>at</td>
  <td>point, required</td>
  <td rowspan="2">Tile at (X,Y) where the game object will be created. You may use either of these two.</td>
 </tr>
 <tr>
  <td>'x' and 'y'</td>
  <td>integers, required</td>
 </tr>
 <tr>
  <td>percent</td>
  <td>integer, optional</td>
  <td>percent chance this item will appear in the dungeon (default is 100).</td>
 </tr>
 <tr>
  <td>can_push</td>
  <td>integer, optional</td>
  <td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, optional</td>
  <td>string label uniquely identiying this game object within the current room.</td>
 </tr>
 <tr>
  <td>name</td>
  <td>string, optional</td>
  <td>the short name of this object (shown, for example, in tooltips).</td>
 </tr>
 <tr>
  <td>description</td>
  <td>string, optional</td>
  <td>the long description of this object (shown in tooltips).</td>
 </tr>
 <tr>
  <td>passable</td>
  <td>boolean, optional</td>
  <td>set to 1 if the player can walk over this object, 0 if not.</td>
 </tr>
 <tr>
  <td>visblock</td>
  <td>boolean, optional</td>
  <td>set to 1 if this object blocks the player's visibility, 0 if not.</td>
 </tr>
 <tr>
  <td>png</td>
  <td rowspan="2">sprite, required</td>
  <td rowspan="2">sprite to show for this custom object. You may use either of the options presented.</td>
 </tr>
 <tr>
  <td>
   <ul>
    <li>pngSprite</li>
    <li>pngFirst</li>
    <li>pngNum</li>
    <li>pngRate</li>
    <li>(sometimes) pngAnimate</li>
  </td>
 </tr>
</table>

### custombreakable
Creates items that block movement, but can be broken apart by attacking them.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>at</td>
  <td>point, required</td>
  <td rowspan="2">Tile at (X,Y) where the game object will be created. You may use either of these two.</td>
 </tr>
 <tr>
  <td>'x' and 'y'</td>
  <td>integers, required</td>
 </tr>
 <tr>
  <td>percent</td>
  <td>integer, optional</td>
  <td>percent chance this item will appear in the dungeon (default is 100).</td>
 </tr>
 <tr>
  <td>can_push</td>
  <td>integer, optional</td>
  <td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, optional</td>
  <td>string label uniquely identiying this game object within the current room.</td>
 </tr>
 <tr>
  <td>name</td>
  <td>string, optional</td>
  <td>the short name of this object (shown, for example, in tooltips).</td>
 </tr>
 <tr>
  <td>description</td>
  <td>string, optional</td>
  <td>the long description of this object (shown in tooltips).</td>
 </tr>
 <tr>
  <td>passable</td>
  <td>boolean, optional</td>
  <td>set to 1 if the player can walk over this object, 0 if not.</td>
 </tr>
 <tr>
  <td>visblock</td>
  <td>boolean, optional</td>
  <td>set to 1 if this object blocks the player's visibility, 0 if not.</td>
 </tr>
 <tr>
  <td>png</td>
  <td rowspan="2">sprite, required</td>
  <td rowspan="2">sprite to show for this custom object. You may use either of the options presented.</td>
 </tr>
 <tr>
  <td>
   <ul>
    <li>pngSprite</li>
    <li>pngFirst</li>
    <li>pngNum</li>
    <li>pngRate</li>
    <li>(sometimes) pngAnimate</li>
  </td>
 </tr>
 <tr>
  <td>hitsNeededToBreak</td>
  <td>integer, optional</td>
  <td>how many hits are needed to break this custombreakable (default is 0).</td>
 </tr>
 <tr>
  <td>hitsTaken</td>
  <td>integer, optional</td>
  <td>how many hits has this custombreakable already taken (default is 0)</td>
 </tr>
 <tr>
  <td>breaking</td>
  <td rowspan="2">sprite, optional</td>
  <td rowspan="2">sprite to show immediately after this custombreakable has been broken. You may use either of the options presented.</td>
 </tr>
 <tr>
  <td>
   <ul>
    <li>breakingSprite</li>
    <li>breakingFirst</li>
    <li>breakingNum</li>
    <li>breakingRate</li>
    <li>(sometimes) breakingAnimate</li>
  </td>
 </tr>
 <tr>
  <td>broken</td>
  <td rowspan="2">sprite, required</td>
  <td rowspan="2">sprite to show after this custombreakable has been broken. You may use either of the options presented.</td>
 </tr>
 <tr>
  <td>
   <ul>
    <li>brokenSprite</li>
    <li>brokenFirst</li>
    <li>brokenNum</li>
    <li>brokenRate</li>
    <li>(sometimes) brokenAnimate</li>
  </td>
 </tr>
</table>

### customengraving
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>at</td>
  <td>point, required</td>
  <td rowspan="2">Tile at (X,Y) where the game object will be created. You may use either of these two.</td>
 </tr>
 <tr>
  <td>'x' and 'y'</td>
  <td>integers, required</td>
 </tr>
 <tr>
  <td>percent</td>
  <td>integer, optional</td>
  <td>percent chance this item will appear in the dungeon (default is 100).</td>
 </tr>
 <tr>
  <td>can_push</td>
  <td>integer, optional</td>
  <td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, optional</td>
  <td>string label uniquely identiying this game object within the current room.</td>
 </tr>
 <tr>
  <td>name</td>
  <td>string, optional</td>
  <td>the short name of this object (shown, for example, in tooltips).</td>
 </tr>
 <tr>
  <td>description</td>
  <td>string, optional</td>
  <td>the long description of this object (shown in tooltips).</td>
 </tr>
 <tr>
  <td>passable</td>
  <td>boolean, optional</td>
  <td>set to 1 if the player can walk over this object, 0 if not.</td>
 </tr>
 <tr>
  <td>visblock</td>
  <td>boolean, optional</td>
  <td>set to 1 if this object blocks the player's visibility, 0 if not.</td>
 </tr>
 <tr>
  <td>png</td>
  <td rowspan="2">sprite, required</td>
  <td rowspan="2">sprite to show for this custom object. You may use either of the options presented.</td>
 </tr>
 <tr>
  <td>
   <ul>
    <li>pngSprite</li>
    <li>pngFirst</li>
    <li>pngNum</li>
    <li>pngRate</li>
    <li>(sometimes) pngAnimate</li>
  </td>
 </tr>
</table>

As of DoD 1.0.10, the name and description of customengravings never display, not even on mouse-over.

### element
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>at</td>
  <td>point, required</td>
  <td rowspan="2">Tile at (X,Y) where the game object will be created. You may use either of these two.</td>
 </tr>
 <tr>
  <td>'x' and 'y'</td>
  <td>integers, required</td>
 </tr>
 <tr>
  <td>percent</td>
  <td>integer, optional</td>
  <td>percent chance this item will appear in the dungeon (default is 100).</td>
 </tr>
 <tr>
  <td>can_push</td>
  <td>integer, optional</td>
  <td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, optional</td>
  <td>string label uniquely identiying this game object within the current room.</td>
 </tr>
 <tr>
  <td>type</td>
  <td>string, required</td>
  <td>the type of element to be created, currently one of:
   <ul>
    <li>bookshelf (can set contents to the name of an item as it appears in itemDB.xml, for example <code>contents="Copper Bolt"</code>).</li>
    <li>lever (mostly used to control scripts).</li>
    <li>lutefiskstatue</li>
    <li>portal (this spawns a mysterious portal. It will only work if the player has ROTDG installed).</li>
    <li>anvil (Krong)</li>
    <li>statue (Inconsequentia)</li>
    <li>dredmorstatue (XP when broken)</li>
    <li>evilchest</li>
    <li>freezer</li>
    <li>bbq</li>
    <li>fountain</li>
    <li>craftvending</li>
    <li>foodvending</li>
    <li>boltvending</li>
    <li>drinkvending</li>
    <li>throwvending</li>
    <li>dirt</li>
   </ul>
  </td>
 </tr>
 <tr>
  <td>contents</td>
  <td>string, optional</td>
  <td>the name of an item as it appears in itemDB.xml, for example <code>contents="Copper Bolt"</code>. Only valid for type="bookshelf".</td>
 </tr>
</table>

### horde
Horde creates a small group of monsters of the same type. They're given a random regiment name. One monster is designated the leader and recolored. If the leader dies, this sometimes causes the other monsters to flee (depends on monster AI settings, as well as situation).
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>at</td>
  <td>point, required</td>
  <td rowspan="2">Tile at (X,Y) where the game object will be created. You may use either of these two.</td>
 </tr>
 <tr>
  <td>'x' and 'y'</td>
  <td>integers, required</td>
 </tr>
 <tr>
  <td>percent</td>
  <td>integer, optional</td>
  <td>percent chance this item will appear in the dungeon (default is 100).</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, optional</td>
  <td>string label uniquely identiying this game object within the current room.</td>
 </tr>
 <tr>
  <td>name</td>
  <td>string, optional</td>
  <td>the short name of this object (shown, for example, in tooltips).</td>
 </tr>
 <tr>
  <td>min</td>
  <td>integer, optional</td>
  <td>the minimum number of monsters that will appear in the horde (default taken from minimum horde size in tweakDB.xml).</td>
 </tr>
 <tr>
  <td>additional</td>
  <td>integer, optional</td>
  <td>up to this many additional monsters will appear in the horde (default taken from additional horde size in tweakDB.xml).</td>
 </tr>
</table>

Supposedly, min sets the minimum nuymber of monsters in the horde, and additional sets the maximum that could be added to the minimum with the game selecting a random number within the range of min to min+additional. However, tests (using DoD 1.0.9) with min="1" and additional="0" resulted in a horde of 4 or 5, so something's not working as advertised (or additional="0" is bugged, perhaps?)

### lever
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>at</td>
  <td>point, required</td>
  <td rowspan="2">Tile at (X,Y) where the game object will be created. You may use either of these two.</td>
 </tr>
 <tr>
  <td>'x' and 'y'</td>
  <td>integers, required</td>
 </tr>
 <tr>
  <td>percent</td>
  <td>integer, optional</td>
  <td>percent chance this item will appear in the dungeon (default is 100).</td>
 </tr>
 <tr>
  <td>can_push</td>
  <td>integer, optional</td>
  <td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, optional</td>
  <td>string label uniquely identiying this game object within the current room.</td>
 </tr>
 <tr>
  <td>activated</td>
  <td>boolean, optional</td>
  <td>set to 1 if the lever should be activated, 0 if not (default is 0).</td>
 </tr>
</table>

You must define via script what the lever does. This is _not_ how the game makes those levers that open little treasure rooms.

### loot
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>at</td>
  <td>point, required</td>
  <td rowspan="2">Tile at (X,Y) where the game object will be created. You may use either of these two.</td>
 </tr>
 <tr>
  <td>'x' and 'y'</td>
  <td>integers, required</td>
 </tr>
 <tr>
  <td>percent</td>
  <td>integer, optional</td>
  <td>percent chance this item will appear in the dungeon (default is 100).</td>
 </tr>
 <tr>
  <td>can_push</td>
  <td>integer, optional</td>
  <td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, optional</td>
  <td>string label uniquely identiying this game object within the current room.</td>
 </tr>
 <tr>
  <td>amount</td>
  <td>integer, optional</td>
  <td>the number of loot to create.</td>
 </tr>
 <tr>
  <td><a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Types#loot-types">type</a></td>
  <td>string</td>
  <td>the type of loot to create. A list of valid types can be found on <a href="https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Item-Types#loot-types">Item Types: Loot Types</a>.</td>
 </tr>
 <tr>
  <td>subtype</td>
  <td>string optional</td>
  <td>the name of an item as it appears in itemDB.xml, for example, subtype="Copper Ingot".</td>
 </tr>
 <tr>
  <td>artifact</td>
  <td>boolean, optional</td>
  <td>set to 1 if the loot should be an artifact, 0 if not.</td>
 </tr>
</table>

Type="potion" and type="wand" are notorious for sometimes disregarding the special="1" tags on the items they call.

### monster
Creates a single monster.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>at</td>
  <td>point, required</td>
  <td rowspan="2">Tile at (X,Y) where the game object will be created. You may use either of these two.</td>
 </tr>
 <tr>
  <td>'x' and 'y'</td>
  <td>integers, required</td>
 </tr>
 <tr>
  <td>percent</td>
  <td>integer, optional</td>
  <td>percent chance this item will appear in the dungeon (default is 100).</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, optional</td>
  <td>string label uniquely identiying this game object within the current room.</td>
 </tr>
 <tr>
  <td>name</td>
  <td>string, optional</td>
  <td>the short name of this object (shown, for example, in tooltips).</td>
 </tr>
</table>

### pedestal
This creates a book on a stand. When you click on the bookk, a window pops open to display text. An example would be the "tome of fire or ice" room, or the Emergency Dungeon Warning System in YHTNTEP.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>at</td>
  <td>point, required</td>
  <td rowspan="2">Tile at (X,Y) where the game object will be created. You may use either of these two.</td>
 </tr>
 <tr>
  <td>'x' and 'y'</td>
  <td>integers, required</td>
 </tr>
 <tr>
  <td>percent</td>
  <td>integer, optional</td>
  <td>percent chance this item will appear in the dungeon (default is 100).</td>
 </tr>
 <tr>
  <td>can_push</td>
  <td>integer, optional</td>
  <td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, optional</td>
  <td>string label uniquely identiying this game object within the current room.</td>
 </tr>
 <tr>
  <td>name</td>
  <td>string, required</td>
  <td>the short name of this object (shown, for example, in tooltips).</td>
 </tr>
 <tr>
  <td>text</td>
  <td>string, required</td>
  <td>the text to be displayed to the player when this pedestal is clicked.</td>
 </tr>
</table>

### trap
Creates a trap at the specified location.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>at</td>
  <td>point, required</td>
  <td rowspan="2">Tile at (X,Y) where the game object will be created. You may use either of these two.</td>
 </tr>
 <tr>
  <td>'x' and 'y'</td>
  <td>integers, required</td>
 </tr>
 <tr>
  <td>percent</td>
  <td>integer, optional</td>
  <td>percent chance this item will appear in the dungeon (default is 100).</td>
 </tr>
 <tr>
  <td>can_push</td>
  <td>integer, optional</td>
  <td>set to 1 if the player can push this game object around the dungeon, 0 if not.</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, optional</td>
  <td>string label uniquely identiying this game object within the current room.</td>
 </tr>
 <tr>
  <td>name</td>
  <td>string, optional</td>
  <td>the short name of this object (shown, for example, in tooltips).</td>
 </tr>
</table>

If you name a trap that uses a wall-mounted launcher, the at= or x= y= will dictate where the trigger mechanism spawns. The launcher will appear on the first wall or breakable wall in a straight line north of the trigger. Note that if it spawns on a "!" wall it will make it very difficult for the player to access whatever is behind that breakable wall.

## Room Script Conditions

### activated
True if the specified lever has activation state equal to activated.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>not</td>
  <td>boolean, optional</td>
  <td> set to 1 to take the boolean not of this condition (default is 0). In this case, the condition would check that the lever is <i>not</i> activated.</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, required</td>
  <td>A string label uniquely identifying a game object within the current room.</td>
 </tr>
 <tr>
  <td>notfound</td>
  <td>boolean, optional</td>
  <td>what to return if there's no game object with label id. The default is notfound="0".</td>
 </tr>
 <tr>
  <td>activated</td>
  <td>boolean, optional</td>
  <td>the activation state to compare the lever's current activation state to 1 (activated) or 0 (de-activated).</td>
 </tr>
</table>

### activated_changed
True if the specified lever had its activation state changed to activated this game tick.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>not</td>
  <td>boolean, optional</td>
  <td> set to 1 to take the boolean not of this condition (default is 0). In this case, the condition would check that the lever has not changed right now (very niche use).</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, required</td>
  <td>A string label uniquely identifying a game object within the current room.</td>
 </tr>
 <tr>
  <td>notfound</td>
  <td>boolean, optional</td>
  <td>what to return if there's no game object with label id. The default is notfound="1".</td>
 </tr>
 <tr>
  <td>activated</td>
  <td>integer, optional</td>
  <td>the activation state to compare the lever's new activation state to 1 (activated) or 0 (de-activated).</td>
 </tr>
</table>

### at
True if the specified game object has the given tile (X,Y).
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>not</td>
  <td>boolean, optional</td>
  <td> set to 1 to take the boolean not of this condition (default is 0). In this case, the condition would check that the object is not at those coordinates.</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, required</td>
  <td>A string label uniquely identifying a game object within the current room.</td>
 </tr>
 <tr>
  <td>notfound</td>
  <td>boolean, optional</td>
  <td>what to return if there's no game object with label id. The default is notfound="0".</td>
 </tr>
 <tr>
  <td>at</td>
  <td>point, required</td>
  <td rowspan="2">the tile (X,Y) to compare the game object's tile (X,Y) to. You may use either of the options.</td>
 </tr>
 <tr>
  <td>X and Y</td>
  <td>integers, required</td>
 </tr>
</table>

### entered
True if the player entered this room this game tick.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>not</td>
  <td>boolean, optional</td>
  <td> set to 1 to take the boolean not of this condition (default is 0). In this case, the condition would check that the player had not just entered the room - very unlikely you'd want to test this.</td>
 </tr>
</table>

### event
True if the specified event was triggered by the specified game object on this game tick.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>not</td>
  <td>boolean, optional</td>
  <td> set to 1 to take the boolean not of this condition (default is 0). In this case, the condition would check that the event has <i>not</i> been just triggered.</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, required</td>
  <td>A string label uniquely identifying a game object within the current room.</td>
 </tr>
 <tr>
  <td>notfound</td>
  <td>boolean, optional</td>
  <td>what to return if there's no game object with label id. The default is notfound="0".</td>
 </tr>
 <tr>
  <td>event_type</td>
  <td>string, required</td>
  <td>the triggered event. Currently, hit (for custombreakable game objects), broken (for custombreakable game objects) are supported.</td>
 </tr>
</table>

### exited
True if the player exited this room this game tick.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>not</td>
  <td>boolean, optional</td>
  <td> set to 1 to take the boolean not of this condition (default is 0). In this case, the condition would check that the player has not just left the room - very unlikely you'd want to test this.</td>
 </tr>
</table>

### isalive
True if the specified monster is alive.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>not</td>
  <td>boolean, optional</td>
  <td> set to 1 to take the boolean not of this condition (default is 0). For example, <code>&lt;isalive id="monster" not="1"/&gt;</code> is equivalent to <code>&lt;isdead id="monster"/&gt;</code>.</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, required</td>
  <td>A string label uniquely identifying a game object within the current room.</td>
 </tr>
 <tr>
  <td>notfound</td>
  <td>boolean, optional</td>
  <td>what to return if there's no game object with label id. The default is notfound="0".</td>
 </tr>
</table>

### isdead
True if the specified monster is dead.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>not</td>
  <td>boolean, optional</td>
  <td> set to 1 to take the boolean not of this condition (default is 0). For example, <code>&lt;isdead id="monster" not="1"/&gt;</code> is equivalent to <code>&lt;isalive id="monster"/&gt;</code>.</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, required</td>
  <td>A string label uniquely identifying a game object within the current room.</td>
 </tr>
 <tr>
  <td>notfound</td>
  <td>boolean, optional</td>
  <td>what to return if there's no game object with label id. The default is notfound="0".</td>
 </tr>
</table>

### started
True if the specified clock has started state equal to started.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>not</td>
  <td>boolean, optional</td>
  <td> set to 1 to take the boolean not of this condition (default is 0). For example, <code>&lt;started id="clock" not="1"/&gt;</code> is equivalent to <code>&lt;stopped id="clock"/&gt;</code>.</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, required</td>
  <td>A string label uniquely identifying a game object within the current room.</td>
 </tr>
 <tr>
  <td>notfound</td>
  <td>boolean, optional</td>
  <td>what to return if there's no game object with label id. The default is notfound="0".</td>
 </tr>
 <tr>
  <td>started</td>
  <td>boolean, optional</td>
  <td>the started state to compare the clock's current started state to -- 1 for started (default), 0 for stopped. For example, <code>&lt;started id="clock"/&gt;</code> checks if the clock is started, and <code>&lt;started id="clock" started="0"/&gt;</code> checks if clock has started="0", meaning that it has stopped.</td>
 </tr>
</table>

### stopped
True if the specified clock has stopped state equal to stopped.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Argument</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>not</td>
  <td>boolean, optional</td>
  <td> set to 1 to take the boolean not of this condition (default is 0). For example, <code>&lt;stopped id="clock" not="1"/&gt;</code> is equivalent to <code>&lt;started id="clock"/&gt;</code>.</td>
 </tr>
 <tr>
  <td>id</td>
  <td>string, required</td>
  <td>A string label uniquely identifying a game object within the current room.</td>
 </tr>
 <tr>
  <td>notfound</td>
  <td>boolean, optional</td>
  <td>what to return if there's no game object with label id. The default is notfound="0".</td>
 </tr>
 <tr>
  <td>stopped</td>
  <td>boolean, optional</td>
  <td>the stopped state to compare the clock's current stopped state to -- 1 for stopped (default), 0 for started. For example, <code>&lt;stoppedid="clock"/&gt;</code> checks if the clock is stopped, and <code>&lt;stopped id="clock" started="0"/&gt;</code> checks if clock has stopped="0", meaning that it has started.</td>
 </tr>
</table>

## Room Script Actions

### create
Create a brand new game object at a certain tile.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Arguments</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>create_type</td>
  <td>string, required</td>
  <td>the type of game object to create. This whould be a tag valid in a <code>&lt;room&gt;&lt;/room&gt;</code> block in rooms.xml. All sttributes other than create_type are parsed by the specified tag exactly as if they were in a <code>&lt;room&gt;&lt;/room&gt;</code> block.</td>
 </tr>
</table>

### move
Move a game object to a new tile of the level.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Arguments</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>id</td>
  <td>string, required</td>
  <td>A string label uniquely identifying an game object within the current room.</td>
 </tr>
 <tr>
  <td>at</td>
  <td>point, required</td>
  <td rowspan="2">the tile (X,Y) to move the game object to. You may use either of the options.</td>
 </tr>
 <tr>
  <td>X and Y</td>
  <td>integers, required</td>
 </tr>
</table>

### remove
Remove a game object from the game entirely.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Arguments</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>id</td>
  <td>string, required</td>
  <td>A string label uniquely identifying a game object within the current room.</td>
 </tr>
</table>

### set
Set a property on an existing game object.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Arguments</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>id</td>
  <td>string, required</td>
  <td>A string label uniquely identifying a game object within the current room.</td>
 </tr>
 <tr>
  <td>set_type</td>
  <td>string, required</td>
  <td>the property to set. Currently, passable (for customblocker game objects), started (for clock game objects), stopped (for clock game objects) are supported.</td>
 </tr>
 <tr>
  <td>value</td>
  <td>integer, required</td>
  <td>the value to set the property to. Currently, all values are either 0 (false) or 1 (true).</td>
 </tr>
</table>

### spell
Cast a spell.
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Arguments</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>casts</td>
  <td>string, required</td>
  <td>the spell name to be cast, as it appears in spellDB.xml. Example: casts="Weak Firebolt".</td>
 </tr>
 <tr>
  <td>sourceat</td>
  <td>point, optional</td>
  <td rowspan="2">the source position (X,Y) of the spell. If not specified, defaults to the player's position. You may use either of the options.</td>
 </tr>
 <tr>
  <td>sourceX and sourceY</td>
  <td>integers, optional</td>
 </tr>
 <tr>
  <td>targetat</td>
  <td>point, optional</td>
  <td rowspan="2">the target position (X,Y) of the spell. If not specified, defaults to the player's position. You may use either of the options.</td>
 </tr>
 <tr>
  <td>targetX and targetY</td>
  <td>integers, optional</td>
 </tr>
</table>

### ticker
Display text in the ticker
<table>
 <tr>
  <th align="center">Tag</th>
  <th align="center">Arguments</th>
  <th align="center">Description</th>
 </tr>
 <tr>
  <td>text</td>
  <td>string, required</td>
  <td>the text to display in the ticker. (Special thanks to forum user Aquaman for much of this into!)</td>
 </tr>
</table>