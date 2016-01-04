The development of an Amethyst project can be further automated by installing a crate called `amethyst_cli`. In it, a command-line tool simply called `amethyst` will be provided, which lets you create, edit, and publish game projects. This tool acts as a special frontend of sorts for Rust's Cargo package manager, creating the [resources structure][rs] and adding/removing Cargo dependencies for you.

[rs]: https://github.com/ebkalderon/amethyst/wiki/Project-Structure-Design

## Example Usage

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