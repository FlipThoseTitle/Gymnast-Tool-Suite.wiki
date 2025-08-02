# Nekki's Implementation
Nekki has developed a unique approach to character modeling and animation, specifically tailored for their games like Vector and Shadow Fight 2. Instead of using common industry formats like .obj, .fbx, or skeleton-based rigs (armature bones), their system is built around a custom framework consisting of XML and binary files. This page explains the core concepts you need to understand in order to work with these files.

## Animation
To properly modify or create animations for Nekki games, we need to understand how Vector and Shadow Fight 2 utilizes its animation and how different they are from other games.
### Node System
Nekki uses a node-based animation system, where each node represents a single point in 3D space, essentially functioning as a vertex. These nodes correspond to body joints or a body part `(Ex. NShoulder_1, NStomach)` and are animated directly, without any skeleton. Instead of animating joints through a rig or armature, the animation system updates node positions frame by frame.

<img width="255" height="339" alt="image" src="https://github.com/user-attachments/assets/9a0c4137-4faa-42cd-9b78-33cc42347702" />

<img width="636" height="371" alt="image" src="https://github.com/user-attachments/assets/b986490e-9319-49c9-9ed2-0b658327cc54" />

<img width="636" height="329" alt="image" src="https://github.com/user-attachments/assets/3ba88960-a278-4d5b-a4e9-545e96de4a89" />

### Moves XML
Moves XML is a configuration file that controls how the character animation works in the game. This allows modders to create custom animation and set up other configuration.

### [Vector's Moves_New Documentation](https://docs.google.com/document/d/1ToSHlSKvf6xPlluZWWeMSdP6jfOug04L4grtO318YgI/edit?usp=sharing)

### Frame Rate and Interpolation
Animations stored in `.bin` file is fixed at a 20 FPS The animation is then interpolated to 60 FPS in-game. This means the animation must be animated at 20 FPS for the speed to be correct. Additionally, the moves file usually contains the attribute config called "MidFrames" that allows you to correct the animation playback. MidFrames defines the number of interpolation (or buffer) frames inserted between each keyframe of the animation from the .bin file.
The animations in the .bin file are usually animated at 20 FPS. Setting `MidFrames="2"` means that it will insert 2 interpolation frames between each original frame, making the animation appear smooth and play at its intended speed; roughly 60 FPS.
* For 20 FPS Bin; Use `MidFrames=”2”`
* For 30 FPS Bin; Use `MidFrames=”1”`
* For 60 FPS Bin, Use `MidFrames=”0”`

<img width="280" height="209" alt="image" src="https://github.com/user-attachments/assets/a5ca04c8-3173-4453-a6ed-c6d49d54d248" />

### Binary File
`.bin` files are binary data used to store frame-based animation data for vertices. Each file defines a sequence of frames, where each frame contains a number of 3D positions (nodes) that represent various points on the character’s body during that frame.

A `.bin` file starts with an integer indicating how many animation frames it contains. Each frame consists of:
- A header byte
- An integer representing how many 3D nodes (coordinate sets) exist in that frame
- A series of 3D vectors in {x, y, z} format — one for each node

Each 3D vector is stored as three consecutive 32-bit floats (12 bytes per node). The total number of nodes per frame may vary.

#### Decompilation into `.bindec`
When decompiled using Gymnast Tool Suite addon, a `.bin` file is transformed into a .bindec text file for easier inspection. The output format looks like this:
```csharp
Binary blocks count: 3
[2]{215.5238,-270.98767,8.279226}{219.54662,-269.18976,-8.65719}END
[2]{244.95244,-274.1817,8.585417}{249.96881,-273.00156,-8.122724}END
[2]{274.55316,-277.65775,8.659565}{280.60315,-276.83054,-7.740538}END
```
- `Binary blocks count:` indicates the total number of frames in the animation.
- Each line corresponds to a single frame.
- The number in square brackets `[n]` tells how many nodes are present in that frame.
- Each `{x, y, z}` entry is a node's 3D position.
- `END` marks the end of the frame's data.

**Note:**
- The number of nodes can differ between frames, but for consistent animations (e.g., character rigs), the count should generally remain constant. For example, Vector’s character uses 46 nodes per frame, and Shadow Fight 2's character uses 67 nodes per frame.

## Model
Models in Vector and Shadow Fight 2 are stored in a custom XML format rather than common 3D model formats like .obj or .fbx. Each model is composed of Nodes, Edges, and Figures.

### Nodes
Nodes define points in space which is essentially vertices, and are sometimes animated by the `.bin` file. There are two key types of nodes:
- **Node** - These are the regular nodes that exist in the scene and have fixed positions. They're used to define the base skeleton or mesh structure.
```xml
<NTop Type="Node" X="-20.5" Y="283.4" Z="7.3" />
<NHead Type="Node" X="-21.0" Y="261.5" Z="6.2" />
```

- **MacroNode** - Unlike standard nodes, MacroNodes do not have a fixed position. Instead, they calculate their position based on other nodes using ChildNode references and LCC values. This is often used to have node on the model `(Ex. caps, armor, clothing)` that move with the skeleton.
```xml
<Cap-MacroNode201 Type="MacroNode"
  NodesCount="3"
  ChildNode1="NTop" ChildNode2="NHeadS_1" ChildNode3="NHeadF"
  LCC1="0.2" LCC2="0.4" LCC3="0.4" />
```
This MacroNode blends its position between three other nodes, meaning it follows the movement of those nodes in real time. The more a ChildNode contributes to the LCC, the more influence it has over the MacroNode's final position.

### Edges
Edges are connections between nodes and are often used to simulate rigid links between parts of the model. They can also define constraints or collision geometry.
```xml
<WEAPON_STAFF-Edge14 Type="Edge" Node1="..." Node2="..." Length="..." Radius="4" />
```
Edges are optional and may not appear in all models.

### Figures
Figures define the visual appearance or physical form of the model. They can take the form of:
- **Triangles** - For mesh-like elements using nodes as vertices.
```xml
<Triangle-1 Type="Triangle" Node1="MacroNode202" Node2="NHeadS_1" Node3="MacroNode201" />
```
<img width="249" height="225" alt="image" src="https://github.com/user-attachments/assets/84f9010a-3bd1-4857-9fd0-7ef83c1955a0" />


- **Capsules** - For physical proxies or simplified collision shapes, often tied to edges.
```xml
<WEAPON_STAFF-Capsule_Edge14_1 Type="Capsule" Edge="WEAPON_STAFF-Edge14" Radius1="4" Radius2="4" />
```
<img width="112" height="143" alt="image" src="https://github.com/user-attachments/assets/d9966695-e10b-4050-9703-76f3f46cdc45" />

### Model Types
Generally, models fall into two categories:
1. Standalone Models
These models are standalone and self-contained. All nodes are defined within the same XML file, and no external references are required. Common for props like environmental objects. `(Ex. stool_3, ladder_8 in Vector)`
2. Gear Model
These are designed to attach to other models, typically a character skeleton. They mostly use `MacroNode` that reference external nodes from a skeleton.xml file, `(Ex. for attaching a helmet to a head, or a sword to a hand.)`

### Skeleton Reference
When a model contains ChildNode values like `NTop, NHeadS_1, etc.`, these are not defined in the model itself, but they are pointing to another file, typically `skeleton.xml`. These references allow the game to attach the model to the base character's skeleton. This referencing system is what allows things like gear and weapons to be created along with characters.

## MacroNodes and LCC
MacroNodes are a special type of node that derive their position dynamically based on other nodes they reference. These nodes are not independently positioned like regular `Node` types. Instead, they calculate their coordinates through barycentric coordinates, determined by:
- `NodesCount` - The number of referenced ChildNodes.
- `ChildNode1...4` - The names of the referenced nodes.
- `LCC1...4` - The weight of each child node's influence on the MacroNode’s final position.

MacroNodes are commonly used in gear, weapons, and other models meant to attach to external skeletons or objects (It can also be used in standalone model that references the node in itself). This allows the object to follow other parts of the model.

### How the calculation works
When rendering or interpreting the position of a MacroNode, its world coordinates are computed like this:
```lua
macro_X = child1.X * LCC1 + child2.X * LCC2 + child3.X * LCC3 + child4.X * LCC4
macro_Y = child1.Y * LCC1 + child2.Y * LCC2 + child3.Y * LCC3 + child4.Y * LCC4
macro_Z = child1.Z * LCC1 + child2.Z * LCC2 + child3.Z * LCC3 + child4.Z * LCC4
```
This formula changes slightly depending on `NodesCount`.

#### Coordinate Types
- 1 Node - `LCC1 = 1` (MacroNode copies position of that node)
- 2 Nodes - Acts as a point on a line between nodes
- 3 Nodes - Treated as a point on a triangle (2D barycentric)
- 4 Nodes - Acts within a tetrahedron (3D barycentric)

**Important Rule:**
LCC values typically sum up to 1.0. The value for LCC can also be negative, which mean the position is outside the triangle/tetrahedron.

#### Volume-Based Calculation Example
To compute LCC values programmatically for tetrahedrons:
```python
def tetrahedron_volume(p1, p2, p3, p4):
    u = p2 - p1
    v = p3 - p1
    w = p4 - p1
    return (u.x * (v.y * w.z - v.z * w.y) -
            u.y * (v.x * w.z - v.z * w.x) +
            u.z * (v.x * w.y - v.y * w.x)) / 6.0
```
```python
def calculate_lcc(macro_pos, p1, p2, p3, p4):
    V = tetrahedron_volume(p1, p2, p3, p4)
    if V == 0:
        return [0.25, 0.25, 0.25, 0.25]  # fallback
    return [
        tetrahedron_volume(macro_pos, p2, p3, p4) / V,
        tetrahedron_volume(p1, macro_pos, p3, p4) / V,
        tetrahedron_volume(p1, p2, macro_pos, p4) / V,
        tetrahedron_volume(p1, p2, p3, macro_pos) / V
    ]
```
**Example:**
```xml
<MacroNode33 Type="MacroNode" X="10" Y="50" Z="40" Mass="2.53"
  NodesCount="3"
  ChildNode1="Node7" ChildNode2="NPivot" ChildNode3="Node8"
  LCC1="0.5" LCC2="0.5" LCC3="0" />
```
- This node lies halfway between **Node7** and **NPivot**.
- `Node8` contributes nothing since `LCC3 = 0`.

<img width="685" height="506" alt="image" src="https://github.com/user-attachments/assets/fa045379-5ee6-4acf-bd37-e729cc1faff3" />
