If some easy question is not addressed here, feel free to ask on [Gitter](https://gitter.im/amethyst/general).

## How to do transforms, rotation and similar things in Amethyst?

Amethyst uses [cgmath](https://github.com/brendanzab/cgmath) as its primary math library, however this does not mean you have to use it for your own computations. cgmath allows "transitive" conversions to any other math library in rust, as in it will allow you to convert into types such as `[f32; 3]` and types from the `mint` library. So as long as the math library you want to use supports converting from those types, it should be fine.
