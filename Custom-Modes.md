# Creating Custom Modes

Targeted extends vanilla [Resource Packs](https://minecraft.wiki/w/Resource_pack) with support for custom animated crosshairs.


## Directory Structure

A resource pack can define custom crosshair modes and rules using the following directory structure:

```shell
name/
├── assets/
│   └── <namespace>
│       ├── crosshair/
│       │   ├── mode/                        # JSON files defining crosshair modes
│       │   └── rule/                        # JSON files defining rules
│       ├── textures/gui/sprites/crosshair/  # Textures that can be referenced in `mode.animations.sprites`
│       └── <...>                            # Other resource pack files
└── <...>                                    # Other Resource pack files   
```

> [!NOTE]
> This page is a work in progress.