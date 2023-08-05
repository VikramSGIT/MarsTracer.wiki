# Class Mesh

A class that handles mesh data.

## constructor()

| Param | Description |
|-------|-------------|
| `Float32Array` | Contains all the `VertexData`. |
| `Material` | Material information. |
| `number` | Triangle Count. |
| `name` (optional) | Contains name for the mesh. |

## Init()

Initialises transform matrix of the mesh. Usually called by renderer.

# Class MeshArray

Very similar to array<Mesh> but with extra functionalities like, querying the i-th Triangle in the mesh array. Very handy while Build BVH.

# async OBJLoader()

| Param | Description |
|-------|-------------|
|`string`| The URL of the Object file |

* Fetch the file as text.
* Runs several regex expression over the each line and filters vertex data, texture coordinates and faces. Then arranges the data into an `Float32ArrayBuffer` in to format of *XYXTxTy*.
* Then exports it as a `Mesh`.
