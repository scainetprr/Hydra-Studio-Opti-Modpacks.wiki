# Hydra OptiPack

**A Fabric performance modpack by Hydra Studio & HyperHard Network.**
24 Minecraft versions — from **1.20** all the way to **26.3** — one consistent, dependency-closed, crash-free optimization set.

> Inspired by the great performance packs of the community — [Fabulously Optimized](https://fabulouslyoptimized.github.io/) and [Adrenaline](https://github.com/Team-Adrenaline/Adrenaline) — rebuilt from scratch for Fabric and maintained per Minecraft version.

## What is it?

Hydra OptiPack is a **client-side performance modpack** for the Fabric loader. It replaces the vanilla rendering pipeline (via Sodium), the game logic hotspots (via Lithium and friends), memory usage (via FerriteCore), chunk generation (via C2ME) and networking (via Krypton/VMP) — while keeping the vanilla look and feel, and staying **server-friendly** (no client-only cheat, works on vanilla and Fabric servers).

* **Modrinth project:** [hydra-studio-opti-modpack](https://modrinth.com/modpack/hydra-studio-opti-modpack) (`1Zyzx84h`)
* **GitHub repository:** [scainetprr/Hydra-Studio-Opti-Modpacks](https://github.com/scainetprr/Hydra-Studio-Opti-Modpacks)
* **Current version:** **1.2.4** (hotfix; MIT license)
* **Loader:** Fabric only (each pack ships its own loader requirements — see [[Installation]])

## Key features

* **~50–70 mods per game version**, every one of them verified to have a Fabric build for that exact Minecraft version (availability matrix checked against the Modrinth API).
* **Dependency-closed since v1.2.1**: every required library of every included mod is itself bundled (`fabric-language-kotlin`, `fzzy_config`, `zconfig`, `ResourcefulConfig`, `MidnightLib`, `Placeholder API`…). No more *"Incompatible mods found"* on install.
* **Same philosophy on all 24 versions**: Sodium + Lithium + FerriteCore + C2ME + EntityCulling core, with version-appropriate substitutes where the original mod has no build (documented in [[Mods]]).
* **Ships an optimized `options.txt`** — render distance 8, simulation distance 8, Fast graphics, clouds off, unlimited FPS — see [[Configurations]].
* **Optional mods folder (`_opcional/`)**: Iris (shaders), Nvidium (NVIDIA), Simple Voice Chat and Shoulder Surfing Reloaded ship *disabled by default* — see [[Mods#Optional mods]] for how to activate them.
* **Server-side mods included** with `env: server` (ServerCore, VMP) so dedicated servers built from the same pack benefit too.
* **Settings protection** via Config Manager — Minecraft/Sodium settings survive mod updates.

## Expected performance

On an **Athlon Silver 3050U** (integrated Radeon graphics, the kind of laptop this pack is tuned for) the previous pack revision already reached **~200 FPS**; the current set is faster. See [[Hardware]] for recommended tiers and [[Performance]] for how to measure and report your own numbers.

## Wiki index

| Page | Contents |
|---|---|
| [[Installation]] | Modrinth App, manual install, requirements, updating |
| [[Mods]] | Full mod list by category + optional mods |
| [[Configurations]] | The optimized `options.txt`, option by option |
| [[Performance]] | How to measure FPS, community report template |
| [[Hardware]] | Minimum / recommended / ideal tiers |
| [[Troubleshooting]] | Common errors, log collection, fixes |
| [[FAQ]] | Frequently asked questions |
| [[Changelog]] | v1.1.1 → v1.2.0 → v1.2.1 → v1.2.2 → v1.2.3 → v1.2.4 history |
| [[Credits]] | License, mod authors, community credits |

## Quick links

* [Download on Modrinth](https://modrinth.com/modpack/hydra-studio-opti-modpack)
* [GitHub repository](https://github.com/scainetprr/Hydra-Studio-Opti-Modpacks)
* [Discord](https://discord.gg/dkZpFtXXCj) · [SuperCores Hosting](https://supercores.host/)
