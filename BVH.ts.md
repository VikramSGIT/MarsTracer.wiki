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

<p align="center"><img src="https://github.com/VikramSGIT/MarsTracer/assets/49726816/c2fa10dc-4370-4f39-90e7-8d50939ef4fa" alt="The first rectangle has the numbers 6, 2, 5, 3, and 9. A green arrow points to the 6 and a yellow arrow points to the 9. The text "9 + 2 by 2 equals 5.5" is written to the right of the rectangle. Below this text, there are two arrows, one green and one yellow. The green arrow has a hyphen and the letter "i" next to it, and the yellow arrow has a hyphen and the letter "j" next to it. To the left of the first rectangle, the text "6 > 5.5" is written. The second rectangle has the numbers 9, 2, 5, 3, and 6. A green arrow points to the 9 and a yellow arrow points to the 3. To the left of the second rectangle, the text "9 > 5.5" is written. The third rectangle has the numbers 3, 2, 5, 9, and 6. A green arrow points to the 3 and a yellow arrow points to the 5. To the left of the third rectangle, the text "3 < 5.5" is written. The fourth rectangle has the numbers 3, 2, 5, 9, and 6. A green arrow points to the 2 and a yellow arrow points to the 5. To the left of the fourth rectangle, the text "2 < 5.5" is written. The fifth rectangle has the numbers 3, 2, 5, 9, and 6. A yellow arrow points to the 5 and a green arrow points to the yellow arrow. To the left of the fifth rectangle, the text "end" is written." ></p>
<p align="center">Fig1: Explains modified quick sort algorithm</p>