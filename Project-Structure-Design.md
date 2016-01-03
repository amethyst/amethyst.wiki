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

## Optional Expansions

Adding more systems to your Amethyst game project will add more files/folders to the project's resources hierarchy.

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
  * your_finished_game{.exe, .bin} (Application executable)