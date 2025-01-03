**Debug Mode** is a way to run the game which shows you a console window that contains debugging information. That is, text about the game statte and what is occurring behind the scenes. One can utilize the console display to easily read damage modifiers and actions to help in the balancing of one's mod. In addition, debug mode enables keyboard shortcuts to instantly level up your character, reveal the entire map, change floors up and down, or give yourself free items. These tools can drastically speed up mod testing.

1. [Configuring Debug Mode](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Debug-Mode#configuring-debug-mode)<br/>
1.1. [Using Steam](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Debug-Mode#using-steam)<br/>
1.2. [Using a Shortcut in Windows](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Debug-Mode#using-a-shortcut-in-windows)<br/>
1.3. [Using Terminal on a Mac](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Debug-Mode#using-terminal-on-a-mac)
2. [Advice to Fully Utilize Debug Mode](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Debug-Mode#advice-to-fully-utilizing-debug-mode)
3. [Debug Keyboard Commands](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Debug-Mode#debug-keyboard-commands)
4. [Debug Mode Commands](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Debug-Mode#debug-mode-commands)

## Configuring Debug Mode
There are multiple ways to launch the game in debug mode. The simples two are: editing the Steam launch options, or using a shortcut.

### Using Steam
1. In your Steam Library, right click on Dungeons of Dredmor and select "Properties".
2. On the General tab, press the "Set Launch Options" button.
3. In the dialog box, enter the text **-debug-flag**
4. Press OK to close the start options.
5. Press Close to close the Properties window.
6. The game will now launch in debug mode every time until you remove the -debug-flag from the launch options.

### Using a Shortcut in Windows
1. Navigate to your Dungeons of Dredmor game folder using Windows. It is in your Steam folder which is usually in "C:\Program Files" or "C:\Prigram Files (x86)", unless you installed Steam somewhere else. Inside the Steam folder, it will be located in \Steam\steamapps\common\\. The full path will be something like "C:\Program Files (x86)\Steam\steamapps\common\dungeons of dredmor\\".
2. Inside this folder, you will see the file "Dungeons of Dredmor.exe". This is the game executable.
3. Right-click on the game exe and select "Create Shortcut". This will create a shortcut icon named "Shortcut to Dungeons of Dredmor.exe" in this same folder.
4. Right click on the chortcut and choose "Properties". This will open the Properties window and should select the Shortcut tab.
5. In the Properties window on the Shortcut tab, you will see a box labeled "Target". It will contain the full path to the game executable. If the path contains spaces (e.g. "C:\Program Files\\...") then the path will be surrounded in double quotes. These must be kept.
6. Click anywhere in the "Target" text box and press the "End" key on your keyboard. This will move the cursor all the way to the end of the box. You could also use the arrow keys to achieve this. The cursor must be after the final double quote if there is one.
7. With the cursor at the end of the box, press the Spacebar key to add a space then type in **-debug-flag**. The Target text bos should now contain something like: `"C:\Program Files(x86)\Steam\steamapps\common\dungeons of dredmor\Dungeons of Dredmor.exe" -debug-flag`
8. Press the OK button in the Properties window to save this change and close the window.
9. Any time you want to launch the game in debug mode, you double click this shortcut rather than launching it the normal way. You can move the shortcut to anywhere on your computer, like the Desktop or your Start Menu, and you can rename it if you'd like.

### Using Terminal on a Mac
How to get into debug mode on a Mac, without using Steam.
1. Go to your Applications folder, and then your Utilities folder that's inside it.
2. There's a program there called "Terminal", double-click on it.
3. In Terminal, use the cd command to direct Terminal to the folder where Dredmor resides. Something along the lines of: "cd /Users/YOURUSERNAME/Library/Application\ Support/Steam/SteamApps/common/dungeons\ of\ dredmor/Dungeons\ of\ Dredmor.app/Contents/MacOS". This cd path will be different if you don't have Steam, but you should be able to figure it out fairly easily based on where the game is located on your drive. Note that "/" and "\\" distinctions are vert important. "/" indicates the next level of the folder. "\\" replaces any spaces in the file or folder name.
4. In Terminal, enter the following command: "./dredmor -debug-flag"

## Advice to Fully Utilize Debug Mode
It is recommended that you run Dungeons of Dredmor in windowed mode at a lower resolution than your monitor's full resolution. This will let you simultaneously view the console window while playing the game.

## Debug Keyboard Commands
The following keyboard commands are available in debug mode.
<table>
 <tr>
  <th align="center">Keystroke</th>
  <th align="center">Effect</th>
 </tr>
 <tr>
  <td><code>L</code></td>
  <td>Reveal the entire map</td>
 </tr>
 <tr>
  <td><code>l</code></td>
  <td>Levels the hero up 15 times.</td>
 </tr>
 <tr>
  <td><code>p</code></td>
  <td>Goes down a dungeon level.</td>
 </tr>
 <tr>
  <td><code>P</code></td>
  <td>Goes up a dungeon level.</td>
 </tr>
 <tr>
  <td><code>+</code></td>
  <td>Speeds up animations (also available during regular play).</td>
 </tr>
 <tr>
  <td><code>-</code></td>
  <td>Speeds down animations (also available during regular play).</td>
 </tr>
 <tr>
  <td><code>b</code></td>
  <td>Takes you to the pocket dimension.</td>
 </tr>
 <tr>
  <td><code>I</code></td>
  <td>Gives you some random loot based on dungeon level.</td>
 </tr>
</table>

## Debug Mouse Commands
There's only one: In debug mode, if you click anywhere on the Minimal, you will teleport to the room you click on, even if that room hasn't been revealed yet.

Special thanks to Aquaman, a.k.a. Tyler Spencer, for this info!