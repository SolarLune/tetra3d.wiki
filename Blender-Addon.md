Tetra3D is a relatively simple 3D hybrid renderer first and foremost. However, I've created a Blender add-on to help smooth out the workflow a bit and gain some additional features.

## Installation

To install the Tetra3D add-on, you simply download the .py file from the most-recent releases entry, or from the repo's "home" file list. After that, open Blender, go to the Edit > Preferences menu, and then the Add-ons section. 

Choose "Install" from the top-right, and select the `tetra3d.py` file you downloaded. Confirm it's installed by searching for it in the add-ons list (or by searching for "Tetra3D" in the search bar at the top-right). Once you've confirmed it's there, enable it by checking its checkbox at the right-hand side of the Tetra3D entry. That will complete the process.

Adding the Tetra3D add-on to Blender will give you two new Tetra3D panels - one in the Render Properties section (where the Camera icon is), and the other in the Object Properties section (where the Object icon [which looks like a "selected" square] is).

## Renderer Properties

#### GLTF export on save

![Export on save](images/addon-export.png)

_Export on Save options, available in the Render Properties section_

By enabling the Export on Save checkbox, your blend file will export to GLTF automatically whenever you save. You can change the filepath and file format to export the data in, as well (note that Tetra3D doesn't properly support the GLTF + bin option). If you leave the filepath blank, it will use the same filepath and filename as the current .blend file. Otherwise, it will expect a full filepath. You can change whether cameras and lights export along-side the data, as well.

## Object Properties

#### Bounds settings

![Export on save](images/addon-object.png)

_Tetra3D Object properties, available in the Object Properties section_

Each Object has a Bounds field that you can use to change what kind of Bounds Node is instantiated along with the selected object when created (if any). Different bounds types also can have custom sizes - if a custom size isn't set or isn't available for the bounds type (like for Triangle Mesh bounds types), the bounds generally will "wrap" to fit the object. If the object is an empty (and so, has no dimensions to wrap), the bounds object won't be created.

Note that specifying the bounds type in this way simply creates an appropriate Bounds object and parents it to the object you have selected - actually checking for intersections and resolving collisions is still up to you to do in-game.

#### Game object properties

Without the Blender add-on, properties as set up in the vanilla Custom Properties section of Blender are exported in GLTF files without issue. 

However, the flow to create and edit custom properties in Blender is a bit awkward, and it's not possible currently to copy custom properties across multiple objects. 

This being the case, the Tetra3D add-on steps in to help fill this role - it allows you to easily add, delete, copy, reorder, and tweak game properties, as can be seen in the screenshot above.

## Collections

Collections, or groups, are also handled, thanks to the add-on. Essentially, the collection instance object becomes a Node, and the objects that compose the Collection are instantiated and parented to that Node. 

So, for example, if you have a collection named "Group" that is comprised of two objects (A and B), and instantiate it, you would end up with a hierarchy like this in-game:

```
Root
  |_ Group
       |__ A
       |__ B
```

Linked objects from separate blend files are not yet supported.
