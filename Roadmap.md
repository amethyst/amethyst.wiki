## Goals

### Version 0.2.0 "Explosive Cleric"

* [ ] Core Functionality
  * [ ] Implement Game structure
  * [ ] Stabilize state management
* [ ] Renderer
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
    * [ ] Submission format to IR translation
    * [ ] RenderPipeline structure
    * [ ] RenderPipeline parsing
      * [ ] GPU resource initialization
    * [ ] Integrate multithreading
  * [x] Intermediate Representation
    * [x] Command/CommandBuffer
    * [ ] CommandEncoder
      * [x] CommandBuffer building
      * [ ] Sort key generation
    * [ ] CommandQueue
      * [x] Sorting of queued CommandBuffers
      * [ ] Integrate multithreading
  * [x] Backend API
    * [x] Traits
    * [x] GPU types (enums, handles, etc.)
    * [x] GPU state modeling
    * [ ] GPU resource creation/destruction/caching