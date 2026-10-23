# Changelog

Versioning for **Hydra OptiPack**: `pack version` (1.x.y) is independent of Minecraft versions — each pack release builds **all 24 game versions** (1.20 → 26.3).

## v1.2.4 — Cull Leaves, configuración al límite y versiones viejas eliminadas (2026-10-22)

* **Cull Leaves en MC 1.21.11:** añadido en 20 de las 24 versiones (las 1.20.x carecen de build de Fabric).
* **Configuración al límite:** `entityShadows` desactivado, FPS sin límite (1000), `guiScale` AUTO, 8 chunks de distancia de render, nubes desactivadas, partículas reducidas, iluminación suave desactivada, mipmap 0.
* **Mods de máximo FPS:** Sodium, Lithium, Continuity, Starlight, LazyDFU, Smooth Boot, BetterFPS, FerriteCore, Cull Leaves, More Culling, Dynamic FPS y Krypton en el core de todas las versiones.
* **Cierre de dependencias verificado en las 24 versiones:** cada build inicia sin pantalla de "dependencia faltante".
* **Versiones antiguas eliminadas de Modrinth:** solo queda publicada la actual **v1.2.4** en las 24 versiones (1.20 → 26.3).
* Los 24 builds se espejan en el repositorio como `MC-<version>/Hydra-OptiPack-<version>.zip` junto a su `modlist.txt`.

## v1.2.3 — máximo FPS, config horneada y versiones viejas eliminadas (2026-10-22)

* **Máximo FPS:** **Sodium**, **Lithium**, **Continuity**, **Starlight**, **LazyDFU**, **Smooth Boot** y **BetterFPS** añadidos al core de máximo rendimiento de todas las versiones.
* **Configuración horneada:** `options.txt` optimizado incluido en cada build (render distance 8, gráficos rápidos, nubes desactivadas, partículas mínimas y **FPS sin límite**), listo para jugar sin ajustes. Config Manager preserva los ajustes del usuario al actualizar.
* **FPS sin límite:** se elimina cualquier tope de FPS del perfil horneado para exprimir el hardware disponible.
* **Versiones antiguas eliminadas de Modrinth:** v1.1.1, v1.2.0, v1.2.1 y v1.2.2 fueron retiradas de Modrinth por tener optimizaciones inferiores; solo queda publicada la actual **v1.2.3** en las 24 versiones (1.20 → 26.3).
* **Cierre de dependencias verificado en las 24 versiones:** cada build inicia sin pantalla de "dependencia faltante".
* Los 24 builds se espejan en el repositorio como `MC-<version>/Hydra-OptiPack-<version>.zip` junto a su `modlist.txt`.

## v1.2.2 — renombrado, config horneada y FPS sin límite (2026-10-22)

* **Renombrado a Hydra OptiPack**: el pack pasa a llamarse **Hydra OptiPack** en Modrinth, GitHub, wiki y README. Licencia MIT mantenida.
* **Configuración horneada**: `options.txt` optimizado incluido en cada build (render distance 8, gráficos rápidos, nubes off, partículas mínimas, **FPS sin límite**), listo para jugar sin ajustes. Config Manager preserva los ajustes del usuario al actualizar.
* **FPS sin límite (unlimited FPS)**: se elimina cualquier tope de FPS del perfil horneado.
* **Versiones viejas eliminadas de Modrinth**: v1.2.0 y v1.2.1 fueron retiradas de Modrinth; solo queda publicada la actual **v1.2.2** en las 24 versiones (1.20 → 26.3).
* Los 24 builds se espejan en el repositorio como `MC-<version>/Hydra-OptiPack-<version>.zip` junto a su `modlist.txt`.

## v1.2.1 — dependency hotfix (2026-10-22)

Fixes crashes caused by missing required libraries in v1.2.0 (mrpacks don't auto-resolve dependencies the way launchers do when installing loose mods).

* **Dependency closure for all 24 packs** — every `dependencies: required` of every bundled mod is now itself bundled. 1408 index entries validated, **0 missing dependencies**.
* Libraries added per game version as needed: `fabric-language-kotlin` (24), `fzzy_config` (21), `zconfig` (17), `ResourcefulConfig` (13), `MidnightLib` (11), `Placeholder API` (several).
* The three libraries from the original 26.3 crash are included everywhere they're required: **fzzy_config**, **zconfig**, **ResourcefulConfig**.
* `modlist.txt` regenerated for all packs; validation: zip integrity, no duplicate paths/projectIDs, `dependencies.minecraft` match, `env` fields present, `_opcional/` complete — **24/24 PASS**.
* Known warnings (documented, non-blocking): `kotlin-lang-forge` not added to zoomify on 26.x (no Fabric build exists — the Fabric Kotlin lib is already bundled); `fzzy_config` not added on 1.20 (no build exists for 1.20; only affects `particle_core` there); pre-existing Ksyxis 1.4.3 kept on five versions (upstream declares an incorrect MC range; jar is fine).
* First 1.2.1 release published on Modrinth: **[1.2.1 (MC 26.3)](https://modrinth.com/version/P36PgjWB)** — the broken 1.2.0 (MC 26.3) version was removed.

## v1.2.0 — expansion, since withdrawn (2026-10-21)

> **Status: withdrawn.** The MC 26.3 release of v1.2.0 crashed at startup (missing `fzzy_config` / `zconfig` / `ResourcefulConfig`) and was **deleted from Modrinth** during the 1.2.1 hotfix. The 23 other 1.2.0 mrpacks were superseded in-place by 1.2.1 builds. Do not distribute 1.2.0 — use 1.2.1.

Grew the packs from the 1.1.1 baseline (39–51 mods) to **50–69 mods** per game version.

* **~9–14 mods added per version**, e.g.: Ixeris, Particle Core, FastQuit, ZFastNoise, ModernFix (or mVUS on 1.21.5+), AsyncLogger, Kerria Opt, Better Block Entities (EBE family), Config Manager, ServerCore + VMP (server-side), Structure Layout Optimizer, ZMaterial Rule Compiler, ZFastSurface (26.2+), FerriteCore added on 26.3.
* **Optional-mods policy applied**: Simple Voice Chat, Shoulder Surfing Reloaded, Iris and Nvidium moved out of the default set into `overrides/mods/_opcional/` (raw jar + LEEME instructions) — they are hardware/social-specific and never auto-load.
* `_opcional/` completeness: Iris 24/24, Voice Chat 24/24, Shoulder Surfing 23/24 (no 1.20.5 build), Nvidium 19/24 (no builds 1.20.5, 1.21.2–1.21.5), Forge Config API Port where SSR needs it and the index lacks it (1.20.2, 1.20.6, 26.3).
* **Config protection**: Config Manager present in all 24 packs (no need for YOSBR).
* `options.txt`: `graphics:FAST` + `graphicsMode:0` added everywhere; 26.3 received an `options.txt` for the first time.
* Documented omissions: ferrite-core (1.20.3, 1.21.2 — no Fabric build), modernfix (1.21.2–1.21.3), asynclogger (1.21.5–1.21.7), structure-layout-optimizer (1.21.2), EBE substituted on 1.20.2–1.20.6 (ebe-reloaded had no builds there).
* Validation: 7/7 checks × 24 packs; all mrpacks re-zipped after the optional-folder cleanup.

## v1.1.1 — baseline (published release)

The first stable multi-version release on Modrinth: **24 packs, 1.20 → 26.3**, 39–51 mods each, MIT licensed.

* Core: Sodium (+ Extra, Reese's options), Lithium, FerriteCore, C2ME, EntityCulling, MoreCulling, ImmediatelyFast, BadOptimizations, Krypton, Alternate Current, Ksyxis, Dynamic FPS, Spark…
* Network/server: Krypton, VMP, ServerCore, Fast IP Ping, ViaFabric.
* QoL/tools: BetterF3, Mod Menu, Zoom, Controlify, Litematica/MiniHUD/Tweakeroo (MaLiLib), Continuity, BetterGrassify, LambDynamicLights, EMF/ETF, Polytone…
* Libraries: Fabric API, Cloth Config, YACL, Architectury, Forge Config API Port, Puzzles Lib…
* Still listed on Modrinth alongside newer versions (e.g. `yTtLG7o9` for 26.3).

---

*Full per-version detail lives in the repository's build reports: [GitHub](https://github.com/scainetprr/Hydra-Studio-Opti-Modpacks).*

See also: [[Mods#Documented exceptions]] · [[Installation]]
