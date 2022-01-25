Tags are available in Tetra3D as a means to specify properties on or identify Nodes. 

These properties are exported from Blender in the GLTF export if the setting is enabled in the exporter settings (Include > Data: Custom Properties). Material, Mesh, and Object custom properties are exported into tags of Nodes.

![Custom Properties](https://i.imgur.com/q4e3rNH.png)

You can find an Object with a specific tag name using `Node.FindByTags()`, and can retrieve them using the `Tags()` object, which is a map of string to `interface{}` objects:

```damage := spikes.Tags().Get("damage").(*float64) // Get the damage from the tag and cast it into a float64```