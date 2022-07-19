Tetra3D is a relatively simple 3D renderer first and foremost. However, I've created a Blender add-on to help smooth out the workflow a bit and gain some additional features. You don't have to install the add-on to use Tetra3D, but it definitely helps if you want to "dig in" a bit more and use Blender to create content for usage with Tetra.

## Installation

To install the Tetra3D add-on, you simply download the .py file from the most-recent releases entry, or from the repo's "home" file list. After that, open Blender, go to the Edit > Preferences menu, and then the Add-ons section. 

Choose "Install" from the top-right, and select the `tetra3d.py` file you downloaded. Enable it by checking its checkbox at the right-hand side of the Tetra3D entry. That will complete the process.

Adding the Tetra3D add-on to Blender will give you  a few new Tetra3D panels - one in the Render Properties section (where the Camera icon is), one in the Object Properties section (where the Object icon [which looks like a "selected" square] is), and one in the Material Properties section.

## Renderer Properties

![Export options](images/addon-export.png)

_Export options, available in the Render Properties section_

To export data from Blender for use with Tetra3D, you can either enable export on save (as described below) and save, or press the Export button above. Note that the second export format option, `.gltf + .bin + textures`, isn't supported properly by Tetra3d as of yet.

By enabling the Export on Save checkbox, your blend file will export to the filepath and format specified automatically whenever you save. 

You can change the filepath and file format to export the data in, as well (note that Tetra3D doesn't properly support the GLTF + bin option). If you leave the filepath blank, it will use the same filepath and filename as the current .blend file. Otherwise, it will expect a full filepath. You can change whether cameras and lights export along-side the data, as well.

You can also choose to pack the textures into the GLTF file, which means that they will be automatically loaded from the file when loading the models. If you choose not to pack the textures into the GLTF file, textures will not be loaded automatically when the mesh is loaded. Instead, the `Mesh.TexturePath` property will populate with the relative path to the texture from the exported mesh file location.

## Object Properties

![Object properties panel](images/addon-object.png)
_Tetra3D Object properties, available in the Object Properties section_

#### Visible

You can tweak visibility on a per-object basis by simply toggling the Visible checkbox.

#### Bounds settings


Each Object has a Bounds field that you can use to change what kind of Bounds Node is instantiated along with the selected object when created (if any). Different bounds types also can have custom sizes - if a custom size isn't set or isn't available for the bounds type (like for Triangle Mesh bounds types), the bounds generally will "wrap" to fit the object. If the object is an empty (and so, has no dimensions to wrap), the bounds object won't be created.

Note that specifying the bounds type in this way simply creates an appropriate Bounds object and parents it to the object you have selected - actually checking for intersections and resolving collisions is still up to you to do in-game.

To copy bounds settings to multiple objects, simply right-click on the property (i.e. the bounds type, custom size boolean, or size parameters), and choose the option to Copy to Selected.

#### Game object properties

Without the Tetra3D Blender add-on, properties can be set up in the vanilla Custom Properties section of Blender and are exported in GLTF files without issue. However, the flow to create and edit custom properties in Blender is a bit awkward, and it's not possible currently to copy custom properties across multiple objects. 

This being the case, the Tetra3D add-on steps in to help fill this role - it allows you to easily add, delete, copy, reorder, and tweak game properties, as can be seen in the screenshot above. Game properties are added to the object's *Tags instance, just like vanilla custom properties.

There are currently a few different game property data types - Bool, Int, Float, String, and Object. The last type, Object, simply allows you to easily point to an object in a scene. If no scene is specified in the scene dropdown menu, then the object dropdown menu can select from all objects in all available scenes.

![Object reference game property type](images/addon-object2.png)
_The Object game property type, here shown pointing to the "Teleport B" object in the Scene named "Scene"_

On export, the reference gets converted to a string, composed as follows: `SCENE_NAME:OBJECT_NAME`. In this string, the first portion, `SCENE_NAME`, is the name of the scene referenced, while `OBJECT_NAME` is the name of the object referenced. The colon delineates these two names (and so, you would use `strings.Split()` to get the two individual portions). If no scene is specified, then SCENE_NAME would be blank.

## Material Properties

![Material properties panel](images/addon-material.png)

In the material properties panel, you can easily tweak a few of the relevant properties that Tetra3D uses. The material color is easily accessible here, and can be used to change the overall color of the material. This is provided because when you pass an image to Blender's material shader to give it a texture, you no longer have the ability to change the overall color of the material from Blender. Instead, this color is used to indicate the color of the material.

The Shadeless property indicates whether lighting should influence the material or not - when it is on, the material is unshaded.

Backface culling and Blend Mode are the same properties as found elsewhere by default in the material section, but are simply here for convenience.

For more information on materials, see the Materials wiki page.

## Collections

Collections, or groups, are also handled correctly, thanks to the add-on. Essentially, the collection instance object becomes a Node, and the objects that compose the Collection are instantiated and parented to that Node. 

So, for example, if you have a collection named "Group" that is comprised of two objects (A and B), and place two instances of it in your scene on export, you would end up with a hierarchy like this in-game:

```
Root
  |
  |_ Group
  |   |__ A
  |   |__ B
  |
  |_ Group.001
      |__ A
      |__ B
```


### Dependent Libraries

Linking objects from separate blend files does work just fine, and doing so forms a hierarchy. When you link objects from a blend file into another and export the target blend file, The Tetra3D addon will export the necessary information to be able to properly instantiate the object later if given the necessary source library. What this means is that when loading a GLTF file with objects from a linked blend file into Tetra3D, it will require that a library be provided that has the linked objects.

![Dependent libraries](images/dependent-libraries.png)

As an example, let's say you have a `level1.blend` file, which contains your first game level. You also have a `player.blend` file, that contains your player character. You link (not append) your player from the `player.blend` file into your game levels - this way, changes you make to the player are automatically mirrored in any levels you export. You then export the `level1.blend` file to a `level1.gltf` file, and `player.blend` into a `player.gltf` file. 

Now, since the player was linked into `level1.gltf` from the player.blend file, `level1.gltf` requires a dependent library, found at the path to the `player.blend` file, relative to the location of `level1.blend`. You could load the `player.gltf` file first, then pass a reference to it into the `GLTFLoadOptions` struct when loading the `level1.gltf` file, thusly:

```go
// Load the Player first - this becomes a Library, as usual.
player, err := tetra3d.LoadGLTFFile("assets/gfx/player.gltf", nil)

if err != nil {
  panic(err)
}

// Create a GLTFLoadOptions struct...
loadOptions := tetra3d.GLTFLoadOptions{}

// Then pass the library as a reference.
loadOptions.DependentLibraryResolver = func(blendPath string) *Library {

  // For now, we return the player library directly for simplicity and clarity. However, a
  // right way to do this would be to wrap this entire process in a resource
  // loading and retrieval function. If a library requires a dependant library,
  // it could then alter the blendPath to refer to the exported GLTF file, and then
  // call the resource retrieval function to either load or retrieve the library (if it has
  // already been loaded).

  return player

}

level1, err := tetra3d.LoadGLTFFile("assets/gfx/level1.gltf", loadOptions)

if err != nil {
  panic(err)
}

```

... Or as mentioned in the comment, modify the blendPath to refer to the exported GLTF file (assuming you place the blend file next to the GLTF export, which you generally should, as that's the only way a "master" library knows where its dependent libraries might be). 

A circular dependency loop (A depends on elements of B, which depends on elements from A) is not officially supported.

## Markers

![Markers](images/markers.png)

_The two marker types; local pose markers on the left, and normal markers on the right_

Markers are small indicators indicating when something should happen in an animation. There are two kinds of markers in Blender - local pose markers (which look like diamonds / Blender bones, and are local to the currently selected animation), and "normal", non-local markers (which persist across multiple animations and look like triangles). 

_Local pose markers_, specifically, are supported by Tetra3D. Local markers that are placed within Blender Animations get exported by the Blender add-on to the corresponding `Tetra3d.Animation`. You can check the markers directly in `Animation.Markers`, or pass a callback function to `AnimationPlayer.OnMarkerTouch()` to be notified when a marker is touched in the process of playing back an animation.

## Paths

As of v0.8, Paths are supported in Tetra3D if the GLTF file is exported through the Tetra3D add-on. To actually use a Path, you would need a Path and a PathReader. A PathReader is an object that moves along a given path, going from the start to the finish depending on a percentage variable.