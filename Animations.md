As of v0.3, animations actually work just fine in Tetra3D, but require that you use the GLTF or GLB file formats - the DAE importer doesn't currently support animations. This is because the Blender DAE exporter only supports one animation per object currently, so it makes more sense to simply support GLTF / GLB files for animations.

When you import a GLTF or GLB file, the contents get converted to Tetra3D objects and stored in a `Library`. This is a storage place for scenes, meshes, and animations. Animations are indexed according to their name. Playback of animations starts on frame 0.

(This page assumes you're using [Blender](https://www.blender.org) as your 3D modeling suite.)

## Object Animations

Object animations (objects simply moving, scaling, or rotating) work by simply calling `Node.AnimationPlayer.Play(animation)` on a Node - the animation can be retrieved from a `Library`. `AnimationPlayer` has a few different functions for controlling playback and a callback that can be set for when the playback loops.

## Skinned Mesh Animations

Skinned mesh / armature-based animations also work, and work similarly as well as Object Animations. However, there are some points to consider.

### Structure

Skinned meshes work by animating vertices from a mesh using an armature - this is the skinning process. The armature object animates, and the mesh bends to mimic the armature. An Armature is converted to a hierarchy of Nodes in Tetra3D. This means that parenting an object (like a weapon or tool) to a bone (like a hand) is relatively trivial - you simply parent the object to the node and play the animation, and the object will move accordingly.

Also, when a skinned Model's `Skinned` property is set to true, its vertices will take into account the Armature's transform and animation. Otherwise, it will default to its own transform and default vertex positions.

### Optimization

You can turn off the skinning process to save frame time using the `Model.Skinned` boolean. This could be used to save frametime when, for example, an object is far away enough from the camera. Note that this flag is also an indicator indicating that the Model _is_ skinned at all.

### Exporting

Try to ensure skinned meshes are exported in the GLTF / GLB file _at origin_ with their position, scale, and rotation reset. Otherwise, while the mesh will animate and appear fine if you continuously animate the model, if you turn off the skinning process, the mesh will reset to an incorrect position.

### Duplicating in-game

If you want to duplicate an animated model, you'll need to clone the armature, clone the model, and then reassign the bones using `Model.ReassignBones(armatureNode)`. Note that the argument passed should be the armature's "object" node, not any of its bones.

## Storing multiple animations in a single file

To store multiple animations in a single file in Blender, you need to place the animations on separate tracks in the NLA (Nonlinear Animation) editor. You can do this by pressing the "Stash" buttons in the Action Editor. You can also press "Push Down" to move animations down to the top NLA track for the object (or create a new one if it doesn't exist or is occupied by a previous animation). You can use the up and down arrows to easily jump to these different animations to edit while keeping the animations starting on the same frame (0).

![](https://i.imgur.com/aZekyie.png)

## Blending

When you play an animation through an AnimationPlayer, by default it will overwrite any previously playing Animation. To blend from the previous animation into the next one, simply set `AnimationPlayer.BlendTime` to the amount of time (in seconds) to blend between the two animations.