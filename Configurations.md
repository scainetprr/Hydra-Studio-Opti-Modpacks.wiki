# Configurations

Every pack ships an optimized **`overrides/options.txt`** that the launcher applies to the instance. It sets Minecraft to a **performance-first** profile out of the box (the values below are taken verbatim from the 1.21 / 1.2.1 build; other versions carry the same template with version-appropriate syntax).

> You can change any of this later in-game (**Options → Video Settings**, plus Sodium Extra / Reese's Sodium Options for the advanced toggles). Config Manager protects your settings from being overwritten on mod updates.

## Headline settings

| Option | Value | Why |
|---|---|---|
| Render distance | **8 chunks** | Biggest single FPS lever. 8 is the sweet spot for low-end GPUs; raise it if you have headroom |
| Simulation distance | **8 chunks** | Keeps CPU tick load matched to what you can see |
| Graphics | **Fast** (`graphicsMode:0`, `graphics:FAST`) | Disables fancy leaves/translucency cost |
| Max FPS | **Unlimited** (`framerateLimit:0`) | Lets the pack run as fast as it can; pair with Dynamic FPS for background capping |
| V-Sync | **Off** (`vsync:false`, `enableVsync:false`) | Removes the 60 Hz cap; use if you get tearing |
| Clouds | **Off** | Free FPS; re-enable in Video Settings if you like them |
| Particles | **Minimal** (`particles:0`) | Fewer particles = fewer draw calls |
| Smooth lighting | **Minimum** | Cheapest ambient-occlusion level that still looks OK |
| Ambient occlusion | **Fast** (`ambientOcclusion:fast`) | Faster shading of block faces |
| Entity distance | **50%** (`entityDistanceScaling:0.5`) | Halves the number of entities rendered |
| Chunk builder mode | **Threaded** (`chunkBuilderMode:threaded`) | Spreads terrain meshing across CPU cores |
| Mipmap levels | **2** | Faster chunk-load texture swaps (vanilla default is 4) |
| Brightness | **100 / gamma 1.0** | Visibility without shaders |
| FOV | **80** | Neutral; scale `fovEffectScale` down if sprint-FOV bothers you |
| GUI scale | **2** | Fixed; adjust to your resolution |

## Other notable entries

| Option | Value | Why |
|---|---|---|
| `pauseOnLostFocus` | `false` | Keeps the game running unfocused (pairs with Dynamic FPS) |
| `entityAnimations` | `true` | Animations stay on; culling handles the cost |
| `useVbo` | `true` | Required path for Sodium-era rendering |
| `allowBlockAlternatives` | `true` | Faster chunk building (fence/wall variants) |
| `forceUnicodeFont` | `false` | Slightly cheaper font rendering |
| `skipMultiplayerWarning` | `true` | QoL |

## Sodium block (from `sodiumOptions:`)

The template also pre-seeds Sodium's own toggles (applied when Sodium is present — it always is):

| Sodium option | Value | Why |
|---|---|---|
| `useBlockFaceCulling` | `true` | Don't draw block faces you can't see |
| `useCompactVertexFormat` | `true` | Smaller vertex data = less memory bandwidth |
| `useFogOcclusion` | `true` | Skip geometry fully hidden by fog |
| `useEntityCulling` | `true` | Entity equivalent of face culling |
| `occlusionCulling` | `true` | General occlusion pass |
| `useMultiDrawIndirect` | `true` | Batches draw calls (big on modern GPUs) |
| `useTranslucencySort` | `true` | Correct glass/water sorting without a full CPU sort |
| `animateOnlyVisibleTextures` | `true` | Only animate textures that are on screen |
| `alwaysDeferChunkUpdates` | `false` | Build chunks immediately (less stutter while flying) |

## FPS vs quality — what to tune first

1. **Render distance** — 8 → 6 for more FPS, 12–16 if you have a dedicated GPU.
2. **Graphics Fast → Fancy** — small cost, noticeable look change.
3. **Smooth lighting Minimum → Maximum** — medium cost.
4. **Entity distance 50% → 100%** — matters in entity-heavy areas.
5. **Shaders (Iris)** — the biggest cost of all; see [[Mods#Optional mods]] and [[Hardware]].

Language note: the shipped file sets `lang:es_es` (the pack's home language). Change it in-game (*Options → Language*) or in the file before first launch — [[Troubleshooting#Language]].

See also: [[Performance]] · [[Mods]]
