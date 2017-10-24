Welcome to the Amethyst wiki! This wiki is still being built, so some things may be missing or incomplete. If you have any questions, please [ask them on Gitter][gi].

[gi]: https://gitter.im/amethyst/general

The current release series is 0.X.Y "Explosive Cleric".

### Basics

* Game developers should read the [Amethyst Book][bk].
* A crate-level API reference can be found [here][ap].
* A glossary of common terms can be found [here][gl].

[bk]: https://www.amethyst.rs/book/master/html/index.html
[ap]: https://www.amethyst.rs/doc/master/doc/amethyst/index.html
[gl]: https://github.com/amethyst/amethyst/wiki/Definitions

### Package List

* [amethyst][am] - The game engine itself
  * [amethyst_core][ac] - Core types used by various amethyst crates
  * [amethyst_assets][aa] - Asynchronous asset management framework
  * [amethyst_config][ac2] - Macros for declaring and loading configuration files
  * [amethyst_input][ai] - Winit compatible input state manager.
  * [amethyst_renderer][ar] - Parallel renderer powered by [gfx][gf]
  * [amethyst_audio][aa2] - Audio support for Amethyst
  * [amethyst_gltf][ag] - GLTF asset loading
  * [amethyst_utils][au] - General purpose Amethyst utils
* [amethyst_tools][at] - Command-line tools to help manage game projects

[am]: https://crates.io/crates/amethyst/
[ac]: https://crates.io/crates/amethyst_core/
[aa]: https://crates.io/crates/amethyst_assets/
[ac2]: https://crates.io/crates/amethyst_config/
[ai]: https://crates.io/crates/amethyst_input/
[ar]: https://crates.io/crates/amethyst_renderer/
[aa2]: https://crates.io/crates/amethyst_audio/
[ag]: https://crates.io/crates/amethyst_gltf/
[au]: https://crates.io/crates/amethyst_utils/
[at]: https://crates.io/crates/amethyst_tools/

### Design Documents

These pages describe the overall design for Amethyst going forward. Anyone willing to contribute to these documents **must** read all the links in the ["Design Inspiration" section of the Contribution Guidelines][di].

[di]: https://github.com/amethyst/amethyst/blob/master/CONTRIBUTING.md#useful-resources

Amethyst's overall design is very much in a nebulous state right now, but you can peek at the details if you're interested in what it could become.
The design documents must not necessarily reflect the final representation and are not always updated.

* Engine
  * [Game State Machine][gs]
  * [ECS Design][ed]
    * [Design Crossroads][ed2]
    * [Entities and Components][ec]
    * [Systems][sy]
  * [Event Handling][eh]
  * [[OUTDATED] Modularity][md]
  * [Project Structure][ps]
    * [[OUTDATED] Configuration][cf]
* [Renderer][rd]
* Tooling
  * [CLI][ct]

[gs]: https://github.com/amethyst/amethyst/wiki/Game-State-Machine-Design
[ed]: https://github.com/amethyst/amethyst/wiki/ECS-Design
[ed2]: https://github.com/amethyst/amethyst/wiki/ECS-Design-Crossroads
[ec]: https://github.com/amethyst/amethyst/wiki/Entity-and-Component-Design
[sy]: https://github.com/amethyst/amethyst/wiki/System-Design
[eh]: https://github.com/amethyst/amethyst/wiki/Event-Handling-Design
[md]: https://github.com/amethyst/amethyst/wiki/Modularity-Design
[ps]: https://github.com/amethyst/amethyst/wiki/Project-Structure-Design
[cf]: https://github.com/amethyst/amethyst/wiki/Configuration-Design
[rd]: https://github.com/amethyst/amethyst/wiki/Renderer-Design
[ct]: https://github.com/amethyst/amethyst/wiki/CLI-Tool-Design

### Development

* [Codenames][cn]
* [Releases][re]
* [Workflow][wf]

[cn]: https://github.com/amethyst/amethyst/wiki/Codenames
[re]: https://github.com/amethyst/amethyst/wiki/Releases
[wf]: https://github.com/amethyst/amethyst/wiki/Development-Workflow

### Community

* [Other Game Engines in Rust][oe]

[oe]: https://github.com/amethyst/amethyst/wiki/Other-Game-Engines-in-Rust