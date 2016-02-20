> Note: The thread-safe ECS design is experiencing heavy churn. See [engine issue #10](https://github.com/ebkalderon/amethyst/issues/10) for the current status.

Under the ECS architecture, the game engine has very little built-in functionality on its own. Most of the code resides in *processors*, or more traditionally "systems", that dynamically slot into the engine before the game's initialization. These processors process batches of components, and execute various tasks in parallel based upon them.

Some processor types include:

* Animation
* Audio
* Rendering
* Scripting
* UI
* etc...

## Tentative Design

```rust
use amethyst_ecs::{Processor, World, WorldUpdate};

pub struct Physics;

impl Processor for Physics {
    fn on_start(&mut self) {
        // Initialize here...
    }

    fn process(&mut self, world: &World) -> Option<WorldUpdate> {
        // Read the world state and do stuff.
        // Optionally build a list of changes to be applied.
    }

    fn on_stop(&mut self) {
        // Shut down here...
    }
}
```

Systems are loaded in the engine by adding lines to the "config.yml" file in the following format:

```yaml
systems:
    - system_name: [arg1, arg2, ..., argN]
    - ...
```