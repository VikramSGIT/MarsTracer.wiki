# Class Node
A mapped class to AABB NodeArray. It contains:
1. `minCorner`: Most minimum corner.
2. `maxCorner`: Most Maximum corner.
3. `leftChild`: Next node in the list.
4. `TriangleCount`: Number of Triangles in the Contained in AABB if .

# Class BVH

A class which handles creation and handling of Bounding Hierarchy Volume.

## Public Variables:

1. `storage`: Storage for BVH.
2. `meshIndices`: A lookup map from BVH to mesh Array.
3. `nodesUsed`: Tracks the number of nodes filled inside BVH.

## BuildBVH(`<MeshArray>`)

| Param | Description |
|-------|-------------|
| `MeshArray` | A custom class similar to array but with only Meshes |

* Initialises empty `storage` and `meshIndices` if `MeshArray` is empty or initialise the `meshIndices` to same as mesh index on `MeshArray` and empty `storage` of size 2x(Mesh Count inside MeshArray) - 1.
* Initialises root node and call `UpdateBounds` and `Subdivide` function.

## updateBounds(`<number>`)

| Param | Description |
|-------|-------------|
| `number` | The index of the node that needs boundary update |

A simple algorithm which identifies the smallest and largest corner which can contain the meshes inside them. Then update those values to the `minCorner` and `maxCorner` respectively of the node mention at the parameter.

## subdivide(`<number>`)

| Param | Description |
|-------|-------------|
| `number` | The index of node where it need to be subdivided. |

Implements modified quick sort algorithm. The calls `UpdateBound` function on subdivided parts. And further continues subdivision.