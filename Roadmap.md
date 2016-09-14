### Version 0.X.Y "Explosive Cleric"

Feature                                       | Issue(s)     | Status
----------------------------------------------|--------------|-----------
Split engine into multiple crates             | [#13]        | :heavy_check_mark: 
Engine in one repository, tools in another    |              | :heavy_check_mark: 
Stabilize state management                    |              | :heavy_minus_sign: 
Game state snapshot/restore                   |              |
Implement parallel ECS framework              | [#10]        | :heavy_check_mark: 
Implement basic renderer                      | [#19], [#57] | :heavy_minus_sign: 
Encapsulate renderer inside of ECS processor  |              | :heavy_minus_sign: 
Event handling                                | [#46]        | :heavy_minus_sign: 
Keyboard input handling                       |              | :heavy_check_mark: 
Mouse input handling                          |              |
Touch input handling                          |              |
Audio support                                 |              |
Core asset management                         | [#52]        | :heavy_minus_sign: 
Reading assets from either disk or .zip files |              |
Streaming large assets                        |              |
Core engine configuration                     | [#29]        | :heavy_minus_sign: 
"Shards" extension system                     | [#34]        | :heavy_minus_sign: 
Complete command-line build tool              |              |
Write "Pong clone" tutorial, add example code |              | :heavy_minus_sign: 
Demo recording and playback                   |              |

[#10]: https://github.com/amethyst/amethyst/issues/10
[#13]: https://github.com/amethyst/amethyst/issues/13
[#29]: https://github.com/amethyst/amethyst/issues/29
[#34]: https://github.com/amethyst/amethyst/issues/34
[#46]: https://github.com/amethyst/amethyst/issues/46
[#52]: https://github.com/amethyst/amethyst/issues/52
[#57]: https://github.com/amethyst/amethyst/issues/57

### Version 0.1.0 "Uncanny Snow"

Feature                               | Issue(s) | Status
--------------------------------------|----------|-------------------
Game state machine                    |          | :heavy_check_mark:
Stopwatch for measuring delta time    |          | :heavy_check_mark: 
Fixed-step game loop                  |          | :heavy_check_mark: 
Renderer skeleton                     | [#19]    | :heavy_minus_sign: 

[#19]: https://github.com/amethyst/amethyst/issues/19