For Amethyst to be reusable, game developers must have a standardized file structure that is clean, easy to iterate on, and easy to deploy. However, since modularity is also a goal, each resulting game binary and resource hierarchy is at least somewhat tailored to that specific game project. The cost of this is that there is no guarantee that the resource files from game A will run correctly with a binary from game B, or vice versa, even if both games are using Amethyst under the hood.

However, the game developer gains much more in terms of flexibility (the game project can grow organically and can be developed in the developer's personal style) and optimization (the finished game can shed any unused features or data it doesn't need). Though the engine is meant to be both data-oriented and data-driven, the user should always have the option to abandon that approach and tinker with the code directly, if they so desire. Therefore, the Amethyst project structure must have a base, minimal hierarchy that is consistent across all projects while ensuring the freedom to add first- or third-party expansions.

> Note: The creation, iteration, and deployment of Amethyst game projects can be done easily with the [CLI tool][ct].

[ct]: https://github.com/ebkalderon/amethyst/wiki/CLI-Tool-Design

## Minimal Project Hierarchy

The most basic Amethyst project should look like this:

* **your_game**
  * **src**
    * main.rs (Generic game application, may be extended if and as you wish)
  * **resources**
    * **entities** (Your in-game entities, each defined as a YAML file)
    * **prefabs** (Extendable entity templates or "prefabs", each defined as a YAML file)
    * config.yml (Engine configuration file)
    * input.yml (Input key bindings)
  * Cargo.toml (Cargo dependencies file)

## Optional System Expansions

Adding more engine systems (first- or third-party) to your Amethyst game project may add more files/folders to the project's resources hierarchy.

### Audio System

* **resources**
  * **music** (Long-running music soundtracks, encoded as *.ogg Vorbis files)
  * **sounds** (Your game audio clips, encoded as *.ogg Vorbis files)

### Rendering System

* **resources**
  * **materials** (Shaders and associated metadata)
  * **meshes** (Raw 3D mesh files)
  * **textures** (Raw image texture files)
  * renderer.yml (Render pipeline(s) configuration file)

### Scripting System

* **resources**
  * **scripts** (Game logic scripts written in Ruby, saved as *.rb files)

### UI System

* **resources**
  * **ui** (Your user interfaces written in HTML5/CSS3)

## Published Game Hierarchy

When publishing a finished game, the file structure must look like this:

* **your_published_game**
  * **save** (Game save files)
  * resources.zip (Compressed version of your resources hierarchy)
  * libamethyst_* (Dynamically-linked Amethyst systems, as *.dll/.so/.dylib)
  * your_finished_game (Application executable, as *.exe/.bin)