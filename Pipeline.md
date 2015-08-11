# Summary

The asset pipeline uses several open-source tools to go from raw assets to baked tilesheets.

# Wrangling

All items are stored as a JSON file that sits on the top of the hierarchy. 

# Rendering

Using Blender, we open the armature and add in the right textures for the legs, torso, head, or instruments. Load in the right file, disable vertex groups. You know - crazy stuff like that.

`blender -x Source/renderer.py`

# Stitching

Using ImageMagick, we stitch together the appropriate renders from Blender. Maybe load 'em into python. Maybe command line - not sure, but things could get crazy.

# Layering (in engine)

Using a default skin-colour, the layers are assembled in the engine to form the animated tilesheets for each character. This actually was the first to get working.

```actionscript
`Avatar.combineBitmaps( slots:Array<Slot> );`