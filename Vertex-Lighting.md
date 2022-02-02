![Vertex Lighting](https://i.imgur.com/ZAAUtZ0.png)

Lighting has been implemented in Tetra3d as of v0.5, and is done on a per-vertex basis. At some point, it might be better to handle lighting via a fragment shader instead, but that would require rendering the scene to a normal texture, which I have yet to implement.

There are three kinds of lights - Point, Directional, and Ambient. They are all Nodes, which can be positioned and parented like any other Node.

By default, Scenes in Tetra3D are unlit. To shine lights on a Scene, you'll need to turn on lighting (which can be done by setting the `Scene.LightingOn` bool), and then add Light nodes to a Scene. Lights can be placed either via code, or by loading a scene with lights present from a GLTF file. If lights are exported in any scene in a GLTF file, _all_ scenes in the same Library will default to having lighting being enabled. If you want to export lights in the GLTF scene from Blender, you'll need to enable the "Export Punctual Lights" option on the right-hand side of the exporter settings; otherwise, lights don't export.
