# Renderer Class
Contains all essentials for rendering the scene onto canvas.
## Constructor
|Params:| Description |
|-----------|-------------|
|`HTMLCanvasElement`| The element onto which graphics is drawn |
|`DrawEndCallbackFunction`| Called when the renderer is done drawing. | 

## async InitDevices()
Acquires device, initialises context, sets up context format.

## InitAssests()
Initialises:
1. `cur_color_buffer`: Contains the write only texture storage, where raytraced result is written. 
2. `prev_color_buffer`: Previous texture buffer, which can be referenced and updates current buffer accordingly.
3. `texureSampler`: Sampler for the `cur_color_buffer`.
4. `sceneUniforms`: Scene Uniforms (Camera, BVH status, Random Seed and Sample counter).
5. `vertexBuffer`: Vertex Buffer with (XYZ of triangle with 16bytes padding).
6. `nodeBuffer`: BVH nodes.
7. `meshIndexBuffer`: Index map for BVH.
8. `cubeMapTexture`: Loads CudeMap Texture, sets up its `cubeMapTextureView` and `cubeMapSampler`.

## InitPipeline()
### 1. Creating Compute Bind Group:

| Binding | Description |
|---------|-------------|
| 0 | `cur_color_buffer` |
| 1 | `prev_color_buffer`|
| 2 | `sceneUniforms`|
| 3 | `vertexBuffer` |
| 4 | `nodeBuffer` |
| 5 | `meshIndexBuffer` |
| 6 | `cubeMapTextureView` |
| 7 | `cubeMapSampler` |

### 2. Creating Compute Pipeline:

*raytracing_kernel.wgsl* is passed as module and main it set as entry point.

### 3. Creating Render Bind Group:

| Binding | Description |
|---------|-------------|
| 1 | `textureSampler` |
| 2 | View for `cur_color_buffer`|

### 4. Creating Rendering Pipeline:

*render_kernel.wgsl* is passes as module and `vs_main` and `fs_main` are set as respective entry point for vertex and fragment shaders.

## async Draw()

*Note: Draw calls are maintained asynchronous.*
* `sceneUniforms` are passed
* Command Encoder is initialised
* Compute Pipeline is dispatched with a workgroup size of `canvas.width`x`cavas.height`.
* Render Pipeline is dispatched with canvas View as RenderTarget.
* Command Encoder is submitted to gpu queue to be processed.
* After the Computing and Drawing is done `DrawEndCallbackFunction` is called.