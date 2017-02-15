Modular programming is a software design technique that emphasizes a clear [separation of concerns][se] between *modules*, independent and interchangeable units of code that [do one thing and do it well][do]. Modules often form a [directed acyclic graph][di] of dependencies; cyclical dependencies between two modules are a sign that the two modules should either (a) be merged into a single module, or (b) changed so that only one module depends on the other.

[se]: https://en.wikipedia.org/wiki/Separation_of_concerns
[do]: https://en.wikipedia.org/wiki/Unix_philosophy#Do_One_Thing_and_Do_It_Well
[di]: https://en.wikipedia.org/wiki/Directed_acyclic_graph

> To clarify, when we refer to modules and modularity, we aren't talking necessarily about Rust modules and crates or Amethyst-specific modules. Instead, we are discussing modules as an abstract concept or design goal that we want to fulfill.

Such flexibility is definitely desirable in a game engine, but being *too* flexible can doom an engine from the very get-go. We definitely want to avoid the fragmentation endemic to [Piston][ps] where the user has to assemble a collection of disparate pieces to make a game. Modularity will be approached from a different angle: Amethyst is presented to the user as a cohesive whole, but its parts can be used independently of the top-level `amethyst` crate if users desire more flexibility and prefer instead to "roll their own" engine.

[ps]: http://www.piston.rs/

## Goals

* Develop a cohesive and well-defined engine architecture.
  * Engine is provided at the top-level `amethyst` crate.
* Extract subsystems into separate child crates as needed.
  * Names should follow the convention `amethyst_renderer`, `amethyst_project`, etc.
  * `amethyst` crate will depend on all child crates with `optional = true`.
  * Child crates must *not* depend on the `amethyst` crate in any way.
* Permit the stripping of unused functionality from the engine in the form of *shards*.
  * A shard is a combination of the following:
    1. First and third-party Cargo dependencies.
    2. Additions to the `resource/` directory, e.g. config files, extra folders, default assets, etc. See the relevant section in the [configuration design page][cf] for details.
    3. Optionally includes at least one `specs::System` and related components or world resources.
  * Edit the [features][ft] in the top-level `Cargo.toml` to toggle shards on or off at compile-time.
  * **Unanswered questions**
    1. Can this be automated through a Cargo subcommand provided in `amethyst_tools`?
    2. Should we support the creation of third-party shards or should we KISS? We don't want too much modularity, remember.
    3. If we do support third-party shards, could they be distributed as *.zip archives or perhaps stored in GitHub repositories and include scripts for `amethyst_tools` to process?

[cf]: https://github.com/amethyst/amethyst/wiki/Configuration-Design#optional-processor-expansions
[ft]: http://doc.crates.io/manifest.html#the-features-section

## Non-Goals

* TODO

## Tentative Design

There should be two forms of modularity available to users in Amethyst:

1. Customizing the `amethyst` crate to a limited extent by turning features off or on ("shards").
2. Ignoring the `amethyst` crate entirely and rolling your own engine, mixing and matching whatever sub-crates the user wants.

### 1. Modularity through shards

Implemented? | Shard name         | Depends on | First party crates needed                               | Required? | Enabled by default?
-------------|--------------------|------------|---------------------------------------------------------|-----------|--------------------
:x:          | `assets`           |            | `amethyst`                                              | No        | Yes
:x:          | `audio`            |            | `amethyst`                                              | No        | Yes
:x:          | `physics`          |            | `amethyst`                                              | No        | Yes
:x:          | `project` ([#152]) | `assets`   | `amethyst`, `amethyst_project` (?)                      | No        | Yes
:x:          | `rendering`        | `project`  | `amethyst`, `amethyst_project` (?), `amethyst_renderer` | No (?)    | Yes

[#152]: https://github.com/amethyst/amethyst/pull/152

Please note that shard dependencies are *not* equivalent to crate dependencies! Please do not get them confused. Below is an incomplete crate dependency graph in table form for comparison:

Crate name          | Required dependencies | Optional dependencies
--------------------|-----------------------|--------------------------------------------
`amethyst`          | `specs`               | `amethyst_project` (?), `amethyst_renderer`
`amethyst_project`  | `yaml_rust`           |
`amethyst_renderer` | `gfx`                 | `gfx_device_dx11`, `gfx_device_gl`, etc.

### 2. Modularity through using separate crates

When designing modular software, one should keep these two rules of thumb in mind to avoid cyclical dependencies:

1. Crates on the top should always depend on the crates on the bottom, never the reverse. *No exceptions!*
2. If a cyclical dependency does appear, either merge the two modules into one or modify them both so the cycle is broken.

#### Cargo workspace

* **amethyst**
  * **amethyst_project**
    * **examples**
    * **src**
    * Cargo.toml
  * **amethyst_renderer**
    * **examples**
    * **src**
    * Cargo.toml
  * **book**
  * **examples**
  * **src**
  * Cargo.toml
  * CONTRIBUTING.md
  * README.md

#### Visual representation
```
                 +----------+
                 | amethyst |
                 +----+-----+
                      |
           +----------+----------+
           |                     |
           V                     V
 +---------+--------+  +---------+---------+
 | amethyst_project |  | amethyst_renderer |
 +------------------+  +-------------------+
```