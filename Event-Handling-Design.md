Many, if not most, graphical applications today operate on some sort of *event-driven* framework. In a basic event-driven program, an application waits indefinitely until the user provides some kind of input such as a keypress or mouse click (this is called an "event") at which point the program reacts to the input and then waits indefinitely for the next input. Video games, however, operate very differently! They don't sit idle and wait when no input is being given. As such, games instead usually contain some kind of main loop which is constantly spinning, performing useful work with or without user input (see [this article on *Game Programming Patterns*][gp]).

[gp]: http://gameprogrammingpatterns.com/game-loop.html

This doesn't mean that events have no place in game development. On the contrary, they are a really user-friendly way for game logic to react to in-game occurrences. Engines like Unreal and Unity make heavy use of events for notifying relevant code when something notable has occurred in the game world.

An extra perk of having an in-game event system is demo recording and playback. This is made especially convenient: if all relevant events are captured with their relevant timestamps in-game, they can then be replayed at a later date to accurately replicate a past game session.

## Goals

* Develop a flexible event system well-suited for making games.
  * Avoid API boilerplate where possible.
  * Easily accessible from the game state machine and from systems (aka "processors").
* Should support both [`winit`][wi] events as well as user-provided event types.
* Can be easily snapshotted and played back with accurate timings.

[wi]: https://github.com/tomaka/winit

## Non-Goals

* Create a new event-driven windowing or input system.

## Design 1

* Summary
    * Events can be submitted to or polled from a global queue.
    * Events are structs of arbitrary size and type.
    * Global queue is a broadcast medium, queue users can filter the queue for relevant messages.
* Pros
  * Simpler in terms of overall design.
  * No hard-coded event type means high extensibility.
* Cons
  * Must be completely generic and hold arbitrarily sized types.
  * Everything needs mutable access to queue, therefore locking is needed, possible bottleneck.
  * May be difficult to define new event types at runtime via scripts.
  * Who is allowed to purge the queue and when?
  * Can we or should we indicate priority?

```rust
struct CollisionEvent {
    pub point: Vector3,
    pub obj1: Entity,
    pub obj2: Entity,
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
             let event = CollisionEvent { point: p, obj1: a, obj2: b };
             ctx.events.send::<CollisionEvent>(event);
         }
     }
}

struct Game;
impl State for Game {
    fn update(&mut self, ctx: &mut Context, _: &mut World) -> Trans {
        for e in ctx.events.poll::<WindowEvent>() {
            // React to input here
        }
        
        for e in ctx.events.poll::<CollisionEvent>() {
            // React to collision here
        }

        Trans::None
    }
}

fn main() {
    // Create and initialize Application.
}
```

## Design 2

* Summary
  * Treat gameplay and engine-level events differently.
  * Engine events, e.g. window resized or keypresses, are polled from a global queue.
  * Gameplay events, e.g. two objects collided, use Qt-style signal/slot callbacks.
* Pros
  * Engine events use a fixed enum type, meaning they are very simple and easy to poll.
  * Gameplay events use signals/slots, which are easy to use from scripts and eliminate any need for filtering.
* Cons
  * More difficult to snapshot the state of the entire engine, though it's debateable if this is really needed.

```rust
struct Physics {
     on_collide: Signal<Entity, Entity, Vector3>,
     // ...
}

impl Processor<Arc<Mutex<Context>>> for Physics {
     fn run(&mut self, arg: RunArg, ctx: Arc<Mutex<Context>>) {
         let mut context = ctx.lock().unwrap();

         // Perform physics calculations...

         if two_objects_collided {
             self.on_collide.emit(obj1, obj2, point);
         }
     }
}

struct Game;
impl State for Game {
    fn on_start(&mut self, procs: &mut Processors, _: &mut World) {
        procs.physics.on_collide.connect(| obj1, obj2, point | {
            // React to collision here
        });
    }

    fn handle_events(&mut self, events: &[Event], _: &mut World) -> Trans {
        for e in events {
            match *e {
                // React to engine events here
            }
        }
        Trans::None
    }
}

fn main() {
    // Create and initialize Application.
}
```