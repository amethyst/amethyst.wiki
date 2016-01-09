## Goals

### Version 0.2.0 "Explosive Cleric"

* [ ] Core Functionality
  * [ ] Implement Game structure
  * [ ] Stabilize state management
* [ ] Renderer
  * [ ] Frontend
    * [ ] Submission format
      * [x] Scalable SF to IR translation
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