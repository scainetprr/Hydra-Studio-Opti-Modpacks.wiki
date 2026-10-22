# Installation

Hydra Studio Opti is distributed as a **Modrinth mrpack** per Minecraft version. The easiest path is the Modrinth App; a fully manual path is documented below for launcher users (Prism, MultiMC, HMCL, etc.).

## Requirements

| Requirement | Notes |
|---|---|
| **Minecraft Java Edition** | Any of the 24 supported versions: `1.20`, `1.20.1`–`1.20.6`, `1.21`–`1.21.11`, `26.1`, `26.1.1`, `26.1.2`, `26.2`, `26.3` |
| **Fabric Loader** | Every pack is Fabric-only. The Modrinth App installs the correct loader automatically; for manual installs install Fabric Loader for your MC version from [fabricmc.net](https://fabricmc.net) |
| **Java** | Java **21** for MC 1.20–1.21.x; the launcher usually picks the right one. If the game crashes on launch see [[Troubleshooting]] |
| **RAM** | 4 GB allocated is recommended (`-Xmx4G`) |

> **Important:** there are **24 separate mrpacks — one per Minecraft version**. Download the pack that matches *your exact* MC version (e.g. `Hydra-Opti-1.21.10-1.2.1.mrpack` for MC 1.21.10). Installing a pack for the wrong version will fail with *"Incompatible mods found"*.

## Method 1 — Modrinth App (recommended)

1. Open the [**Hydra Studio Opti** project on Modrinth](https://modrinth.com/modpack/hydra-studio-opti-modpack).
2. Click **Install** and choose the **Modrinth App**. The App will open the pack page.
3. Pick the Minecraft version you play on (all 24 are listed under Versions) and click **Install**.
4. Press **Play**. The App creates a dedicated instance — your existing instances and `.minecraft` are untouched.

The Modrinth App resolves the mrpack index, downloads all mods from Modrinth CDN, applies `overrides/` (including the optimized `options.txt`) and installs the matching Fabric loader automatically.

## Method 2 — Manual install (Prism / MultiMC / any launcher)

1. Download the correct `.mrpack` for your MC version from the [Modrinth versions page](https://modrinth.com/modpack/hydra-studio-opti-modpack/versions) or the [GitHub releases](https://github.com/scainetprr/Hydra-Studio-Opti-Modpacks/releases).
2. Create a new **Fabric** instance for that exact Minecraft version in your launcher.
3. Use the launcher's **"Install from file" / "Import"** function (Prism/MultiMC: drag the `.mrpack` onto the instance list; official launcher users: see below) and select the mrpack.
4. Launch. The launcher downloads all mods from the `modrinth.index.json` inside the pack and applies `overrides/`.

### Official launcher (no mrpack support)

The vanilla launcher cannot import mrpacks. Either use the Modrinth App, or extract the mrpack (it's a zip):

1. Extract it with 7-Zip / WinRAR.
2. Copy every `.jar` from `overrides/mods/` (and `overrides/mods/_opcional/` only if you want the optional mods — see [[Mods#Optional mods]]) into `%appdata%\.minecraft\mods\` of a Fabric profile.
3. Copy `overrides/options.txt` over `%appdata%\.minecraft\options.txt` (back up the original first) — see [[Configurations]].

## Updating to a new version

* **Modrinth App:** open the pack instance → **Versions/Updates** → install the newer pack version; the App updates mods in place.
* **Manual:** download the new mrpack and re-import it into the same instance (or repeat the steps above into the same `mods` folder after deleting the old jars). Your worlds and settings are preserved: `options.txt` is only applied on a fresh instance (the launcher keeps your current one). If you want the pack defaults back, re-copy `overrides/options.txt` — or adjust the few options yourself in-game (Video Settings / Sodium menu).

## After installing

1. Allocate **4 GB RAM** (launcher → instance settings → JVM arguments → `-Xmx4G`).
2. Verify in-game: press **Mods** in the title screen (Mod Menu) — you should see the full list ([[Mods]]).
3. Optional mods (shaders, voice chat, …) are **not** active by default — see [[Mods#Optional mods]] to enable them.
4. Check [[Performance]] for how to benchmark, and [[Troubleshooting]] if anything goes wrong.

See also: [[FAQ]] · [[Hardware]]
