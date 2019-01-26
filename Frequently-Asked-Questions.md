If some easy question is not addressed here, feel free to ask on [Discord](https://discord.gg/amethyst).

## How to do algebra for transforms, rotation and similar things in Amethyst?

Amethyst uses [nalgebra](https://www.nalgebra.org/) as its primary math library, however this does not mean you have to use it for your own computations. nalgebra allows "transitive" conversions to any other math library in rust, as in it will allow you to convert into types such as `[f32; 3]`. So as long as the math library you want to use supports converting from those types, it should be fine.

## Resource does not exist, but what Resource?

If you get the following error:

```
thread 'main' panicked at 'Tried to fetch a resource, but the resource does not exist.
Try adding the resource by inserting it manually or using the `setup` method.
```

You can get Amethyst to tell you what Resource hasn't been initialized by using the nightly compiler and enabling the `nightly` flag for the Amethyst crate.
