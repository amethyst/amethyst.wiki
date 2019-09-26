Hello, you've probably come here because you got the following error message:

```
You must specify at least one graphical backend feature: `vulkan`, `metal`, `empty`. See the wiki article https://github.com/amethyst/amethyst/wiki/GraphicalBackendError for more details.
```

This error will come up if you're trying to run an Amethyst application without enabling a graphics backend feature.

If you're just trying to run an Amethyst example, you can simply pass the flag like this:

```sh
cargo run --example pong --features "vulkan"
```

(replace `"vulkan"` with any available backend for your platform)

In case you're using `amethyst` as a library in your game, you can do the following:

```toml
[dependencies]
amethyst = "*"

[features]
vulkan = ["amethyst/vulkan"]
metal = ["amethyst/metal"]
```

Now, you can run your game using

```rust
cargo run --features "vulkan"
```

(replace `"vulkan"` with any available backend for your platform)