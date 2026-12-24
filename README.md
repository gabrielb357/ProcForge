# ProcForge v1.4.0 · TESTING

**Experimental Guild Wars 2 add-on for Windows x64.** Expect occasional missed effects, timing gaps and layout issues. This build needs live testing across professions and camera angles.

ProcForge shows profession and trait effects in a segmented ground arc, boons in floating shards and conditions in a ground aura. It uses white boon symbols and game icons, automatic specialization profiles and Reffect indicators.

<img width="654" height="450" alt="ClipfromDec229_55PM-ezgif com-video-to-gif-converter (1)" src="https://github.com/user-attachments/assets/b38966a9-23f3-4ec1-a07d-4d2ab8f40081" />



<img width="866" height="467" alt="Screenshot 2026-12-23 102214" src="https://github.com/user-attachments/assets/f13bf4df-eab4-416a-9188-d02fb7d85f9b" />
<img width="846" height="311" alt="Screenshot 2026-12-23 102026" src="https://github.com/user-attachments/assets/79771303-dd69-472c-911d-6b35dd100eb7" />



[Download the testing build](https://github.com/gabrielb357/ProcForge/releases/download/v1.4.0/ProcForge-v1.4.0-TESTING.zip) · [Standalone DLL](https://github.com/gabrielb357/ProcForge/releases/download/v1.4.0/ProcForge.dll) · [Report an issue](https://github.com/gabrielb357/ProcForge/issues)

## Automatic DLL updates

Starting with v1.3.1, Nexus checks this repository for newer ProcForge DLLs when it loads the add-on. Keep updates enabled and allow pre-releases for ProcForge in Nexus to receive testing builds.

- **First install** — Use the testing ZIP for the DLL, 77 Reffect packs and setup guide.
- **Upgrading from v1.3.0** — Close the game and replace `Guild Wars 2\addons\ProcForge.dll` once with the standalone DLL. Earlier versions cannot fetch this update automatically.
- **Future updates** — Nexus updates the DLL only. If a release changes Reffect packs, follow its instructions to update those separately.

[How Nexus checks GitHub releases](https://raidcore.gg/gw2/guides/tools/nexus/addon-development/addon-definition)

## Install

1. Install Nexus and [download Reffect](https://github.com/Zerthox/gw2-reffect/releases/latest) if you don’t already have it. Place `reffect.dll` in `Guild Wars 2\addons\`. ArcDPS is optional for supplemental combat events.
2. Close Guild Wars 2. Back up any previous ProcForge DLL, ProcForge settings and ProcForge Reffect packs.
3. Extract `ProcForge.dll` from the ZIP’s `addons` folder directly into your `Guild Wars 2\addons\` folder.
4. Extract the 77 JSON files from the ZIP’s `addons\reffect\packs\` folder into `Guild Wars 2\addons\reffect\packs\`. Keep other packs intact.
5. Launch the game and enable ProcForge in Nexus. Keep the ProcForge packs enabled in Reffect at their supplied positions. Allow time for Nexus to fetch icons on first use.
6. Enter a map with your character's feet visible. Open Nexus > ProcForge and check the detected specialization and pack status. Try each preview independently. A successful preview checks drawing only. Activate an effect and confirm live detection separately.

## ArenaNet Policy & Third-Party Addon Compliance

ProcForge is designed strictly as a visual overlay for existing in-game combat information. Its purpose is to provide alternative, customizable visual representations of boons, conditions, profession effects, and skill procs that are already displayed within Guild Wars 2's native user interface.

**ProcForge is not designed to:**
- Access or expose hidden combat information.
- Automate gameplay, skill activation, or player inputs.
- Modify game mechanics or combat behavior.
- Circumvent intended gameplay restrictions.
- Provide information that would otherwise be unavailable to the player.

The project focuses on visual clarity, accessibility, customization, and quality-of-life improvements.

**ProcForge changes how existing information is displayed, not what information is available to the player.**

Development is undertaken with respect for ArenaNet's Terms of Service and third-party application policies. Should any functionality be identified as conflicting with these policies, it will be reviewed and adjusted accordingly.

ProcForge is an unofficial community-developed addon and is not affiliated with, endorsed by, or officially approved by ArenaNet.

## Per-proc arc settings

In **Nexus → ProcForge**, find the proc under your current specialization and expand its name. Choose **Arc preset**. Classic preserves existing settings. Minimalist, Tactical and Runic are particle-free. Legendary adds animated effects. Choose Custom or edit any non-Classic preset to save a custom design for just this proc on this specialization.

- **Arc indicators** controls the active band, stack divisions, runes, thickness, numbers, expiry, recharge, maximum stacks, ready signals and inactive segments. Tactical combines stack segments with an outer duration strip and inner recharge strip.
- **Particle design** offers sparks, embers, crystals, wisps, streaks and stars. Choose rising, falling, swirling, orbiting, inward or outward motion. Adjust size, lifetime, spread, trails, height, intensity, density, speed and glow. Choose proc, profession, custom or gradient colors. Configure stack scaling, expiry behavior and activation bursts, ripples or flashes. Set Emission to Off for no particles.
- **Previews** simulate a full proc or isolate particles, stacks, expiry or recharge for six seconds. Disabled channels stay hidden. For live use, keep the corresponding specialization indicators enabled. Numeric recharge uses a percentage for live data and a ~ prefix for optional estimated seconds. Large stack caps use grouped divisions. Inactive traces need a previously observed activation.

Boon completion effects and previews now stay around visible shard groups. Previous placement choices are ignored. The shard renderer and base arc projection are unchanged.

## Boon completion

Open **Nexus → ProcForge → Boon completion**. Choose Resonance Halo, Constellation, Profession Sigil or Off. Automatic follows your profession. Select a specific sigil to override it.

| Profession | Original star pattern |
| --- | --- |
| Guardian | Winged shield |
| Warrior | Crossed swords |
| Engineer | Gear |
| Ranger | Paw |
| Thief | Twin daggers |
| Elementalist | Four diamonds |
| Mesmer | Butterfly |
| Necromancer | Skull |
| Revenant | Mist portals |

Halo, sigil and constellation effects stay with the visible boon shards.

**Legendary activation** sends light from visible required shards toward the forming pattern. Choose a separate eight-second preview for the halo, constellation, sigil or repeating activation. Pick at least one required boon to enable previews.

Live effects require Floating boon shards and all selected boons at once. All 12 are selected by default. Hidden boons can count. Use visible shards copies the current shard selection. Global effect preferences include brightness, motion speed, pulse and an optional custom color.

## What to test

- Under Proc icons, compare Follow arc, Side columns and Lower rows. Toggle Show proc names or Initials only. Switch specializations and check that your preferences return.
- In Boon shards and condition aura > Shard settings, toggle Show expiry bar above shards. The bar shortens with reported duration and turns amber below 40% and red below 20%. Missing duration data leaves the bar hidden. Stack counts are independent.
- Try Preview shards, Preview conditions and Preview procs. Use Stop preview to return early. F7 toggles Inspect by default.
- Check for duplicate procs, unexpected gaps, overlaps and delayed activations. Test several camera angles. The overlay cannot detect terrain or character depth.

## Feedback and removal

For bug reports include the build number, profession, specialization, effect, steps, expected and observed behavior. Mention whether preview works and include a cropped screenshot if useful. Remove account information, chat and API keys.

To uninstall, close the game and remove ProcForge.dll and only the supplied ProcForge JSON files. Keep addons/ProcForge to retain preferences or restore your backup.

This community project is unaffiliated with ArenaNet. Game artwork belongs to its respective owners. See the included third-party notices.



