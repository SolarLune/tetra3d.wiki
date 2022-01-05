Lighting has been implemented in Tetra3d as of v0.5, and is done on a per-vertex basis. At some point, it might be better to handle lighting via a fragment shader instead, but that would require rendering the scene to a normal texture, which I have yet to implement.

There are three kinds of lights - Point, Directional, and Ambient. They are all Nodes, which can be positioned and 

By default, Scenes in Tetra3D are unlit. To shine lights on a Scene, you'll need to turn on lighting (which can be done with `Scene.LightingOn`), and then place lights into a Scene. Lights can be placed either via code, or by loading a scene with lights present from a GLTF file. If lights are exported in any scene in a GLTF file, all exported scenes will default to having lighting being enabled.

When exporting lights in Blender, you'll need to enable the "Export Punctual Lights" option on the right-hand side of the exporter settings.
