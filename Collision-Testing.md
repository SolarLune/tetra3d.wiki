Collision testing is done using BoundingObjects, a specific class of Node. There are currently four kinds of BoundingObjects.

- BoundingAABB - An axis-aligned bounding box (or cube). An AABB cannot rotate (or rather, rotating it makes for a differently sized cube that is still axis-aligned).
- BoundingCapsule - A capsule, which can rotate and has a customizeable radius and height.
- BoundingSphere - A 3D sphere, with customizeable radius.
- BoundingTriangles - A triangle mesh, primarily used for terrain or other static objects.

NOTE: Currently, AABB > Triangles and Triangles > Triangles collisions are buggy.

## Checking for collisions

To check for collisions, you simply call `BoundingObject.Colliding(otherBounds)` to see if an object is intersecting with another. You can also get more detail with `BoundingObject.Collision(otherBounds)`, which returns a `Collision` struct. 

A Collision is the result of at least one intersection between two BoundingObjects. Each Intersection struct contains information regarding an intersection between the two Bounds objects, like the contact point, the collision normal, the slope, and the MTV (or minimum translation vector). You can use the MTV to easily move the intersecting object away from the other object. You can also get a few averaged values from the `Collision` struct itself.

You can also check against multiple objects at the same time using `BoundingObject.CollisionTest()` or `BoundingObject.CollisionTestVec()`. Both of these functions allow you to also check for a collision if a BoundingObject were to move in a specific direction. This can be very useful if you want to check for an object in a specific direction, for example (i.e. check downwards for a floor in a platform game).

While not currently implemented yet, ray testing would also be very useful to add and is on the todo list.

## Creating Bounds

There are two ways to create bounding objects in Tetra3D - one way is to do so in code, by simply creating the desired Node and adding it to the node tree. Assuming you use Blender, the other way is to do so from Blender directly. If you install the Blender Add-on, you can specify the Bounds type of an object in Blender, which will then be instantiated as a child underneath the object when creating the scene. See the [[Blender Add-on|Blender-Addon#Object_Properties]] page for more information.