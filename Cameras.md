## Importing Cameras

Previously, when exporting cameras through Tetra3D, they would have a node added to correct the orientation difference between Blender and Tetra3D / OpenGL / GLTF. However, this is no longer done with the latest version of the GLTF exporter in the current version of Blender (3.2.1). Now, cameras are serialized and deserialized as individual nodes, as one might expect.

## Depth texture

The depth texture is, by default, rendered when rendering a Model in Tetra3D. The texture allows objects to intersect by checking to see if a previous object has written to the texture with a higher depth value. If so, the rendering object can draw on top. If not, it can't, and so you get a visual intersection.

Previously, the depth texture was a simple grayscale texture, indicating the overall depth from 0.0 to 1.0. Because this was a grayscale texture, there was a maximum of 256 depth values. Now, the depth texture has been upgraded to give more precision by embedding the depth in the R, G, and B channels of the texture. Below is an example.

![Depth texture example](https://i.imgur.com/tyxfwWW.gif)

As can be seen in the gif, depth increases in the R, G, and B channels _separately_ the further away it gets from the camera, with each channel cycling as it reaches its upper limit of 255. To get the actual depth value (from 0 to 1) from this texture using [Kage](https://ebiten.org/documents/shader.html#Shading_language_Kage), you would decode the depth of the color from the texture using the following decoding function:

```go
func decodeDepth(rgba vec4) float {
    return rgba.r + (rgba.g / 255) + (rgba.b / 65025)
}
```