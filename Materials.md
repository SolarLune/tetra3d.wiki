(Note that this page assumes you're using Blender as your 3D modeler.)

## Draw calls and MeshParts

A draw call is when Tetra3D sends triangle data to the GPU to render. This happens for each renderable portion (a `MeshPart`) in a Mesh. Meshes are usually split apart into MeshParts according to material slots. If a single material slot is used across an entire Mesh, then all its triangles will belong to a single MeshPart, and so will render in a single draw call (which is good, because it's much faster to batch many triangles together into fewer draw calls than to send fewer triangles to the GPU in more draw calls). 

Depth testing / intersection has been implemented, but only works between draw calls. However, by using multiple materials on an individual model, you can make it render in multiple draw calls, thereby allowing depth testing between portions of the model, if necessary.

When merging Models together using `Model.Merge()`, the receiving Model will reuse its existing MeshParts to merge any passed Models' MeshParts as necessary if:

1) a MeshPart with the needed Material already exists, and 
2) Merging another MeshPart into it won't exceed the triangle limit (21845) / vertex limit (65535).

Otherwise, it will make a new MeshPart as necessary, which means another draw call. In other words, it will be as efficient as possible, and you won't generally have to worry about the results after calling `Model.Merge()`. However, to get the best effects, you want the objects merged to share Materials (see the [stress demo](https://github.com/SolarLune/Tetra3d/blob/main/examples/stress/main.go)). If they have unique materials, then they will all necessitate their own MeshParts, which means you won't get any real benefit from merging them together.

## Transparency

![Transparency demo](https://camo.githubusercontent.com/187031bbf0c7b88f38fab683ec08659e7f5b8240e5ebcf6777f7aab5ce4e1fc3/68747470733a2f2f692e696d6775722e636f6d2f3444684a6f6d432e6a7067)

Transparency is specified by using an opaque or transparent texture and toggling between three different transparency modes on a Material. The three options are opaque (which is default), fully transparent, and alpha clip. Note that the differences between these materials primarily influence how they write to the depth buffer, and so if they obscure other objects. If the depth buffer isn't enabled, material transparency modes wouldn't influence how objects are rendered to the screen.

- Opaque materials write to the depth buffer and obscure objects behind them. Simple.
- Transparent materials don't write to the depth buffer - they do not obscure objects behind them. They are rendered in a second render pass after all non-transparent materials, and in back-to-front sorting order.
- Alpha clip materials write their textures' alpha values to the depth buffer, but not the transparent portions - this would be useful for certain textures or materials that are wholly transparent or opaque - for example, for a 2D character sprite, or a cloak with frayed edges. Alpha clip requires rendering the object and then compositing the result into the finished scene, so it is more CPU and GPU intensive than rendering a fully opaque or transparent object.

Transparency modes are loaded in from exported GLTF files, which comes from Blender's `Material > Blend Mode` settings if you're using Blender. 

![Blender's Alpha Blend options](https://i.imgur.com/x3LXexw.png)

- Tetra3D's Opaque is Blender's Opaque
- Tetra3D's Transparent is Blender's Alpha Blend or Alpha Hash
- Tetra3D's Alpha Clip is Blender's Alpha Clip

## Backface Culling

By default, when importing a GLTF file into Tetra3D, each material's backface culling setting is exported, but is not loaded. This is because by default, Blender does not enable backface culling (as can be seen in the screenshot above). To enable this, simply set the `GLTFLoadOptions.LoadBackfaceCulling` bool; after which, the Backface Culling option in the Blender Material panel will influence the backface culling property of each material in Tetra3D.

## Tips

When texturing your object in Blender, you should leave the material set to Principled BSDF and then modulate the base color using an image or vertex color as necessary (which you can do by clicking the yellow circle next to the Base Color color picker). By using the Principled shader, textures are properly exported in addition.

Color management should be set to sRGB in the file's Render Properties (which is the default) for colors to be visually accurate both in Blender and Tetra3d.

Textures currently do not wrap properly in Tetra3D as Ebiten puts all textures in an atlas for simplicity, so keep this in mind if your UV values exceed the 0.0 to 1.0 range.

By default, textures are combined into the GLTF / GLB file, and so will be loaded automatically into Tetra3d. If you don't want to enable this, you can disable it by creating a `GLTFLoadOptions` object, setting its `LoadImages` field, and then passing that into `tetra3d.LoadGLTFData()` or `tetra3d.LoadGLTFFile()`. 