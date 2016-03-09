As much as TOML excels as a human-readable configuration file format, it doesn't deal with hierarchical and/or serialized data very well. As such, YAML seems like the next best choice as it is "good enough" for both human and machine tasks.

## Engine Configuration

The base Amethyst `config.yml` file design looks something like this:

```yaml
---
logging:
    file_path: "your_game.log"
    output_verbosity: medium
    logging_verbosity: debug 

display:
    brightness: 1.0
    fullscreen: false
    resolution: [1024, 768]
```


## Input Configuration

The `input.yml` file is empty by default, or perhaps a simple `---`, marking a YAML document. Similar to the Unreal Engine, keybindings are stored in terms of *action mappings*. These are dictionaries of strings called *actions* mapping to one or more *inputs*. See the example below for a basic sidescroller action mapping:

```yaml
---
jump:                          # Action
    keyboard: Space              # Input
    gamepad: A                   # Input

pause:                         # Action
    keyboard: [Escape, Pause]    # Input array
    gamepad: Start               # Input

quit:                          # Action
    keyboard: F10                # Input

show_console:                  # Action
    keyboard: Backtick           # Input
    gamepad: Back                # Input

walk_left:                     # Action
    keyboard: LeftArrow          # Input
    gamepad: DPadLeft            # Input

walk_right:                    # Action
    keyboard: RightArrow         # Input
    gamepad: DPadRight           # Input
```

### Optional Processor Expansions

Adding more engine subsystems (first- or third-party) to your Amethyst game project may add more keys and options to `config.yml`, or even entire new configuration files.

#### Audio

```yaml
audio:
    reverse_channels: false
    spatialization: true
```

#### Rendering

```yaml
rendering:
    pipeline: forward
    vsync: false
```

A new folder called `pipelines ` is created. Each YAML file in this folder defines a single pipeline. Simple presets for a forward and a deferred pipeline are included by default. Below is a mockup of the `deferred.yml` file:

```yaml
---
targets:
    - name: gbuffer
      format: RGBA16F
      color_buffers: 3
      depth_buffer: true
    - name: result
      format: RGBA16F
      color_buffers: 3
      depth_buffer: false

stages:
    - geometry:
        - use_target: gbuffer
        - clear_target:
              buffers: all
              value: [1.0, 1.0, 1.0, 0.0]
        - draw_geometry:
              shader: gbuffer
    - lighting:
        - clear_target:
              buffers: color
        - bind_buffer:
              target: gbuffer
              texture_unit: 9
              buffer: 0
        - bind_buffer:
              target: gbuffer
              texture_unit: 10
              buffer: 1
        - bind_buffer:
              target: gbuffer
              texture_unit: 11
              buffer: 2
        - light_loop_deferred
    - postproc:
        - apply_effect:
              shader: bloom
              target: result
        - fullscreen_quad: result
```

#### UI

```yaml
ui:
    invert_colors: false
    scale: 1.0
```