We definitely want to avoid the fragmentation endemic to Piston where the user has to assemble a bunch of disparate pieces together to make a game. We approach modularity from a different angle: Amethyst is presented to the user as a cohesive whole, but its parts can be used independently of the top-level amethyst crate if users desire more flexibility and prefer instead to "roll their own."

## Goals

* TODO

## Non-Goals

* TODO

## Tentative Design

Shard Name     | Depends on      | Crates needed                                     | Required? | Enabled by default?
---------------|-----------------|---------------------------------------------------|-----------|--------------------
engine         |                 | amethyst                                          | Yes       | Yes
assets         | engine          | amethyst                                          | No        | Yes
audio          | engine          | amethyst                                          | No        | Yes
physics        | engine          | amethyst                                          | No        | Yes
project (#152) | engine, assets  | amethyst, amethyst_project (?)                    | No        | Yes
rendering      | engine, project | amethyst, amethyst_project (?), amethyst_renderer | No        | Yes

Please note that shards are *not* equivalent to the engine's crate dependency graph! Please do not get them confused. Below is an incomplete crate dependency graph in table form for comparison:

Crate name        | Required dependencies | Optional dependencies
------------------|-----------------------|----------------------------------------
amethyst          | specs                 | amethyst_project (?), amethyst_renderer
amethyst_project  | yaml_rust             |
amethyst_renderer | gfx                   | gfx_device_dx11, gfx_device_gl, etc.