Tetra3D is a relatively simple 3D hybrid renderer first and foremost. However, I've created a Blender add-on to help smooth out the workflow a bit and gain some additional features.

The Add-on provides the following features:

## GLTF export on save

![Export on save](images/addon-export.png)

_Export on Save options, available in the Render Properties section_

By enabling the Export on Save checkbox, you can ensure that your blend file will export to GLTF automatically whenever you save. You can change the filepath and file format to export data in, as well (note that Tetra3D doesn't properly support the GLTF + bin option).

You can change whether cameras and lights export along-side the data, as well.

These options save along with your .blend file.

## Bounds settings

![Export on save](images/addon-object.png)

_Tetra3D Object properties, available in the Object Properties section_

Each Object has a Bounds field that you can use to change what kind of Bounds Node is instantiated along with the selected object when created (if any, of course). Different bounds types also can have custom sizes - if a custom size isn't set or isn't available for the bounds type (like for Triangle Mesh bounds types), the bounds generally will "wrap" to fit the object. If the object is an empty (and so, has no dimensions to wrap), the bounds object won't be created.

Note that specifying the bounds type in this way simply creates an appropriate Bounds object and parents it to the object you have selected - actually checking for intersections and resolving collisions is still up to you to do in-game.

## Game object properties

Without the Blender add-on, properties as set up in the vanilla Custom Properties section of Blender are exported in GLTF files without issue. 

However, the flow to create and edit custom properties in Blender is a bit awkward, and it's not possible currently to copy custom properties across multiple objects. 

This being the case, the Tetra3D add-on steps in to help fill this role - it allows you to easily add, delete, copy, reorder, and tweak game properties.
