Nodes are the basic building block of the Scene in Tetra3D. Nodes can serve a spatial purpose (as children inherit their parents' transforms) and a hierarchical purpose (informing which nodes are nearby or not hierarchically). In this way, it's similar to how [Godot](godotengine.org) does its node-based scenegraph.

There are, currently, three kinds of Nodes in Tetra3D.

1. Models, which are individual, visual instances of Meshes.
2. Cameras, which are cameras that you can look through. They aren't visible in the game world (understandably).
3. NodeBases, which are essentially empties. Models and Cameras embed NodeBase, so they all have the same fundamental functions (positioning, scaling, rotation, parenting, etc).

Every Scene has a `Root` node, which is the starting point. To see a Model, or be able to tell a Node exists within the Scene, you'll need to add it to the Scene's Root node (or one of its children) using the `AddChildren()` function: 

```
scene.Root.AddChildren(player)
``` 
To remove it from the scene, you can use the root node's `RemoveChildren()` function: 
```
scene.Root.RemoveChildren(player)
```
If you retrieve a Node from one of the `Get` functions, it will be simply something that implements the generic Node interface. You can cast it to something more specific if you need to.

```
player := scene.Root.Get("level1/player").(*Model)
```

## Finding a Node

To easily find a Node, you have access to a few functions - `Node.Get()`, `Node.GetByName()`, and `Node.GetByTags()`. These three functions allow you to find a Node using its path, its name, or by getting any node that has the tags specified, respectively.

### Node Paths

A Node path is a string that identifies a Node's position in the scene hierarchy. Assuming you had a scene laid out as below:

```
+ Root
 \_ + Level1
     \_ + HouseA
     \_ + HouseB
         \_ Player
```

The Player's node path would be `Level1/HouseB/Player` (the Root node is omitted from the path). You can get a Node's path by calling `Node.Path()`, and can find a Node using a node path string by using `Node.Get(path)`. Note that `Node.Get(path)` is relative to the starting Node. So, for example, assuming you had a reference to the Player's node, `player.Get("Level1/HouseB/Player")` wouldn't work.

Node paths also can "go up one component" using the "relative parent notation", `..`. In the above example, if you were to want to get the `HouseA` node from the `Player` node, you could do so with `player.Get("../../HouseA")`.

### Tags

Tags are strings that one can assign to Nodes, allowing you to easily get Nodes by these tags. For example, if you were to make a bomb that explodes and destroys objects around it, you could assign `damageable` to all Nodes that are, well, damageable, and then get all nodes in the game world with the tag:

```
damageable := scene.Root.GetMultipleByTags("damageable") // Returns []Node
```