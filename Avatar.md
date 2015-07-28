# Summary

The Avatar is the class that represents all character-like entities in the world. It has layers the parents can combine together to make their animations. In most cases, their owner, Character class will give them the equipment sheets and a skin colour to render the output with.

# Design

Avatar, when moving, will choose its own move animations. It will also be created by the Character object to provide all the layers (as equipment), and returned to the State.

# Technical

The layers are baked together to provide the single spritesheet for a single avatar. It is assumed each avatar will have its own sprite sheet with limited actions.

The character class can add layers with `addLayer( bitmapData:BitmapData, skin:UInt, main:UInt, detail:UInt)` and clear all previous baked layers with `clearLayers()`.

