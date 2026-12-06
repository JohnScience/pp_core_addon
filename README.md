# pp_core_addon

Core items, item tags, characters and HUD for [Perhaps Purloined](https://github.com/JohnScience/perhaps_purloined).

The layout follows the add-on format (`manifest.json`, `item_tags/`, `items/`, `characters/`, `hud_items/`, `furniture/`, `sounds/`, `music/`). `hud.json` decides which `hud_items/` appear in the HUD. `furniture.json` is placement-only: it maps each furniture id to its position and size. Each item's sprite, z-layer, tooltip, behavior, and specialized metadata live in `furniture/<id>/<id>.json`. `introductory_overlays.json` defines paged overlay entries, including kind (`system`, `basic`, or `other`), tooltip content, position, and optional furniture/world targets. `audio.json` maps semantic sound and music IDs to audio files and volume. Inventory identity and gameplay transactions remain owned by the game. The game vendors this repository as a git submodule at `assets/core_addon` and embeds its files at build time.
