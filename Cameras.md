## Importing Cameras

When exporting cameras directly in a scene from Blender through GLTF, they export with an additional node in between the camera and its parent to correct the orientation difference between Blender (where +Z is up and -Y is forward) and OpenGL / Tetra3D (where +Y is up and -Z is forward). The added Node will have the name of the original Camera in Blender, while the actual camera object will have the original name plus "_Correction". This process is done so that animations involving the camera's transform work correctly when importing from GLTF.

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