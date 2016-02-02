> Note: The thread-safe ECS design is experiencing heavy churn. See [engine issue #10](https://github.com/ebkalderon/amethyst/issues/10) for the current status.

Under the ECS architecture, the game engine has very little built-in functionality on its own. Most of the code resides in *systems*, or modules that dynamically slot into the engine before the game's initialization. These systems process batches of components, and execute various actions in parallel (tasks) based upon them.

Some examples of useful systems include:

* Animation
* Audio
* Rendering
* Scripting
* UI
* etc...

## Tentative Design

```rust
use amethyst::engine::{System, SystemArg};

pub struct MySystem;

impl System for MySystem {
    fn on_start(&mut self, game: &Game, args: Vec<SystemArg>) {
        for arg in args {
            // Process arguments
        }
    }

    fn iterate(&mut self, game: &Game) {

    }

    fn on_stop(&mut self, game: &Game) {
        // ...
    }
}
```

Systems are loaded in the engine by adding lines to the "config.yml" file in the following format:

```yaml
systems:
    - system_name: [arg1, arg2, ..., argN]
    - ...
```