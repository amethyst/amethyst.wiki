> Note: The parallel renderer design is experiencing heavy churn. See [engine issue #19](https://github.com/amethyst/amethyst/issues/19) for the current status.

Central to a visually impressive game is a powerful renderer. The document below
describes the design decisions behind the rendering engine developed for
Amethyst.

## Goals

* Develop a portable real-time 3D renderer with support for multiple backends.
  * Priority: Vulkan 1.0+, OpenGL 4.3+
  * Others are nice to have.
* Design a simple and high-level submission format. Clients should never
  directly alter low-level GPU state in code.
  * Frames, objects, and lights.
* Embrace data-driven design from the start.
  * No rendering approach built in, users load it in as a data structure.
  * Objects, lights, and render paths should be easy to serialize and
    de-serialize.
* Internal abstractions should take inspiration from modern graphics API design
  patterns. Next-gen ready, backwards compatible with legacy stateful APIs like
  OpenGL.
  * Static state objects created once on startup and cached (i.e. pipelines).
  * Dynamic state objects updated per-frame (i.e. blend, depth-stencil,
    rasterizer, viewport).
  * [Stateless draw calls][st].
  * Multithreading used judiciously throughout to maximize performance.
* Make this renderer usable outside of the Amethyst engine itself.

[st]: http://blog.molecular-matters.com/2014/11/06/stateless-layered-multi-threaded-rendering-part-1/

## Non-Goals

* Provide a game loop or event/message pump.
  * Argument: Should be responsibility of the game engine or client application.
    Renderer code should be reusable and easy to integrate into a variety of
    third-party application frameworks.
* Implement a scene graph or "game world" data structure.
  * Argument: Separation of concerns. The renderer should only know how to draw
    a set of objects on screen, and it should not force a particular scene model
    on its users. Whether one prefers use a traditional class hierarchy over an
    entity-component-system model, or vice versa, should not matter.
* Implement a default spatial data structure, e.g. an octree or BSP.
  * Argument: Scene culling methods all have different performance requirements.
    The user should decide what spatial data structure is most suitable for
    their needs.
* Implement or provide a default serialization file format parser, e.g. XML,
  JSON, or YAML.
  * Argument: The user can choose to represent their render path in a manner
    most suitable to their application, whether that be in an external file or
    hard-coded in Rust.

## Design

The preliminary design loosely resembles the approach used by [Bitsquid][bs] (now
Autodesk Stingray), the [Oxide Engine][oe], and [id Tech 4][it]. There are two
main parts:

[bs]: http://bitsquid.blogspot.com/2009/10/parallel-rendering.html
[oe]: http://www.gdcvault.com/play/1020706/Nitrous-Mantle-Combining-Efficient-Engine
[it]: http://fabiensanglard.net/doom3/renderer.php

1. Frontend
   * Loads a `Pipeline` structure upon initialization. It contains:
     * Render target descriptions (i.e. debug name, format, attachments).
     * Discrete rendering stages, such as "use target", "apply post-effect", or "draw fullscreen quad".
   * Accepts a `Frame` structure at every tick of the game loop. It contains:
     * A description of each object and which layer it belongs to:
       * Lights
       * Meshes
       * Particle emitters
       * etc.
     * Some per-frame data, namely uniform values.
   * Using fork-join data parallelism, converts the contents of the given `Frame` into a set of [GFX command buffers](http://gfx-rs.github.io/gfx/gfx_device_gl/command/struct.CommandBuffer.html).
     * Each buffer contains the instructions necessary to process a single layer's worth of data, and is paired with its corresponding layer ID like this: `(Layer, CommandBuffer<Resources>)`
   * Submits this data to the backend.
2. Backend
   * Manages GPU resources and hands out handles to the user.
   * Consumes a batch of layer-tagged command buffers and executes them in the correct order.

## Current Diagrams

### Draft 2
Remove IR entirely, will perform tool slaving [at the state-machine/ECS level][ts]. Add streamed resource queue.
![Draft 2](https://raw.githubusercontent.com/amethyst/amethyst/master/book/images/design/renderer_2.png)

[ts]: https://github.com/amethyst/amethyst/issues/19#issuecomment-186502661

## Older Diagrams

### Draft 0
Rough high-level pipeline design.
![Draft 0](https://raw.githubusercontent.com/amethyst/amethyst/master/book/images/design/renderer_0.png)

### Draft 1
Tweak IR design, describe renderer pipeline stages, add parallelism and network-transparent tool slaving.
![Draft 1](https://raw.githubusercontent.com/amethyst/amethyst/master/book/images/design/renderer_1.png)

### Draft 1.5
Describe meanings of arrows in diagram.
![Draft 1.5](https://raw.githubusercontent.com/amethyst/amethyst/master/book/images/design/renderer_1.5.png)