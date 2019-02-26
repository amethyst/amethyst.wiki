Currently, Amethyst provides a rudimentary audio API including simple sound playback and straightforward spatial sounds through the amethyst_audio crate. This crate accomplishes this currently through the rodio crate, which is a layer around the cpal crate for creating PCM streams out of mp3's, etc.

# Possible Features

## Core API

- Ability to perform audio synthesis (Procedurally create audio streams)
- Ability to apply audio filters (Procedurally affect audio streams)
- Ability to read audio streams ie for networking

## 3D 

- [HRTF][hrtf] for 3D Sound receivers
- [Path traced sound propagation][bst video]
- Material-based occlusion
- Material-based reflection

# Use Stories

- Changing pitch for position of items for vision-impaired users

# Relevant Whitepapers

- [Interactive Sound Propagation with Bidirectional Path Tracing][bst]
- [Dynamic audio in destructible levels in Rainbow Six: Siege][r6s]

[bst video]: https://www.youtube.com/watch?v=DzsZ2qMtEUE
[hrtf]: https://en.wikipedia.org/wiki/Head-related_transfer_function
[bst]: http://kunzhou.net/zjugaps/bst/bst.pdf
[r6s]: https://www.gamasutra.com/view/news/288565/Game_Design_Deep_Dive_Dynamic_audio_in_destructible_levels_in_Rainbow_Six_Siege.php