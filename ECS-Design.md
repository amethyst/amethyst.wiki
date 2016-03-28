> Note: The thread-safe ECS design is experiencing heavy churn. See [engine issue #10](https://github.com/amethyst/amethyst/issues/10) for the current status.

## Tentative Design

### With Builder Pattern

```rust
extern crate amethyst_ecs;
use amethyst_ecs as ecs;

// Define your components.
// Define your processors.

fn main () {
    let mut world = ecs::World::new();

    let (mut sim, errs) = ecs::Simulation::build()
                              .with(Rendering::new())
                              .with(Physics::new())
                              .done()

    let ent = world.build_entity()
                   .with(Mesh {...})
                   .with(RigidBody {...})
                   .done();

    loop {
        let dt = get_delta_time_from_somewhere();
        // Extra game logic here.
        world = sim.step(world, dt);
    }
}
```

### Without Builder Pattern

```rust
extern crate amethyst_ecs;
use amethyst_ecs as ecs;

// Define your components.
// Define your processors.

fn main () {
    let mut world = ecs::World::new();

    let mut sim = ecs::Simulation::new();
    sim.add_processor(Rendering::new());
    sim.add_processor(Physics::new());

    let ent = world.create_entity();
    world.insert_component(ent, Mesh {...});
    world.insert_component(ent, RigidBody {...});

    loop {
        let dt = get_delta_time_from_somewhere();
        // Extra game logic here.
        world = sim.step(world, dt);
    }
}
```

```rust
wetpain?
```