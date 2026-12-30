# Felicity's Cat Dim Sims 🥟🐈

A fun Minecraft Bedrock Edition add-on born from my daughter Felicity's idea: **when you defeat a cat in Minecraft, it drops golden-brown Aussie fried dim sims.**

No experimental toggles required. Works on Minecraft Bedrock **1.20.50+** (tested on current releases).

<p align="center">
  <img src="Cats%20Drop%20Dim%20Sims%20Mod%20Showcase.png" alt="Cats Drop Dim Sims Mod Showcase" width="700" />
</p>

---

## Features

* **Custom edible item:** `felicity:dim_sim` (**Aussie Fried Dim Sim**)
* **Custom pixel-art:** 16×16 golden-brown, crispy oval dim sim texture + 64×64 pack icons
* **Food value:** Restores **5 hunger points** (`saturation_modifier: 0.6`) with eating animation
* **Cat loot table override:** Player-killed cats drop **1–3 dim sims** (scales with Looting)
* **Vanilla-friendly:** Keeps the standard cat `minecraft:string` drop pool (`0–2` + Looting)
* **Clean install:** Valid Behavior Pack & Resource Pack manifests with matching UUID dependencies

---

## Installation

### From Releases (`.mcaddon`)

1. Download `Felicity_Cat_Dim_Sims_v1.3.0.mcaddon` from the [Releases](../../releases) tab.
2. Open the file on the device running Minecraft Bedrock — it will automatically import both packs.
3. Open your world's **Settings** and activate **both**:
   * **Behavior Packs:** `Felicity's Cat Dim Sims - Behavior` (`v1.3.0`)
   * **Resource Packs:** `Felicity's Cat Dim Sims - Resources` (`v1.3.0`)
4. Load the world and enjoy!

> **Upgrading from an older version?** Delete previous versions from your world and **Settings → Storage** before importing so Bedrock doesn't reuse cached files.

---

## Testing In-Game

* Give yourself a dim sim directly:

  ```
  /give @s felicity:dim_sim
  ```
* Defeat a cat (by hand or with a sword) to confirm **1–3 Aussie Fried Dim Sims** drop alongside string.
* Eat a dim sim when hungry to restore **5 hunger points**.

---

## Repository Structure

```text
felicity-cat-dim-sims/
├── BP/                          # Behavior Pack
│   ├── items/
│   │   └── dim_sim.json         # Custom item definition (felicity:dim_sim)
│   ├── loot_tables/
│   │   └── entities/
│   │       └── cat.json         # Vanilla string pool + dim sim drop pool
│   ├── manifest.json
│   └── pack_icon.png
├── RP/                          # Resource Pack
│   ├── texts/
│   │   ├── en_US.lang           # Display name localization
│   │   └── languages.json
│   ├── textures/
│   │   ├── items/
│   │   │   └── dim_sim.png      # 16×16 crispy fried dim sim sprite
│   │   └── item_texture.json    # Atlas mapping
│   ├── manifest.json
│   └── pack_icon.png
├── .gitignore
├── CHANGELOG.md
├── LICENSE
└── README.md
```

---

## Pack Details (`v1.3.0`)

| Pack | Header UUID | Version | Min Engine Version |
| :--- | :--- | :--- | :--- |
| **Behavior Pack** | `19bd34e6-2809-4f39-863c-fb282adf27d9` | `1.3.0` | `1.20.50` |
| **Resource Pack** | `30b1514f-3638-424a-8996-cfe0269b2cc2` | `1.3.0` | `1.20.50` |

---

## Building from Source

`.mcpack` and `.mcaddon` files are just renamed ZIP archives:

1. Zip the **contents** of `BP/` (so `manifest.json` is at the archive root) and rename to `Felicity_Cat_Dim_Sims_BP_v1.3.0.mcpack`.
2. Zip the **contents** of `RP/` (so `manifest.json` is at the archive root) and rename to `Felicity_Cat_Dim_Sims_RP_v1.3.0.mcpack`.
3. Zip both `.mcpack` files (plus `README.md` if desired) and rename to `Felicity_Cat_Dim_Sims_v1.3.0.mcaddon`.

---

## License

Released under the [MIT License](LICENSE).
