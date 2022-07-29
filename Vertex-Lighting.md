![Lighting](https://i.imgur.com/ZAAUtZ0.png)

Lighting has been implemented in Tetra3d as of v0.5, and is done on a per-vertex basis. At some point, it might be better to handle lighting via a fragment shader instead, but that would require rendering the scene to a normal texture, which I have yet to implement.

There are three kinds of lights in Tetra3D:

- Point lights, similar to light bulbs. They cast light omnidirectionally and can have a distance limit (which can improve performance significantly).
- Directional lights, similar to the sun. They cast light everywhere in a single direction.
- Ambient lights, which simply tint all triangles evenly. This can be useful to change the overall mood or light / dark level of a scene. 

All Lights implement INode (and so can be considered nodes), which means they can be positioned and parented like any other Node.

By default, Scenes in Tetra3D are **lit**. To shine lights on a Scene, you'll need to simply add Light nodes to it, either in Blender (ideally exported through the Tetra3D Python addon, [existing in the repo or downloadable separately as an asset alongside the latest release](https://github.com/SolarLune/tetra3d/releases)), or through code.

In Blender's Eevee renderer, each scene's ambient lighting is, by default, affected by the scene's world color and energy. This being the case, when exporting a scene through the Tetra3D add-on, this world color will automatically become an ambient light, so that your in-game look can somewhat match Blender's render.

![Red World](images/redworld.png)

In the above screenshot, in Blender, the world settings are set to have a 0.5 strength red tint, so in Tetra3D, this becomes a 0.5 strength red ambient light, raising the dark level in an attempt to match. While this isn't as accurate as Blender's lighting solution, of course, it's enough to allow you to tweak your lighting to suit a given mood.
