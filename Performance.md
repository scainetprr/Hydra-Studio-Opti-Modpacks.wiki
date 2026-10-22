# Performance

## How to measure

Use a **consistent methodology** so your numbers mean something:

1. **F3 debug screen** — press `F3` (or `Fn+F3` on laptops). The top-left shows the live FPS counter. Stand still for 5 s and read the average, or watch the graph at the bottom (F3+Q for the frame time graph).
2. **Spark profiler** (bundled) — for deeper analysis: open the chat and run
   ```
   /spark profiler --timeout 30
   ```
   Play normally for 30 s, then `/spark profiler open` to see what's eating CPU.
3. **Benchmark spots** — pick repeatable scenarios:
   * Standing at spawn, 12-chunk render distance, no shaders.
   * Flying with Elytra at 24 chunks (chunk-loading stress).
   * A village (entity + block-entity load).

## Reference data

* **Athlon Silver 3050U** (laptop, integrated Radeon RX Vega 2, 8 GB RAM) with the previous pack revision: **~200 FPS** at default settings (8-chunk render distance, Fast, no shaders). The current 1.2.1 set is faster than that revision.
* Dedicated-GPU systems (GTX 1650 / RX 6400 class and up) should comfortably exceed **250–400+ FPS** without shaders, and stay above **60–100 FPS** with medium shader packs.

Treat these as order-of-magnitude anchors, not guarantees — driver, Java version, background apps and world matter. See [[Hardware]] for tiers.

## Community performance report

Found a hardware combo we haven't tested? Post a report — on [Discord](https://discord.gg/dkZpFtXXCj) or as a GitHub [discussion/issue](https://github.com/scainetprr/Hydra-Studio-Opti-Modpacks/issues) — using this template:

```markdown
### Hydra OptiPack performance report

- **CPU:**            e.g. AMD Ryzen 5 5600G
- **GPU:**            e.g. Radeon RX Vega 8 (integrated)
- **RAM:**            e.g. 16 GB (4 GB allocated to MC)
- **Storage:**        SSD / HDD
- **OS:**             Windows 11 / Linux
- **Java:**           e.g. Temurin 21
- **MC version:**     e.g. 1.21.1
- **Pack version:**   1.2.1
- **Mods added/removed from default:** none

| Scenario                        | Avg FPS | 1% low |
|---------------------------------|---------|--------|
| Spawn, 12 chunks, no shaders    |         |        |
| Spawn, 24 chunks, no shaders    |         |        |
| Village flyby, 12 chunks        |         |        |
| 12 chunks + shaders (name?)     |         |        |

Notes:  (driver quirks, thermals, settings changed…)
```

Tips for accurate numbers:

* Close browsers/background apps; plug in laptops (thermal throttling).
* Run each scenario ~30 s before recording.
* Report **averages and 1% lows** — averages alone hide stutter.
* State any deviation from the default settings ([[Configurations]]).

See also: [[Hardware]] · [[Troubleshooting]] · [[FAQ]]
