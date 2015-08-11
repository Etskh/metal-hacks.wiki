# Summary

The asset pipeline uses several open-source tools to go from raw assets to baked tilesheets. It starts with a JSON file that contains all the information about slots of all types (slots are everything from equipment to head-styles, to monster outfits.

# Wrangling

All items are stored as a JSON file that sits on the top of the hierarchy. 

```JSON
/* slots.json */
[{
  "name"   : "Hard Face",
  "texture": "assets/character/face/hardface.png",
  "mesh"   : "assets/character/face/hardface.blend",
  "slot"   : "head"
},{
  "name"   : "Debug Player",
  "texture": "assets/character/debug/player.png",
  "mesh"   : "assets/character/debug/base.blend",
  "slot"   : "debug"
}]
```


# Rendering

Using Blender, we open the armature and add in the right textures for the legs, torso, head, or instruments. Load in the right file, disable vertex groups. You know - crazy stuff like that.

`blender -x Source/renderer.py`

# Stitching

Using ImageMagick, we stitch together the appropriate renders from Blender. Maybe load 'em into python. Maybe command line - not sure, but things could get crazy.

# Layering (in engine)

Using a default skin-colour, the layers are assembled in the engine to form the animated tilesheets for each character. This actually was the first to get working.

This is where the engine actually takes the raw slots (rendered images in SMD-space) and converts them to the more useful RGB-space. The resulting tilesheets get layered together and made into the spritesheets they were meant to be!

```actionscript
world.Avatar.combineBitmaps( slots:Array<Slot> );
```