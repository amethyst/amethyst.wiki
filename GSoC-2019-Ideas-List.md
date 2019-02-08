If you have any questions about these ideas and the people you'll be working with, you can contact us through any of these channels:

- erlend-sh@amethyst-engine.org
- https://discord.gg/amethyst
- https://community.amethyst-engine.org

## WASM support

The necessary foundation for WebAssembly is quickly coming together:

- [Threads support in Chrome](https://developers.google.com/web/updates/2018/10/wasm-threads).
- [WASM support in gfx-rs](https://github.com/gfx-rs/gfx/pull/2554).
- The road to [WASM support in winit](https://github.com/tomaka/winit/issues/395) has been unblocked by the [completion of Events Loop 2.0](https://github.com/tomaka/winit/issues/459).
- [nphysics already supports WASM](https://www.nphysics.org/wasm_compatibility/) by means of `stdweb`.

Our initial goal is to render the simplest possible demo of Amethyst in a browser window. From there we will work our way up with increasing complexity. WASM is still a bit of a moving target in the Rust ecosystem, with projects like [stdweb](https://github.com/koute/stdweb/) and [wasm-bindgen](https://github.com/rustwasm/wasm-bindgen) coming gradually [closer to convergence](https://github.com/koute/stdweb/issues/318). Carefully evaluating the state of the ecosystem will be an important part of this project.

## Realtime Audio Processing

Currently, Amethyst provides a rudimentary audio API including simple sound playback and straightforward spatial sounds through the `amethyst_audio` crate. This crate accomplishes this currently through the `rodio` crate, which is a layer around the `cpal` crate for creating PCM streams out of mp3's, etc. The `cpal` crate, while providing API's for input and output PCM buffers, might be difficult to simply integrate into the loop used in Amethyst through `System`s and their `Dispatch`ers due to ownership, memory, and latency constraints, depending on the period with which a `System` is allowed to run. A possible solution to this may be perhaps buffering audio a frame ahead of time, although this may not be necessary, and the final solution may not even remotely fit this shape. The mentor and student must examine what requirements are necessary and, if time permits, write an implementation.

#### Goals

- Investigate API design space for ECS-accessible audio streams
  - Must be able to fit latency requirements necessary for realtime audio streams
  - Must be able to modify existing audio streams within `System`s or `System`-like interfaces, such as for audio effects
  - Must be able to programmatically create and write to audio streams, such as for synthesis

## Stats integration with Sentry

[Sentry](https://sentry.io/welcome/) is open source error-tracking software. They have a [Rust API](https://github.com/getsentry/sentry-rust). They also have an [example plugin for Unity3D](https://github.com/getsentry/sentry-unity). We would like to build something similar for Amethyst.

## Demo App

There are two parts to this project.

#### Part 1: Collection of demos

Make at least 2 different [tech demos](https://community.amethyst-engine.org/t/tech-demo-pre-planning/325?u=erlend_sh).

#### Part 2: Demo wizard

Make a simple Amethyst application that any user can download and execute on any desktop platform. This app would let you easily choose between different demos to run.

I also have a longer term play in mind for such a demo application. It could have two lists of: "Official demos" and "Community demos". In official we'd only put the stuff that we've blessed as a team. Community demos on the other hand would have a much lower threshold; basically, if it runs and demonstrates *some* Amethyst feature, it's accepted. This would be a great starter task for new contributors that requires very little onboarding and oversight.

## Gaiku Terrain Editor

https://github.com/norman784/gaiku

- Implement Octree (need research about DAG over SVO, but will most likely be an optimization for static terrains)
- Research how to use textures and still be compatible (or at least easy to integrate into game engines, amethyst, assets pipeline)
- Implement greedy meshing (for cube voxels) and TIN/RTIN (for other cases)

## CLI Improvements

If we could come up with some good tasks for our CLI and tooling that could be an excellent self-contained project.

https://github.com/amethyst/amethyst/wiki/CLI-Tool-Design#tentative-design-2

## AI Library

Something similar to https://github.com/libgdx/gdx-ai, supporting Steering Behaviors, Formation Motion, Pathfinding, Behavior Trees and Finite State Machines.

Prior art:

https://github.com/eaglgenes101/stackbt
https://github.com/f-loki/amethyst-boids
https://github.com/orhanbalci/rust-steering-behaviors