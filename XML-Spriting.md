Since we are mortals that can't deal with SPR files, we use XML to point to PNGs, and use these XMLs instead of SPR files. If you're making sprites for monsters, the normal conversion is to place these files in <i><b>Your_mods_name</b>/sprite/monster/<b>name_of_monster</b></i> (replace with backslashes on Windows systems), start in the folder where all your Dredmor mods are kept. If you are unsure where they're kept, go to [How to Start Creating a Mod] and check out where that is in your system.

## Static Sprite
To create a Static Sprite (a sprite with no animation), you can do something like this:
```
<?xml version="1.0" encoding="UTF-8"?>
<sprite>
  <frame>sprite_image.png</frame>
</sprite>
```

<i>sprite_image.png</i> is the PNG file you want to use in the sprite.

## Animated Sprite
In the case where you want to make an animation with the sprite, you can do this:
```
<?xml version="1.0" encoding="UTF-8"?>
<sprite>
  <frame delay="200">image_sequence_001.png</frame>
  <frame delay="80">image_sequence_002.png</frame>
  <frame delay="120">image_sequence_003.png</frame>
</sprite>
```

The _delay_ attribute is used to tell Dredmor how long an image is supposed to be displayed before changing to the next. Note that the time is defined in milliseconds.

## See Also:
[Monster System Reference](https://github.com/dredmor-com/dungeons-of-dredmor/wiki/Monster-System-Reference)