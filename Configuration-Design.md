As much as TOML is great as a human-readable configuration file format, it doesn't deal with hierarchical and/or serialized data very well. As such, YAML seems like the next best choice as it is "good enough" for both human and machine tasks.

## Engine Configuration

The base Amethyst "config.yml" file design looks something like this:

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

### Optional System Expansions

Adding more engine systems (first- or third-party) to your Amethyst game project may add more keys and options to config.yml, or even entire new configuration files.

#### Audio System

```yaml
audio:
    reverse_channels: false
    spatialization: true
```

#### Rendering System

```yaml
rendering:
    pipeline: basic
    vsync: false
```

A new configuration file called "renderer.yml" is required. Below is a mockup:

```yaml
---
targets:
    - name: position
    - name: normal
    - name: diffuse
    - name: specular
    - name: depth
      format: DEPTH24_STENCIL8

passes:
    objects:
        shader: objects
        targets:
            COLOR_ATTACHMENT0: position
            COLOR_ATTACHMENT1: normal
            COLOR_ATTACHMENT2: diffuse
            COLOR_ATTACHMENT3: specular
            DEPTH_STENCIL_ATTACHMENT: depth
        depth_enabled: true
        clear_color: [0.0, 0.0, 0.0, 0.0]
        stencil: [ALWAYS, 1, REPLACE]
        draw: OBJECTS

    screen:
        shader: screen
        draw: SCREEN

pipelines:
    basic:
        - objects
        - screen
```

#### UI System

```yaml
ui:
    invert_colors: false
    scale: 1.0
```

## Input Configuration

The "input.yml" file is empty by default, or perhaps a simple `---`, marking a YAML document. Similar to the Unreal Engine, keybindings are stored in terms of *action mappings*. These are dictionaries of strings called *actions* mapping to one or more *inputs*. See the example below for a basic sidescroller action mapping:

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