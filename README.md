# pp_core_addon

Core items, item tags, characters and HUD for [Perhaps Purloined](https://github.com/JohnScience/perhaps_purloined).

The layout follows the add-on format (`manifest.json`, `item_tags/`, `items/`, `characters/`, `hud_items/`). `hud.json` decides which `hud_items/` appear in the HUD, in what order and where; the items themselves only describe what they are. The game vendors this repository as a git submodule at `assets/core_addon` and embeds its files at build time.
