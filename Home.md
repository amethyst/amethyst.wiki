Welcome to the Amethyst wiki! This wiki is still being built, so some things may be missing or incomplete. If you have any questions, please [ask them on Gitter][gi].

[gi]: https://gitter.im/ebkalderon/amethyst

### Basics

* Game developers should read the [Amethyst Book][ab].
* A crate-level API reference can be found [here][ar].

[ab]: http://ebkalderon.github.io/amethyst/
[ar]: http://ebkalderon.github.io/amethyst/doc/amethyst/

### Package List

* [amethyst][am] - The game engine code itself
* [amethyst_cli][ac] - Command-line tool for managing Amethyst projects
* [amethyst_opengl][ao] - Proof-of-concept OpenGL renderer backend

[am]: https://crates.io/crates/amethyst/
[ac]: https://crates.io/crates/amethyst_cli/
[ao]: https://github.com/ebkalderon/amethyst_opengl

### Design Documents

These pages describe the overall design for Amethyst going forward. Anyone willing to contribute to these documents **must** read all the links in the ["Design Inspiration" section of the Contribution Guidelines][di].

[di]: https://github.com/ebkalderon/amethyst/blob/master/CONTRIBUTING.md#useful-resources

Amethyst's overall design is very much in a nebulous state right now, but you can peek at the details if you're interested in what it could become.

* Engine
  * [Game State Machine][gs]
  * Entities/Components 
  * [Systems][sy]
    * [Configuration][cf]
  * [Project Structure][ps]
* [Renderer][re]
* Tooling
  * [CLI][ct]

[gs]: https://github.com/ebkalderon/amethyst/wiki/Game-State-Machine-Design
[sy]: https://github.com/ebkalderon/amethyst/wiki/Systems-Design
[cf]: https://github.com/ebkalderon/amethyst/wiki/Configuration-Design
[ps]: https://github.com/ebkalderon/amethyst/wiki/Project-Structure-Design
[re]: https://github.com/ebkalderon/amethyst/wiki/Renderer-Design
[ct]: https://github.com/ebkalderon/amethyst/wiki/CLI-Tool-Design

### Development

* [Roadmap][rm]
* Open Issues
  * [Amethyst Tracker][ie]
  * [Amethyst-CLI Tracker][ic]

[rm]: https://github.com/ebkalderon/amethyst/wiki/Roadmap
[ie]: https://github.com/ebkalderon/amethyst/issues
[ic]: https://github.com/ebkalderon/amethyst_cli/issues