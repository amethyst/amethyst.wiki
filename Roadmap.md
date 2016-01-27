Amethyst follows semantic versioning as best it can. For those unfamiliar with this strategy, see [this page][sv]. Since this project is only in its 0.X.Y series, the overall API cannot be considered stable. Expect some breakage when upgrading from version to version.

[sv]: http://semver.org/

> Note: The 0.1.X releases are kind of botched from a semantic versioning perspective. After 0.2.0, Amethyst will adhere more strictly to the standard. Code names will be attached to each major version, not minor.

## Goals

### Version 0.X.Y "Explosive Cleric"

* [x] Repository Changes
  * [x] Separation of engine into separate crates and sub-crates
  * [x] Consolidation of engine crates into one Git repository, tools into another
* [x] Core Functionality
  * [x] Stabilize state management
    * [ ] State snapshot/restore/playback
  * [ ] Implement thread-safe ECS framework
    * [x] Entity management
    * [x] Component management
    * [ ] World
      * [ ] Encapsulation of entities and components
      * [ ] Snapshot/restore
    * [ ] Systems (aka Processors)
      * [ ] API stabilization
      * [ ] Parallel reading of World
      * [ ] Priority designation
      * [ ] Deferred submission of World updates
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