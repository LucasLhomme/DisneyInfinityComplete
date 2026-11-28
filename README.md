# Disney Infinity Complete — Version 1.1.0-preview.1

![Disney Infinity Complete Heroes](preview.png)

A lightweight content mod for **Disney Infinity 3.0: Gold Edition (PC, Steam)**, powered by **CrabeLoader**.

This mod surfaces all 11 fully completed official figures and costumes that already ship inside the PC Steam release archives but are hidden or locked on PC, paired with an optional menu to explore abandoned **Disney Infinity 3.0 developer prototypes & cut content**.

[![Nexus Mods](https://img.shields.io/badge/Nexus_Mods-Page_121-orange?style=flat&logo=nexusmods)](https://www.nexusmods.com/disneyInfinity3goldedition/mods/121)
[![GitHub Release](https://img.shields.io/badge/GitHub-v1.0.0-blue?style=flat&logo=github)](https://github.com/LucasLhomme/DisneyInfinityComplete/releases/tag/v1.0.0)

> [!NOTE]
> **No game files are modified on disk.** All unlocks and hooks are applied cleanly in memory at runtime.
> The original 11 figures and costumes feature **100% complete official models, textures, animations, voice lines, combat combos, super moves, and progression skill trees**.

---

## 🌟 Playable Figures (11 Heroes)

Every character is registered directly into the in-game character grid through the VirtualReader system and can be swapped instantly in real-time via the **F5** in-game menu.

### Marvel Battlegrounds (1.05)
- **Black Panther** (`AVG_BlackPanther`) — Vibranium claws, acrobatic combos, supermove, full skill tree (`in3_avg_blackpanther`).
- **Ant-Man** (`ANT_AntMan`) — Pym particle growth and shrinking combat mechanics, disc throw, full skill tree (`in3_ant_antman`).
- **Vision** (`AVG_Vision`) — Phasing, flight, solar beam, density manipulation, full skill tree (`in3_avg_vision`).
- **Captain America - Civil War** (`AVG_CaptainAmerica_CW`) — Hand-to-hand brawler moveset, tactical shield combos, full skill tree (`in3_avg_captainamerica_cw`).
- **Spider-Man - Black Suit** (`SPD_Spiderman_Black`) — Symbiote web-slinging, alien tendril attacks, dedicated skill tree upgrades.

### Alice Through the Looking Glass (1.06)
- **Alice** (`ALI_Alice`) — Flamingo croquet mallet, size-shifting mechanics, full skill tree (`in3_ali_alice`).
- **The Mad Hatter** (`ALI_MadHatter`) — Razor-edged hat throws, exploding tea cups, full skill tree (`in3_ali_madhatter`).
- **Time** (`ALI_Time`) — Chronosphere sceptre, temporal distortion attacks, full skill tree (`in3_ali_time`).

### Unlocked 3.0 Figures & Special Costumes
- **Baloo** (`TBX_Baloo`) — Jungle Book rhythmic combat, fruit barrage, full skill tree (`in3_tbx_baloo`).
- **King Mickey - Kingdom Hearts** (`TBX_Mickey_KingdomHearts`) — Official Black Coat / Organization XIII costume wielding the Keyblade.
- **Judy Hopps - Meter Maid** (`TBX_JudyHopps_MeterMaid`) — Official parking enforcement meter uniform variant.

---

## 🧪 35+ Experimental DI 3.0 Cut Content Worlds (Playable on Foot)

A dedicated section for modders and curious players to explore unreleased Disney Infinity 3.0 dev prototypes on foot:
- **Moana (DI 3.5 / 4.0 cancelled worlds):** Beautiful Corner Cove (on foot), Test Room, Proto Dungeon & Caves, Motunui, Ocean, Te Fiti, and Polatu.
- **Rogue One - Scarif (PlaysetZ):** Unreleased Scarif beach & surface (on foot), interior base, orbit, and jungle whitebox.
- **Aladdin Prototypes:** Agrabah art palette and ribbon levels lit with the unused Agrabah sky dome.
- **Star Wars Cut Challenges:** Clone Wars bonus challenge levels, Jedi Temple marketing scene, Death Star throne room v14/v15, and Hoth render.
- **Inside Out Platformer Prototypes:** Early 2D/3D cloud, lava, and side-scroller obstacle courses.
- **Toy Box Prototypes & Speedway Hubs:** Unused vehicle hubs and logic proving grounds.
- **Unreleased Spawnable Objects:** Spawn Rogue One's Puffer Pig (140 animations), spy drone, and Sugar Rush karts in front of the player.

---

## 📦 Installation (Steam / Nexus Mods)

1. Download the mod from [Nexus Mods](https://www.nexusmods.com/disneyInfinity3goldedition/mods/121) or [GitHub Releases](https://github.com/LucasLhomme/DisneyInfinityComplete/releases/tag/v1.0.0).
2. Install [CrabeLoader](https://github.com/LucasLhomme/CrabeLoader) (v1.1.0 or higher, with loose UI material support) and [CrabeMenu](https://github.com/LucasLhomme/CrabeMenu).
3. Extract `DisneyInfinityComplete-v1.0.0.zip` and place the `complete` folder into your game's `mods/` directory:
   ```
   Disney Infinity 3.0 Gold Edition/
   └── mods/
       └── complete/
           ├── mod.json
           ├── disney_infinity_complete.lua
           ├── characters/
           └── skilltrees/
   ```
4. Launch the game normally through Steam! Press **F5** in-game to open the menu, pick your hero, or explore the cut content.

---

## 🤝 Compatibility & Safety

- **100% Safe:** No vanilla files are modified on disk. Safe to add or remove at any time.
- **CrabeMenu:** Fully integrated into the F5 menu with real-time character swapping.
- **Save Games:** Safe for existing save games and progression.

## Experimental Cars additions

Luigi, Chick Hicks, Finn McMissile, Fillmore, Flo, and Ramone are available in
the native character grid and the **Cars (Experimental)** menu. Their native
models use the game's existing character archives. Loose HUD portraits and
loadout artwork (with figure bases), textures, and readable loadout names are bundled.

Use a CrabeLoader build with `Crabe.Vfs.supportsLooseMaterials` support; the
version number alone may not identify older development builds with this feature.
Disable or remove the separate `GTA_Cars_Addition` mod when using this version.
The original 11 character declarations and LegacyPlaysets patch are retained.

These six additions do not have restored dedicated skill trees. Engine noises,
horns, and dialogue are incomplete and remain under investigation. No audio-test
mod, sound banks, or replacement bankloads.bdp are included in this integration.
Existing Complete sound-table overrides in other installations are not migrated.

For a source installation, copy mod.json, disney_infinity_complete.lua,
characters/, skilltrees/, and assets/ together into one mod folder.
Offline integration checks pass; this combined package still needs an in-game
test with the standalone Cars mod disabled.
