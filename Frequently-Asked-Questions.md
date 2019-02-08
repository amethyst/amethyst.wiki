If some easy question is not addressed here, feel free to ask on [Discord](https://discord.gg/amethyst).

## How to do algebra for transforms, rotation and similar things in Amethyst?

Amethyst uses [nalgebra][] as its primary math library, however this does not mean you have to use it for your own computations. nalgebra allows "transitive" conversions to any other math library in rust, as in it will allow you to convert into types such as `[f32; 3]` using the [`std::convert::Into`][Into] Trait, such as on the [`Matrix`][MatrixInto] type (from which many types in nalgebra are built on). So as long as the math library you want to use supports converting from those types, it should be fine.

[nalgebra]: https://www.nalgebra.org/
[Into]: https://doc.rust-lang.org/std/convert/trait.Into.html
[MatrixInto]: https://www.nalgebra.org/rustdoc/nalgebra/base/struct.Matrix.html#impl-Into%3C%5BN%3B%203%5D%3E-1

## Resource does not exist, but what Resource?

If you get the following error:

```
thread 'main' panicked at 'Tried to fetch a resource, but the resource does not exist.
Try adding the resource by inserting it manually or using the `setup` method.
```

You can get Amethyst to tell you what Resource hasn't been initialized by using the nightly compiler and enabling the `nightly` flag for the Amethyst crate.

#### In Dependencies:

```toml
[dependencies]
amethyst = { version = "X.XX", features = ["nightly"] }
```

#### In Separate Table:

```toml
[dependencies.amethyst]
version = "X.XX"
features = ["nightly"]
```

### Registering resources

Once you've identified the type that needs registered, you can do so in your `GameState` using [`world.register<T>()`][world.register]:

```rust
world.register::<NotRegisteredType>();
```

However, take note that some built in Resource types are registered automatically, and when they're missing it might mean that you've missed a step in using them correctly. An example of this would be the Storages for [`Handle<Texture>`][HandleTexture] or [`SpriteRender`][SpriteRender] not being registered because a render pass has not been setup, such as [`DrawFlat2D`][DrawFlat2D].

[world.register]: https://www.amethyst.rs/doc/master/doc/amethyst/prelude/struct.World.html#method.register
[HandleTexture]: https://www.amethyst.rs/doc/master/doc/amethyst_renderer/type.TextureHandle.html
[SpriteRender]: https://www.amethyst.rs/doc/master/doc/amethyst_renderer/struct.SpriteRender.html
[DrawFlat2D]: https://www.amethyst.rs/doc/master/doc/amethyst_renderer/struct.DrawFlat2D.html

## My application's console output is a mess!

Amethyst outputs to the console using the [`log`][log] crate. You can manage the verbosity of your application's console output by changing the `RUST_LOG` environment variable. A way to do this from your application, for example, would be the following:

```rust
if env::var("RUST_LOG").is_err() {
    env::set_var("RUST_LOG", "debug,gfx_device_gl=warn,amethyst_assets=warn");
}
```

As you can see, you can handle the individual logging levels for different crates, which comes especially in handy for crates that can be somewhat noisy. You'll find the docs for `log` [here][log.docs].

[log]: https://github.com/rust-lang-nursery/log
[log.docs]: https://docs.rs/log/0.4.6/log/

## How to change the color of my sprites?

If you add the [`amethyst::renderer::Rgba`][Rgba] component to your entity, passes should multiply the rendered sprite with that color. Values are specified in the range of `0.0` . . . `1.0`:

```rust
world
    .create_entity()
    // Other Stuff...
    .with(Rgba(1.0, 0.5, 0.0, 1.0))
    .build();
```

[Rgba]: https://www.amethyst.rs/doc/master/doc/amethyst_renderer/struct.Rgba.html#as-a-component 