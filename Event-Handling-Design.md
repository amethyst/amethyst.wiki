## Goals

* Develop a flexible event queue well-suited for making games.
  * Avoid API boilerplate where possible.
  * Easily accessible from the game state machine and from systems (aka "processors").
* Should support both [`winit`][wi] events as well as user-provided event types.

[wi]: https://github.com/tomaka/winit

## Non-Goals

* Create a new event-driven windowing or input system.

## Ergonomics

* Traditional polling of events
* Handlers that fire when events are triggered (closures, external callbacks, or both?)
* Both of these?

## Tentative Design

```rust
struct CollisionEvent {
    pub point: Vector3,
    pub obj_a: Entity,
    pub obj_b: Entity,
}

enum WindowEvent {
    Closed,
    Resized(u32, u32),
    KeyPressed(VirtualKeyCode),
    KeyReleased(VirtualKeyCode),
    // ...
}

struct Physics;
impl Processor<Arc<Mutex<Context>>> for Physics {
     fn run(&mut self, arg: RunArg, ctx: Arc<Mutex<Context>>) {
         let mut context = ctx.lock().unwrap();

         // Perform physics calculations...

         if two_objects_collided {
             let event = CollisionEvent { point: p, obj_a: a, obj_b: b };
             ctx.events.send::<CollisionEvent>(event);
         }
     }
}

struct Game;
impl State for Game {
    fn update(&mut self, ctx: &mut Context, _: &mut World) -> Trans {
        while let Some(e) = ctx.events.poll::<WindowEvent>() {
            // React to input here
        }
        
        while let Some(e) = ctx.events.poll::<CollisionEvent>() {
            // React to collision here
        }

        Trans::None
    }
}

fn main() {
    // Create and initialize Application.
}
```