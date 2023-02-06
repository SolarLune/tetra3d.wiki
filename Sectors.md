![Sector Checkbox](images/Sectors.png)

Sectors are an easy way to graphically partition primarily indoor / enclosed game spaces into individual sections that Tetra3D will automatically handle. As you move the camera through the game scene, Tetra3D will only render relevant sectors to help maintain a smooth framerate. This gives you more control over how heavily your game runs.

To enable sectors, simply check off the "Is a Sector" checkbox in Blender on the Object panel (seen above), and enable sector-based rendering either from the Tetra3D Render panel in Blender:

![Sector Rendering Checkbox](images/SectorRendering.png)

... or on Cameras directly with `Camera.SectorRendering`.

Doing this creates a Sector on a Model when it is loaded into a Scene in Tetra3d. Each Sector is comprised of an AABB that should completely surround a Model. Sectors are automatically connected to each other by touch / enclosure. If multiple Sectors overlap and a Camera is inside of them, the Camera will consider the smallest Sector the first Sector (think "being inside a room (a sector) in an house (a bigger sector)").

Sectors are usually static, though if you need to move one, its links to its neighboring Sectors would need to be updated. You can do this by accessing the Sector through the Model (`Model.Sector`), and then calling `Sector.Neighbors.Clear()` followed by `Sector.UpdateNeighbors(others)` with a slice of the other sector models in the scene.

If you parent a Model to a Sector, it will only render if the Sector is also rendering.

## Sector Rendering Depth

When enabled, Tetra3D will render the current Sector, and any neighbors up to the depth limit (`Camera.SectorRenderDepth`). Each neighbor counts as one. To illustrate this, if you had a map laid out like this:

```
A - B - C       H
    |   |       |
    D - E - F - G

```
... And you were rendering the scene from Sector F with a depth of 2, you would render sectors F, G, H, E, C, and D (so up to 2 away from sector F).
