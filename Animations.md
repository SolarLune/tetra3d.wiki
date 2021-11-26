# Animations

As of v0.3 (currently unreleased), animations actually work just fine in Tetra3D, but require that you use the GLTF or GLB file formats - the DAE importer doesn't currently support animations. This is because the Blender DAE exporter only supports one animation per object currently, so it makes more sense to simply support GLTF / GLB files for animations.

When you import a GLTF or GLB file, the contents get converted to Tetra3D objects and stored in a `Library`. This is a storage place for scenes, meshes, and animations. Animations are indexed according to their name.

This page assumes you're using [Blender](https://www.blender.org) as your 3D modeling suite.

## Object Animations

Object animations (objects simply moving, scaling, or rotating) work by simply calling `Node.AnimationPlayer.Play(animation)` on a Node - the animation can be retrieved from a `Library`. `AnimationPlayer` has a few different functions for controlling playback and a callback that can be set for when the playback loops.

## Skinned Mesh Animations

Skinned mesh / armature-based animations also work, and work similarly as well as Object Animations. However, there are some points to consider.

### Exporting

Try to ensure skinned meshes are exported in the GLTF / GLB file _at origin_ with their position, scale, and rotation reset. Otherwise, while the mesh will animate and appear fine if you continuously animate the model, if you turn off the skinning process, the mesh will reset to an incorrect position.

### Duplicating in-game

Skinned meshes work by animating vertices from a mesh using an armature - this is the skinning process. The armature object animates, and the mesh bends to mimic the armature. If you want to duplicate an animated model, you'll need to clone the armature, clone the model, and then reassign the bones using `Model.ReassignBones(armatureNode)`. Note that the argument passed should be the armature's "object" node, not any of its bones.

### Structure

An Armature is converted to a hierarchy of NodeBases in Tetra3D. This means that parenting an object (like a weapon or tool) to a bone (like a hand) is relatively trivial - you simply parent the object to the node and play the animation; the object will move accordingly.

Also, when a skinned Model's `Skinned` property is set to true, its vertices will take into account the Armature's transform and animation. Otherwise, it will default to its own transform and default mesh animation.

### Optimization

You can turn off the skinning process to save frame time using `Model.Skinned`. This would be good to do when, for example, an object is offscreen or far away enough from the camera. Note that this flag is also an indicator indicating that the Model _is_ skinned at all.

## Storing multiple animations in a single file

To store multiple animations in a single file in Blender, you need to place the animations on separate tracks in the NLA (Nonlinear Animation) editor.