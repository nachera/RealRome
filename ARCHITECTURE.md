# Architecture

High-level layout for Real Rome. No gameplay is implemented yet; this document describes intended structure only.

## Overview

```
RealRome/
├── scenes/          # Scene files (.tscn)
│   ├── main/        # Entry / bootstrap scenes
│   ├── ui/          # Menus, HUD, overlays
│   ├── world/       # World / map / level scenes
│   └── entities/    # Characters, units, interactables
├── scripts/         # GDScript sources
│   ├── autoload/    # Global singletons
│   ├── systems/     # Game systems / managers
│   ├── entities/    # Entity logic
│   └── ui/          # UI logic
├── assets/          # Art, audio, fonts, models
├── resources/       # Custom Resource definitions / data
└── addons/          # Editor plugins / third-party addons
```

## Layers

| Layer | Responsibility |
|-------|----------------|
| Scenes | Composition and node trees |
| Scripts | Behavior attached to scenes or used as utilities |
| Autoloads | Cross-cutting state and messaging |
| Systems | Domain logic (economy, combat, etc.) — TODO |
| Resources | Typed data and configuration |

## Autoloads

- `GameManager` — session / game flow coordination
- `EventBus` — decoupled signal hub

## Main Flow (planned)

1. `main.tscn` boots the application.
2. UI scenes handle menus and HUD.
3. World scenes host gameplay content.
4. Entity scenes are instanced into the world.

## Conventions

Follow [PROJECT_RULES.md](PROJECT_RULES.md).
