# FAQ

**Does it support shaders?**
Yes — via **Iris**, which ships in the optional folder (`overrides/mods/_opcional/`). Move the Iris jar into `mods/`, drop a shaderpack (e.g. Complementary) into `shaderpacks/` and enable it in *Video Settings → Shader Packs*. Shaders cost a lot of FPS on integrated GPUs — see [[Hardware]].

**Is it safe for multiplayer? / Can it get me banned?**
Yes, it's safe. Everything is a client-side optimization or a visual/QoL mod — no cheats, no x-ray, no reach. Server-side mods included in the pack (ServerCore, VMP) only apply if *you* host a server from the same pack. As always, respect individual server rules (some servers restrict any client mods beyond vanilla — voice chat and Litematica are the usual suspects).

**Can I use it on a server that doesn't have the pack?**
Absolutely. It's fully client-side compatible with vanilla/Fabric servers. ViaFabric even lets you join servers on *other* Minecraft versions.

**Can I add mod X on top?**
Usually yes. Because v1.2.1 is dependency-closed, adding a mod with missing libraries is the main risk. Prefer mods that support Fabric and your exact MC version; if you add a mod that needs a library, add that too. If something breaks, remove the last jar you added ([[Troubleshooting]]).

**Why isn't mod Y included?**
Mostly build availability: if the mod has no Fabric build for a given Minecraft version, it can't ship there ([[Mods#Documented exceptions]]). Some mods are also excluded by policy — shaders/hardware-specific/social mods live in `_opcional/` instead of the default set ([[Mods#Optional mods]]).

**How do I update?**
Install the newer pack version over the same instance (Modrinth App: update button; manual: re-import the mrpack). Your worlds and settings survive. See [[Installation#Updating to a new version]].

**Will it reset my settings?**
The pack applies its optimized `options.txt` on **fresh instances** only. Updating mods doesn't touch your settings — Config Manager protects them. If you want the pack defaults back, re-copy `overrides/options.txt` or adjust the few options manually ([[Configurations]]).

**How much RAM should I allocate?**
**4 GB** (`-Xmx4G`) is the sweet spot. More can cause GC stutter; less causes lag spikes and OOM crashes.

**Does it work on Forge/NeoForge?**
No — Fabric only.

**Is it client-only or does the server need it too?**
Client-only for everything gameplay-visible. The pack also contains server-side mods (ServerCore, VMP) that activate only when you install the pack on a dedicated server — optional but recommended for servers.

**What about my old worlds?**
Fine. Performance mods don't alter world format. Back up before major MC version jumps, as always.

**Do controls/keys get remapped?**
Base keybinds stay vanilla. Zoom is on its default key (C for Zoomify/Ok Zoomer — check Mod Menu → keybinds), Voice Chat uses `V` (push-to-talk default `B`), and gamepad users get everything through Controlify. Controls port perfectly between instances — each instance keeps its own `options.txt`.

**Why does my FPS drop when the window is unfocused?**
That's **Dynamic FPS** working as intended (it throttles/pauses background rendering). Change its behavior in Mod Menu → Dynamic FPS.

**My pack version shows 1.2.0 — should I update?**
Yes. v1.2.0 had missing required libraries that could crash at startup; v1.2.1 fixes that ([[Changelog]]).

**Where can I report bugs or share FPS results?**
[GitHub Issues](https://github.com/scainetprr/Hydra-Studio-Opti-Modpacks/issues) or [Discord](https://discord.gg/dkZpFtXXCj). Use the report template in [[Performance#Community performance report]].

See also: [[Troubleshooting]] · [[Mods]]
