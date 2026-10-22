# Troubleshooting

## "Incompatible mods found" / "mod X requires Y"

**Cause:** the mods in your `mods` folder don't match your Minecraft version, or a required library is missing. Since **v1.2.1 every pack is dependency-closed** (all required libraries are bundled), so this normally means:

* You installed a pack built for a **different MC version** (e.g. the 1.21.1 pack on MC 1.20.1). Fix: install the pack matching your exact MC version ([[Installation]]).
* You mixed mods from another pack/vanilla `mods` folder into the instance. Fix: empty `mods/`, reinstall the pack.
* You're still on a **v1.2.0** pack from before the hotfix (missing `fzzy_config`/`zconfig`/`ResourcefulConfig` for `particle_core`/`zfast*`). Fix: update to **1.2.1** ([[Changelog]]).

The error dialog lists which mod requires what — read the "requires" line, it names the missing mod and version.

## Crash on startup

1. **Collect logs first** (needed for any bug report):
   * Crash reports: `%appdata%\.minecraft\crash-reports\` — newest file, by timestamp.
   * Latest log: `%appdata%\.minecraft\logs\latest.log`.
   * On the launcher instance the paths are inside the instance folder (`.../instances/<name>/crash-reports` / `logs`).
   * Zip them and attach when reporting (Discord / GitHub issue).
2. **Common causes & fixes:**

| Symptom | Fix |
|---|---|
| "Fabric Loader not found" / mods do nothing | Install Fabric Loader for your MC version ([[Installation]]) |
| Instant crash mentioning Java version | Wrong Java — use Java 21 for 1.20–1.21.x (launcher instance settings) |
| OutOfMemoryError | Raise RAM: launcher → instance → JVM args → `-Xmx4G` |
| Crash naming a mod you added manually | Remove it, or install its correct version (see below) |
| Old mods left in `mods/` after updating | Delete the instance's `mods/` and reinstall the pack |

3. **Read the crash report:** the first lines (`---- Minecraft Crash Report ----`) and the "Suspected Mods" section usually name the culprit directly.

## Wrong Java version

* MC **1.20 – 1.21.x** → **Java 21**.
* Let the Modrinth App / launcher auto-detect; only override if the game crashes.
* Check with `java -version` in a terminal; point the instance at a Temurin/Zulu JDK 21 if needed.

## Mods from `_opcional/` that I added by hand

If you activated an optional mod ([[Mods#Optional mods]]) and the game now crashes:

* **Iris** — ensure your GPU supports the needed OpenGL; on very old drivers lower the shader pack or remove Iris.
* **Nvidium** — **NVIDIA GPUs only**. On AMD/Intel remove it. Requires a recent driver (Turing RTX 20 / GTX 16xx or newer recommended).
* **Simple Voice Chat** — needs port `24454` UDP open on the server; the server must run the mod too.
* **Shoulder Surfing Reloaded** — if the crash mentions `ForgeConfigAPIPort`, also move the FCAP jar from `_opcional/` (present in 1.20.2, 1.20.6, 26.3) into `mods/`.

Rule of thumb: move **all** jars belonging to a feature together, and don't mix versions from different MC releases.

## Game runs but FPS are low

1. Confirm the optimized settings are applied ([[Configurations]]): 8 chunks, Fast, clouds off, unlimited FPS.
2. Update GPU drivers (NVIDIA GeForce Experience / AMD Adrenalin).
3. Check RAM allocation (4 GB; too *much* RAM, e.g. 8+, can cause GC stutter).
4. Run `/spark profiler --timeout 30` and look at the hottest plugins (see [[Performance]]).
5. Close overlays (Discord overlay, RTSS) — known FPS killers on some systems.

## Language

The shipped `options.txt` sets Spanish (`lang:es_es`). To change it: **Options → Language** in-game (Language Reload makes switching instant), or edit `lang:` / `videoSettings:language:` in `options.txt` before launch.

## Still stuck?

Open an issue on [GitHub](https://github.com/scainetprr/Hydra-Studio-Opti-Modpacks/issues) or ask on [Discord](https://discord.gg/dkZpFtXXCj), attaching:

* Pack version + MC version (`1.2.1`, e.g. `1.21.10`)
* `latest.log` + newest crash report (zipped)
* Your hardware ([[Performance#Community performance report]] template is a good start)

See also: [[FAQ]] · [[Mods#Documented exceptions]]
