Under the ECS architecture, the game engine has very little built-in functionality on its own. Most of the code resides in *systems*, or modules that dynamically slot into the engine before the game's initialization. These systems process batches of components, and execute various actions in parallel (tasks) based upon them.

Some examples of useful systems include:

* Animation
* Audio
* Rendering
* Scripting
* UI
* etc...