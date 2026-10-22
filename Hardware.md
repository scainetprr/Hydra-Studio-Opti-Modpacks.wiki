# Hardware

Expected performance depends mostly on **GPU** (Sodium is GPU-bound) and **single-thread CPU speed** (chunk generation, tick). Figures below assume the default pack settings ([[Configurations]]: 8-chunk render distance, Fast, no shaders) and are based on measured data (Athlon Silver 3050U ≈ 200 FPS with the previous revision; 1.2.1 is faster) plus typical community results.

## Tiers

| Tier | Typical hardware | RAM to allocate | Expected FPS (no shaders) |
|---|---|---|---|
| **Minimum** | Old iGPU: Intel HD 520–630, Radeon Vega 3, Athlon Silver 3050U class; dual-core CPU | 3–4 GB | **60–120 FPS** at 8 chunks; drop to 6 chunks if needed |
| **Recommended** | Modern iGPU: Radeon Vega 6/8 (Ryzen 5500U+), Iris Xe; or entry dGPU (GT 1030, MX350); quad-core+ | 4 GB | **150–300 FPS** at 8 chunks; comfortable at 10–12 |
| **Ideal** | Dedicated GPU GTX 1650 / RX 6500 XT or better; 6-core CPU (Ryzen 5 5600 / i5-12400+) | 4–6 GB | **250–500+ FPS** at 8–16 chunks |

## Shaders (optional Iris)

Shaders multiply GPU load by 3–10×. Rough guide:

| Hardware | With medium shaders |
|---|---|
| Minimum tier | Not recommended (20–40 FPS) |
| Recommended tier | 45–90 FPS (lower shader settings) |
| Ideal tier | 90–200+ FPS |

NVIDIA users can additionally activate **Nvidium** (also in `_opcional/`) for faster chunk rendering on RTX 20-series and newer; it does nothing on AMD/Intel.

## Tips by tier

* **Minimum tier** — keep render distance 6–8, simulation 6–8, entity distance 50%, shaders off. Dynamic FPS will keep the laptop quiet when unfocused.
* **Recommended tier** — 10–12 chunks is usually still smooth; try Iris with a light pack (Complementary Unbound "Lite", BSL low settings).
* **Ideal tier** — 16+ chunks with Sodium is fine; only shader choice becomes the bottleneck.

## Laptop specifics

* plugged in — battery mode throttles the GPU and can halve FPS.
* Watch thermals: sustained FPS drops over 10–15 min usually mean heat, not the pack.
* 8 GB total RAM systems: 4 GB to MC + close browsers.

Report your own numbers using the template in [[Performance#Community performance report]] — it helps us keep these tiers honest.

See also: [[Performance]] · [[Configurations]] · [[FAQ]]
