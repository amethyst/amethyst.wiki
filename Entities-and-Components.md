## Tentative Design

```rust
extern crate amethyst_ecs;
use amethyst_ecs::*;

fn main () {
    let mut world = World::new();
    let mut sim = Simulation::new();
    sim.add_processor(Rendering::new());
    sim.add_processor(Physics::new());

    // Alternatively, use a builder pattern.
    sim = SimBuilder::new()
                     .with(Rendering::new())
                     .with(Physics::new())
                     .build()
                     .expect("Could not initialize simulation!");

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