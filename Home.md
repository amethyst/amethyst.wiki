Welcome to the Amethyst wiki! This wiki is still being built, so some things may be missing or incomplete. If you have any questions, please [ask them on Gitter][gi].

[gi]: https://gitter.im/amethyst/general

The current release series is 0.X.Y "Explosive Cleric".

### Basics

* Game developers should read the [Amethyst Book][bk].
* A crate-level API reference can be found [here][ap].
* A glossary of common terms can be found [here][gl].

[bk]: https://www.amethyst.rs/book/
[ap]: https://www.amethyst.rs/doc/develop/amethyst/
[gl]: https://github.com/amethyst/amethyst/wiki/Definitions

### Package List

* [amethyst][am] - The game engine itself
  * [amethyst_config][ac] - Macros for easily initializing structs from YAML files
  * [amethyst_ecs][ae] - Parallel entity-component-system (ECS) framework based on [specs][sp]
  * [amethyst_renderer][ar] - Parallel renderer powered by [GFX][gf]
* [amethyst_tools][at] - Command-line tools to help manage game projects

[am]: https://crates.io/crates/amethyst/
[ac]: https://crates.io/crates/amethyst_config/
[ae]: https://crates.io/crates/amethyst_ecs/
[ar]: https://crates.io/crates/amethyst_renderer/
[at]: https://crates.io/crates/amethyst_tools/
[gf]: https://github.com/gfx-rs/gfx
[sp]: https://github.com/slide-rs/specs

### Design Documents

These pages describe the overall design for Amethyst going forward. Anyone willing to contribute to these documents **must** read all the links in the ["Design Inspiration" section of the Contribution Guidelines][di].

[di]: https://github.com/amethyst/amethyst/blob/master/CONTRIBUTING.md#useful-resources

Amethyst's overall design is very much in a nebulous state right now, but you can peek at the details if you're interested in what it could become.

* Engine
  * [Game State Machine][gs]
  * [ECS Design][ed]
    * [Design Crossroads][ed2]
    * [Entities and Components][ec]
    * [Processors][pr]
  * [Event Handling][eh]
  * [Project Structure][ps]
    * [Configuration][cf]
    * [Extensions ("shards")][sh]
* [Renderer][rd]
* Tooling
  * [CLI][ct]

[gs]: https://github.com/amethyst/amethyst/wiki/Game-State-Machine-Design
[ed]: https://github.com/amethyst/amethyst/wiki/ECS-Design
[ed2]: https://github.com/amethyst/amethyst/wiki/ECS-Design-Crossroads
[ec]: https://github.com/amethyst/amethyst/wiki/Entity-and-Component-Design
[pr]: https://github.com/amethyst/amethyst/wiki/Processor-Design
[ps]: https://github.com/amethyst/amethyst/wiki/Project-Structure-Design
[eh]: https://github.com/amethyst/amethyst/wiki/Event-Handling-Design
[cf]: https://github.com/amethyst/amethyst/wiki/Configuration-Design
[sh]: https://github.com/amethyst/amethyst/wiki/Extensions-Design
[rd]: https://github.com/amethyst/amethyst/wiki/Renderer-Design
[ct]: https://github.com/amethyst/amethyst/wiki/CLI-Tool-Design

### Development

* [Codenames][cn]
* [Releases][re]
* [Roadmap][rm]
* [Workflow][wf]

[cn]: https://github.com/amethyst/amethyst/wiki/Codenames
[re]: https://github.com/amethyst/amethyst/wiki/Releases
[rm]: https://github.com/amethyst/amethyst/wiki/Roadmap
[wf]: https://github.com/amethyst/amethyst/wiki/Development-Workflow

### Community

* [Other Game Engines in Rust][oe]

[oe]: https://github.com/amethyst/amethyst/wiki/Other-Game-Engines-in-Rust