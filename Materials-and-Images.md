(This page assumes you're using Blender as your 3D modeler.)

By default, image data is exported automatically as part of the GLTF / GLB file, and so will be loaded automatically into Tetra3d. If you don't want to enable this, you can disable it by specifying a `GLTFLoadOptions` object when you call `tetra3d.LoadGLTFData()` or `tetra3d.LoadGLTFFile()`. Currently, each `Mesh` can only have one `Material`, and each `Material` can have one `*ebiten.Image` for texturing.

When modeling your object in Blender, you can use an image node with your texture map and multiply it by vertex colors using the Vertex Color node. 

Color management should be set to sRGB (which is the default) for colors to be visually accurate both in Blender and Tetra3d.