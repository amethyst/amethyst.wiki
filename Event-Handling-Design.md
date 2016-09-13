## Goals

* Develop a flexible pub-sub event queue well-suited for making games.
  * Avoid API boilerplate where possible.
  * Easily accessible from the game state machine and from systems (aka "processors").
* Should support both [`winit`][wi] events as well as user-provided event types.

[wi]: https://github.com/tomaka/winit

## Non-Goals

TODO

## Tentative Design

```rust
pub enum Event<T> {
     Window(winit::Event),
     User(T),
}
```