This project tries its best to follow *semantic versioning* in its releases. To read more about it, see the [Semantic Versioning website][sv].

[sv]: http://semver.org/

## Goals

### Version 0.2.0 "Explosive Cleric"

* [x] Core Functionality
  * [x] Stabilize state management
* [ ] Renderer Refinement
  * [x] Frontend
    * [x] Scalable objects/lights to IR translation
  * [x] Intermediate Representation
    * [x] Move GPU state modeling from Backend to IR
  * [ ] Backend
    * [ ] Redesign GPU resource management

### Version 0.1.0 "Uncanny Snow"

* [x] Engine Barebones
  * [x] Basic state management
    * [x] State trait
    * [x] StateMachine skeleton
  * [x] Initial state
  * [x] Create game loop
    * [x] Stopwatch
    * [x] Working update() and fixed_update()
* [x] Renderer Barebones
  * [x] Frontend skeleton
    * [x] Base submission format
  * [x] Intermediate Representation
    * [x] Command/CommandBuffer
    * [x] CommandEncoder
      * [x] CommandBuffer building
    * [x] CommandQueue
      * [x] Sorting of queued CommandBuffers
  * [x] Backend API
    * [x] Traits
    * [x] GPU types (enums, handles, etc.)
    * [x] GPU state modeling

---

### Future

* [ ] Core Functionality
  * [ ] Resource loading and streaming
  * [ ] Configuration file parsing
* [ ] Modules
  * [ ] Basic module API
  * [ ] Create Rendering module
* [ ] Renderer
  * [ ] Separate as independent package
  * [ ] Frontend
    * [ ] RenderPipeline structure
    * [ ] RenderPipeline parsing
      * [ ] GPU resource initialization
      * [ ] Uniform support
    * [ ] Submission format
      * [ ] Lights
      * [ ] Objects
    * [ ] Integrate multithreading
  * [ ] Intermediate Representation
    * [ ] CommandEncoder
      * [ ] Sort key generation
    * [ ] CommandQueue
      * [ ] Integrate multithreading