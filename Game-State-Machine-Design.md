In section 1.2.1 of his seminal textbook, [*Game Engine Architecture*][ga], Jason Gregory of Naughty Dog Studios distinguishes between video games and most other software applications in that video games are *soft real-time temporal simulations*. Unlike many conventional programs, the state of the game world continually mutates and changes with the passage of time. Enemy NPCs will continue to pursue the player, timers will still tick, and the virtual trees will continue to sway in the wind regardless if the human player is giving inputs on the controller or not. Furthermore, video games are also tasked with being able to snapshot the entire world state, save it to disk, restore it again, and replay it with perfect deterministic accuracy.

[ga]: https://www.amazon.com/dp/1466560010/

The above requirements call for game state management to be built into the engine itself. Some available engines don't expose a game state machine directly to their users for various reasons. This is fine for simple games, yet a cursory Google search shows that users who want to make more complex games usually end up [writing their own game state managers][gs] anyway.

[gs]: http://rusticode.com/2013/12/11/creating-game-manager-using-state-machine-and-singleton-pattern-in-unity3d/

As such, the best course of action is to create a usable and maintainable game state machine and have client applications define their own states and transitions as they like.

## Goals

* Develop a clear, reproducible, reusable state machine tailored specifically for the development of "soft real-time temporal simulations", including, but not limited to:
  * Games
  * Architectural visualizations
  * Machinima
  * Military simulations
* Design a snapshot creation and replication system.

## Non-Goals

* Develop a fully generic state machine library.

## Tentative Design

Traditional finite state machines are a bit difficult to implement [the industry-norm pointer-based way][ma] in Rust. It would perhaps be better to pursue a [*pushdown automaton*][pa] instead, where pushdown automata are state machines that operate as a variable stack of states that are pushed and popped in addition to switching between a fixed set of game states. One advantage is that states being pushed and popped are owned by the state stack itself, making it very borrow-checker friendly. Another advantage is that pushdown automata allow for some neat tricks, e.g. going from `Game -> Paused Menu -> Options Menu` and still seeing the game rendering behind the dialog boxes.

[pa]: https://en.wikipedia.org/wiki/Pushdown_automaton
[ma]: http://gamedevgeek.com/tutorials/managing-game-states-in-c/

```rust
struct Intro;

impl State for Intro {
    fn on_start(&mut self) {
        println!("My Awesome Game");
    }

    fn update(&mut self, _delta: Duration) -> Trans {
        Trans::Switch(Box::new(Game))
    }
}

struct Game;

impl State for Game {
    fn handle_events(&mut self, events: &[Event], _delta: Duration) -> Trans {
        if user_pressed_esc {
            Trans::Push(Box::new(Paused))
        } else {
            Trans::None
        }
    }

    fn on_leave(&mut self) {
        // Dim the screen
    }

    fn on_return(&mut self) {
        // Un-dim the screen
    }

    fn update(&mut self, _delta: Duration) -> Trans {
        // Gameplay...
        Trans::None
    }
}

struct Paused;

impl State for Paused {
    fn handle_events(&mut self, events: &[Event], _delta: Duration) -> Trans {
        if user_clicked_resume {
            Trans::Pop
        } else {
            Trans::None
        }
    }

    fn update(&mut self, _delta: Duration) -> Trans {
        // Render pause screen...
        Trans::None
    }
}
```