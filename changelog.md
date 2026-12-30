# Changelog

All notable changes to **Felicity's Cat Dim Sims** will be documented in this file.

## \[1.3.0\]

### Fixed

* Changed `minecraft:food.saturation_modifier` in `BP/items/dim_sim.json` from `"normal"` to numeric float `0.6`, resolving the Bedrock item parse error that prevented icon rendering and eating.
* Restored `"minecraft:icon": "dim_sim"` for clean atlas resolution.
* Assigned fresh UUIDs for both packs to prevent cached broken files.

## \[1.2.0\]

### Changed

* Updated `BP/items/dim_sim.json` to `format_version: "1.21.0"`.
* Added `minecraft:use_animation: "eat"` and `itemGroup.name.miscFood` menu category.
* Added `item.felicity:dim_sim.name` localization key in `RP/texts/en_US.lang`.

## \[1.1.0\]

### Added

* New 16×16 RGBA pixel-art texture for Aussie Fried Dim Sim (`RP/textures/items/dim_sim.png`) and 64×64 `pack_icon.png` for both packs.
* Resource Pack localization files (`texts/languages.json`, `texts/en_US.lang`).

### Changed

* Verified `BP/loot_tables/entities/cat.json` Bedrock schema (vanilla `minecraft:string` pool + `felicity:dim_sim` `1–3` player-kill pool with Looting support).
* Bumped pack versions and generated new UUIDs.

## \[1.0.0\]

### Added

* Initial release with Behavior Pack, Resource Pack, `felicity:dim_sim` item, and cat loot table override.