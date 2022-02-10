Nodes are the basic building block of the Scene in Tetra3D. Nodes can serve a spatial purpose (as children inherit their parents' transforms) and a hierarchical purpose (informing which nodes are nearby or not hierarchically). In this way, Tetra3d's node system is similar to how [Godot](godotengine.org) does its node-based scenegraph. Internally, `tetra3d.INode` is an interface that defines functions Nodes need to have (position, scaling, rotation, parenting, etc), while actual node objects implement this interface.

There are, currently, four kinds of Nodes in Tetra3D.

1. Model, which is an individual, visual instance of a Mesh. This places a 3D model in the scene at a specific location.
2. Camera, which is how the scene is viewed. They aren't visible in the game world (understandably), and do not _need_ to be in the scene graph to be used (since its presence in the graph wouldn't influence what it could see, unless it is itself a parent of a Node. Assuming the GLTF file has Cameras in a scene, Cameras will be imported from GLTF files with the backing texture size specified in the passed `GLTFLoadOptions` struct.
3. BoundingObjects, which is a category of Node designed for collision / intersection testing. There are four BoundingObject Nodes: `BoundingAABB`, `BoundingSphere`, `BoundingCapsule`, and `BoundingTriangles`.
4. Node, which is essentially an empty node object, and is the "base" implementation of Nodes. The other node implementations all embed `Node`, so they all have the same fundamental functions. An empty in a GLTF file, when imported, becomes a Node.

Every Scene has a `Root` node, which is the starting point. To see a Model, or to be able to tell that a Node exists within the Scene, you'll need to add it to the Scene's Root node (or one of its children) using the `AddChildren()` function: 

```go
scene.Root.AddChildren(player)
``` 
To remove it from the scene, you can use the root node's `RemoveChildren()` function: 
```go
scene.Root.RemoveChildren(player)
```

You can also use a Node's `Unparent()` function for the same result. If retrieving a Node returns an object that implements the generic INode interface, you can cast it to something more specific as necessary.

```go
player := scene.Root.Get("level1/player") // Just an INode
playerModel := player.(*Model)            // A Model, specifically
```

## Finding a Node

To easily find a node, you have access to a few functions - `Node.Get()`, `Node.FindByName()`, and `Node.FindByTags()`. These three functions allow you to find a Node using its path, its name, or by getting any node that has the tags specified, respectively.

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

A Tags object is essentially a map of string keys to `interface{}` values. Each Node has a Tags object, allowing you to easily get Nodes by these tags. For example, if you were to make a bomb that explodes and destroys objects around it, you could assign a `damageable` tag (with whatever value you wanted) to all Nodes that are damageable, and then get all nodes in the Scene with the tag:

```go
damageable := scene.Root.FindByTags("damageable") // Returns []INode
```

### Types

Each Node has a Type() function, which returns the Node's NodeType. A NodeType is just a string, but it represents the Node's type and can be used to determine if a Node "extends" another node type. As an example, you can determine if a node is a point light:

```go
isPoint := point.Type().Is(tetra3d.NodeTypePointLight)
```

`Is()` returns true if the type is more generic, but not if it's more specific or of a different type:

```go
pType := scene.Root.Get("PointLight").Type() // Let's assume "PointLight" is a point light node

fmt.Println(pType.Is(tetra3d.NodeTypePointLight))       // prints "true" - a Point Light is a Point Light (of course)

fmt.Println(pType.Is(tetra3d.NodeTypeLight))            // prints "true" - a Point Light is a kind of light

fmt.Println(pType.Is(tetra3d.NodeTypeNode))             // prints "true" - a Point Light is a kind of node

fmt.Println(pType.Is(tetra3d.NodeTypeDirectionalLight)) // prints "false" - a Point Light is NOT a Directional Light
```

You can use the type to search for Nodes as well.

```go
lights := scene.Root.FindByType(tetra3d.NodeTypeLight) // Returns a []INode, all of which should be any kind of lights
```

The type hierarchy is as follows:

```
NodeTypeNode
     |
     |--- NodeTypeModel
     |
     |--- NodeTypeCamera
     |
     |--- NodeTypeBounding
     |         |
     |         |--- NodeTypeBoundingAABB
     |         |
     |         |--- NodeTypeBoundingCapsule
     |         |
     |         |--- NodeTypeBoundingTriangles
     |         |
     |         |--- NodeTypeBoundingSphere
     |
     |--- NodeTypeLight
     |         |
     |         |--- NodeTypeAmbientLight
     |         |
     |         |--- NodeTypePointLight
     |         |
     |         |--- NodeTypeDirectionalLight
```