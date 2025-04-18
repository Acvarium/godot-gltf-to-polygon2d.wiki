Welcome to the **Godot GLTF to Polygon2d** wiki!

## Exporting object visibility data with animation

Sometimes it is necessary to animate the visibility of the object. The traditional way is to set the scale of the object to 0. And I do not like this approach. There is a Visibility:visible value in Godot. Why not use it?
To do so, in Blender during the setup and rigging process, you need to create bones with the name of the object and "_visible" suffix at the end of the name. "mouth_visible" for instance. Next is to animate the scale of this bone. Cut-down value is 0.9. If it is higher than that, the object will be visible. And if lower, the object will be hidden. It can be set up with drivers in Blender. 



