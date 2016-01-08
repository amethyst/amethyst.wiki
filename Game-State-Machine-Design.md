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