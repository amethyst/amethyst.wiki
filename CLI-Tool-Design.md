The development of an Amethyst project can be further automated by installing a crate called `amethyst_tools`. In it, a command-line tool simply called `amethyst` will be provided, which lets you create, edit, and publish game projects. This tool acts as a special frontend of sorts for Rust's Cargo package manager, creating the [resources structure][rs] and adding/removing Cargo dependencies for you.

See the living implementation of this design at [amethyst_tools](https://github.com/amethyst/tools/tree/master/src/cli/).

# Attention! At this moment `amethyst_tool` is outdated and shouldn't be used.
Prefer using `cargo` with specific [project template](https://github.com/amethyst/project_template):
```
cargo new mygame --template https://github.com/amethyst/project_template
```

[rs]: https://github.com/amethyst/amethyst/wiki/Project-Structure-Design

## Tentative Design

Below are some mockups of the typical workflow of the command-line project management tool. Note the intentional similarity to Cargo.

#### Help
```
$ amethyst -h
Command-line utility for creating and deploying Amethyst game projects.

Usage:
    amethyst <command> [<args>...]
    amethyst [options]

Options:
    -h, --help          Display this message
    -V, --version       Print version info and exit
    -v, --verbose       Use verbose output

Commands:
    build       Compile the current project
    clean       Remove the target directory
    new         Create a new amethyst project
    publish     Compress and deploy the project as a distributable program
    system      Add/remove/change engine systems and features
    run         Build and execute the application

See 'amethyst help <command>' for more information on a specific subcommand.
$
```

#### Version
```
$ amethyst -V
amethyst_cli 1.2.3 (deadbeef 2016-01-01)
$
```

#### New Project
```
$ amethyst new your_game
$ cd your_game; ls -F
Cargo.toml resources/ src/
$ ls resources
config.yml entities/ input.yml prefabs/
$
```

#### Engine Modification
```
$ amethyst system --add rendering_opengl
$ ls -F resources
config.yml entities/ input.yml materials/ meshes/ prefabs/ renderer.yml
textures/
$
```

#### Running
```
$ amethyst run
     Running `target/debug/native/your_game`
[running]
$
```

#### Publishing
```
$ amethyst publish
     Compressing resources...
     Copying resources and binaries...
     Done! Finished files placed in the `published` directory.
$ ls -F published
resources.zip save/ your_game*
$
```

## Tentative Design 2

Amethyst-CLI has already seen some implementation. In practice, the usage string, while similar to the first design above, now looks like this:

```
$ amethyst -h
amethyst_cli 0.1.0
Command-line interface for working with Amethyst

USAGE:
	amethyst [FLAGS] [SUBCOMMAND]

FLAGS:
    -h, --help       Prints help information
    -q, --quiet      No output printed to stdout
    -V, --version    Prints version information
    -v, --verbose    Use verbose output

SUBCOMMANDS:
    build     Compiles the current project and all of its dependencies
    clean     Removes the target directory
    deploy    Compresses and deploys the project as a distributable program
    help      Prints this message
    module    Adds or removes engine subsystems
    new       Creates a new Amethyst game project
    run       Runs the main binary of the game
$
```

> TODO: Updated usage designs, especially in regards to `module` and `deploy`, are solely needed.