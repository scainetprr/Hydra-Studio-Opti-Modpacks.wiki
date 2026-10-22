# Mods

Hydra Studio Opti v1.2.1 ships **53–69 mods per Minecraft version** (depending on the version), all Fabric, all verified against the Modrinth availability matrix. The core set is **consistent across all 24 versions** — Sodium, Lithium, C2ME, EntityCulling, ImmediatelyFast, Krypton, VMP, ServerCore, Dynamic FPS, Spark… are everywhere. A handful of mods are omitted on specific versions when **no Fabric build exists** for that Minecraft version (documented in [[#Documented exceptions]]).

Exact jars vary per version; below is the **full set (grouped by purpose)**, with representative versions from the 1.21 / 26.3 builds. Your `overrides/modlist.txt` inside the pack has the exact list for *your* version.

## Core performance

The heart of the pack — these deliver most of the FPS gain.

| Mod | What it does |
|---|---|
| **Sodium** | Modern rendering engine replacement — the single biggest FPS upgrade on Fabric |
| **Sodium Extra** | Extra Sodium options (clouds, particles, render distance extras…) |
| **Reese's Sodium Options** | Reorganized, friendlier Sodium video-settings UI |
| **Lithium** | General game-logic optimization (tick, block entities, mob AI) — server & client |
| **FerriteCore** | Memory usage reductions (block-state / model dedup) |
| **C2ME** | Asynchronous chunk loading & generation |
| **ImmediatelyFast** | Batched immediate-mode rendering (GUI, entities, text) |
| **EntityCulling** | Skips rendering entities/block entities hidden behind walls |
| **MoreCulling** | Culling for item frames, armor stands, chests… |
| **CullLeaves** | Proper culling of leaf blocks (big win in forests) |
| **BadOptimizations** | Assorted micro-optimizations (colors, textures, world gen bits) |
| **ModernFix** | Dozens of startup/memory/performance fixes |
| **Ksyxis** | Faster chunk loading around the player |
| **Dynamic FPS** | Caps FPS / pauses rendering when the window is unfocused |
| **FastQuit** | Faster world save-and-quit |
| **LY Clumps** | Groups nearby XP orbs to reduce entity count |
| **Alternate Current** | Efficient, lag-free redstone |
| **AsyncLogger** | Async log writing (less stutters on log spam) |
| **Ixeris** | Rendering/terrain optimizations |
| **Particle Core** | Optimized particle engine (needs `fzzy_config`) |
| **BetterRenderDistance** | Improves how render distance transitions behave |
| **ScalableLux** | Faster light-engine / smooth lighting path |

## World gen & chunk pipeline

| Mod | What it does |
|---|---|
| **C2ME** | (see Core) async chunk gen — the main world-gen win |
| **ZFastNoise** | Faster noise sampling for world generation |
| **ZFastSurface** | Faster surface/terrain building (26.2+) |
| **ZMatComp / ZMaterial Rule Compiler** | Faster material rule compilation during chunk build (1.21.9+) |
| **Structure Layout Optimizer** | Faster structure placement (village etc.) |
| **Kerria Opt** | World-gen optimizations where a build exists |
| **Better Block Entities** (bbe / EBE family) | Textured, more efficient chests/banners/shulkers |

## Network & multiplayer

| Mod | What it does |
|---|---|
| **Krypton** | Optimized networking stack |
| **VMP (Very Many Players)** | Better packet handling / less network lag |
| **ServerCore** | Server-side tick & send optimizations (`env: server`) |
| **Fast IP Ping** | Faster server-list ping |
| **ViaFabric** | Join servers running other Minecraft versions |

## Quality of life & utilities

| Mod | What it does |
|---|---|
| **BetterF3** | Readable, customizable debug overlay |
| **Mod Menu** | In-game mod list & config access |
| **Zoomify** / **Ok Zoomer** | Smooth zoom (keybind C) |
| **Controlify** | Full gamepad/controller support |
| **RRLS** | Fast resource-pack loading |
| **OptiGUI** | Optimized & customizable GUI container textures |
| **OptiBoxes** | Optimized item frames/boxes rendering (1.21) |
| **Skyboxify** | Better sky rendering |
| **Polytone** | Colormap/biome tint improvements without the performance cost |
| **Continuity** | Connected textures (vanilla-friendly) |
| **BetterGrassify** | Improved grass/foliage rendering |
| **LambDynamicLights** | Dynamic lights (glowstone in hand etc.) |
| **Entity Model Features** / **Entity Texture Features** | OptiFine-style custom entity models/textures support |
| **Language Reload** | Faster language switching |
| **Debugify** | Fixes various vanilla bugs |
| **CrashAssistant** | Better crash handling / reports |
| **Spark** | Performance profiler (`/spark profiler`) |
| **Renice Shot** | Screenshot optimizations (26.3) |

## Builder / technical tools

| Mod | What it does |
|---|---|
| **Litematica** | Schematics & planning (client-side) |
| **MiniHUD** | Info overlays (coords, structure borders…) |
| **Tweakeroo** | Advanced client tweaks |
| **MaLiLib** | Library required by the above three |

## Libraries (dependencies)

Bundled so the pack is **dependency-closed** (no *"Incompatible mods found"*):

Fabric API · Cloth Config · Yet Another Config Lib (YACL) · Forge Config API Port · Puzzles Lib · Architectury API · MidnightLib · Fabric Language Kotlin · Fzzy Config · ZConfig · ResourcefulConfig · Placeholder API · Config Manager (settings protection)

## Optional mods

Everything above is active by default. Four mods ship in **`overrides/mods/_opcional/`** — a folder that **Minecraft does not load**. They are excluded from the default set on purpose:

* **Iris** (shaders) — needs a dedicated GPU to be enjoyable; on weak iGPUs it tanks FPS.
* **Nvidium** — Sodium acceleration **only for NVIDIA GPUs** (uses mesh shaders). Useless/harmful on AMD/Intel.
* **Simple Voice Chat** — in-game voice; only useful if the server you join also runs it.
* **Shoulder Surfing Reloaded** — over-the-shoulder third-person camera; a gameplay preference, not a performance feature.

### How to activate an optional mod

1. Open your instance's `mods` folder.
2. Open the `_opcional` subfolder.
3. Move the `.jar` **(and any companion jar in that folder)** up into `mods/`.
   * For **Shoulder Surfing** on versions where `Forge Config API Port` is also in `_opcional/` (1.20.2, 1.20.6, 26.3), move **both** jars.
4. Restart the game. The mod now appears in Mod Menu.

To deactivate, move the jar back into `_opcional/` (or delete it).

> Shaders with Iris: install a shaderpack (e.g. Complementary) into `shaderpacks/` and enable it in Video Settings → Shader Packs. Expect a large FPS cost on integrated GPUs — see [[Hardware]].

## Documented exceptions

The set is consistent across the 24 versions, with these **per-version omissions** (all caused by *no Fabric build existing* for that MC version, verified against the Modrinth API):

| Mod | Missing in | Why |
|---|---|---|
| FerriteCore | 1.20.3, 1.21.2 | No Fabric build published for those MC versions |
| ModernFix | 1.21.2, 1.21.3 | Classic & mVUS builds not available |
| AsyncLogger | 1.21.5–1.21.7 | No Fabric build |
| Structure Layout Optimizer | 1.20 (except 1.20.1), 1.21–1.21.3 | No build for those MC versions |
| CullLeaves | 1.20.2, 1.20.3, 1.20.5, 1.20.6 | No build |
| Kerria Opt | 1.21, 1.21.2–26.x | Only shipped where builds exist (8 versions) |
| ZFastNoise → ZFastSurface/ZMatComp | pre-1.21.9 / pre-26.2 | Newer mods, added as soon as builds appeared |
| EBE family | varies | `ebe-reloaded` replaced by original `ebe` on 1.20.2–1.20.6 (no builds); `better-block-entities` where available |
| Shoulder Surfing (optional) | 1.20.5 | No Fabric build |
| Nvidium (optional) | 1.20.5, 1.21.2–1.21.5 | No Fabric build |
| Ksyxis | — | Pre-existing `1.4.3` jar kept on 1.21.1, 1.21.10, 1.21.11, 26.1.2, 26.2 (upstream declares an incorrect MC range; jar works) |

**v1.2.1 note:** v1.2.0 shipped some mods whose required libraries were missing from the mrpack index (mrpacks don't auto-resolve dependencies like launchers do) — e.g. `particle_core → fzzy_config`, `zfast* → zconfig`. **v1.2.1 bundles every required dependency** in all 24 packs.

See also: [[Installation]] · [[Configurations]] · [[Troubleshooting]]
