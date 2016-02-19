## Tentative Design

```rust
extern crate amethyst_ecs;
use amethyst_ecs as ecs;

// Define your processors.

fn main () {
    let mut world = ecs::World::new();
    let mut sim = ecs::Simulation::new();
    sim.add_processor(Rendering::new());
    sim.add_processor(Physics::new());

    // Alternatively, use a builder pattern.
    sim = ecs::SimBuilder::new()
                          .with(Rendering::new())
                          .with(Physics::new())
                          .build()
                          .expect("Could not initialize simulation!");

    let ent = world.create_entity();
    world.insert_component(ent, Mesh {...});
    world.insert_component(ent, RigidBody {...});

    // Likewise, you can use a builder pattern.
    ent = ecs::EntityBuilder::new(&mut world)
                             .with(Mesh {...})
                             .with(RigidBody {...})
                             .build()
                             .unwrap();

    loop {
        let dt = get_delta_time_from_somewhere();
        // Extra game logic here.
        world = sim.step(world, dt);
    }
}
```