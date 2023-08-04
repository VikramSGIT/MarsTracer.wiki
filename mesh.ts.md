# Class Mesh

A class that handles mesh data.

## constructor()

| Param | Description |
|-------|-------------|
| `Float32Array` | Contains all the `VertexData`. |
| `Material` | Material information. |
| `name` (optional) | Contains name for the mesh. |

## Init()

Initialises transform matrix of the mesh. Usually called by renderer.

# Class MeshArray

Very similar to array<Mesh> but with extra functionalities like, querying the i-th Triangle in the mesh array. Very handy while Build BVH.