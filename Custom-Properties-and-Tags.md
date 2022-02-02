Tags are available in Tetra3D as a means to specify properties on or identify Nodes. 

These properties are exported from Blender in the GLTF export if the setting is enabled in the exporter settings (Include > Data: Custom Properties). Material, Mesh, and Object custom properties are exported into the Tags objects of Tetra3D's Material, Mesh, and Node objects, respectively.

![Custom Properties](https://i.imgur.com/q4e3rNH.png)

You can retrieve the data from the custom property using the `Tags()` object, which is, internally, a map of string to `interface{}` objects:

```damage := spikes.Tags().Get("damage").(float64) // Get the damage from the tag and cast it into a float64```