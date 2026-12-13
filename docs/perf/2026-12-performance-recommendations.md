# Performance results and fix recommendations (December 2026)

**Contents:** Summary · How this was measured · Results · Ranked recommendations · Harness fixes · What still needs real hardware · Raw data

Measured at `be8a37e` (tag `v1.0.0`, `main` HEAD on 2026-12-12), with the hero portrait on the first plate. This file changes no code. It takes into account the hero-throughout decision: the hero stays on all 54 plates and the donor anatomy is warped to fit it, so the hero can't be deferred or skipped on deep links or on the Mid tier.

> **Every timing in this file comes from a cloud VM with software rendering** (headless Chromium 158 with SwiftShader, 4 vCPU, no GPU). Timings are **not representative of real GPUs or devices**. Byte counts, triangle counts and texture sizes do not depend on the machine and can be relied on.

## Summary

- **Cold load is 57.46 MB before the first plate settles**, against the plan's 8 MB budget and 5.2 to 5.6 MB before the hero. The hero's five files are 50.35 MB of it.
- **On an emulated 50 Mbps link the scene became interactive at 11.3 s** (budget 3 s; 1.6 to 2.0 s before the hero). About 9 s of that is the transfer itself at 50 Mbps, so it is network-bound and not a software-rendering artefact.
- **The hero's hair alone is about 1.13 million vertices and 986,000 triangles**, about 66 MB of GPU memory, and the hero mesh sends about 3.4 million vertices through the vertex shader per render pass.
- **The four hero maps are 4096 × 4096 WebP.** Decoded to RGBA8 with mipmaps they need an estimated 357 MB of GPU memory, more than the plan's 300 MB mobile limit before any geometry. The plan budgets 2K maps on High and 1K on Mid.
- **Frame pacing could not be measured in the cloud.** The repo's own Mid run hit its 30-minute limit after reaching only the first plate; a time-boxed walk ran at about 5 fps in software. The frame-time numbers must come from a real GPU.

## How this was measured

- **Environment:** cloud Ubuntu 24.04 VM, 4 vCPU, 15 GB RAM, no GPU. Node 24.24.0, `npm ci`, `npm run build` (both pass).
- **Browser:** Chromium 158.0.8127.0 from the `@sparticuz/chromium` npm package, headless, with SwiftShader for Vulkan, WebGPU (adapter `google`/`swiftshader`) and WebGL2 (ANGLE on SwiftShader). Google Chrome and Playwright's own browser downloads were not reachable from this VM, so the repo's `channel: 'chrome'`, headed setup could not be used as is; Firefox could not be installed either.
- **Repo harness:** `tools/capture/tests/perf.spec.ts` was run unchanged through a scratch Playwright config that only swapped the browser (executable path, headless) and reused an already-running preview server. Results were written to a scratch clone, never over `docs/perf/`.
- **Time-boxed measurements:** small scripts (kept with the raw data, not in this PR) that repeat the perf spec's cold load and its 22 px wheel walk with a time limit.

## Results

### Cold load (bytes are machine-independent)

| Configuration | Transferred | Scene interactive (`atlas:ready`) | First plate converged |
|---|---|---|---|
| Mid, WebGL2, 50 Mbps / 20 ms, cache off | 57.46 MB | 11.3 s | 16.4 s |
| Mid, WebGL2, no throttle | 57.46 MB | 2.4 s | 7.2 s |
| High, WebGL2, no throttle | 57.46 MB | 2.3 s | 267 s (software) |
| High, WebGPU, no throttle | 57.46 MB | 1.9 s | 478 s (software) |
| Pre-hero baseline (RTX 3070, 50 Mbps) | 5.17 to 5.61 MB | 1.63 to 2.03 s | 8.4 to 9.8 s |

Converged times on High are dominated by software rendering of TRAA and AO and are not meaningful as device numbers. They do show the High pipeline's per-frame cost is far above Mid's, which matters for the shader-build item below.

### What the 57.46 MB is

| File | Transferred | Notes |
|---|---|---|
| `assets/anatomy/hero.glb` | 26.16 MB | meshopt + quantized. Hair 986,244 triangles / 1,127,136 vertices (~65.9 MB GPU); skin 157,454 triangles (~5.7 MB GPU); eyes ~2,200 triangles. |
| `assets/anatomy/hero_normal.webp` | 17.51 MB | 4096 × 4096 |
| `assets/anatomy/slice.glb` | 6.58 MB | 66 meshes, ~707,000 triangles (~14.9 MB GPU). Still carries `portrait_hair` (~2.1 MB GPU), `portrait_scalp`, the shell `hair` and the fitted MakeHuman `skin` (133,026 triangles). Pre-hero GLB was 4.58 MB. |
| `assets/anatomy/hero_orm.webp` | 6.05 MB | 4096 × 4096 |
| `assets/anatomy/hero_albedo.webp` | 0.41 MB | 4096 × 4096 |
| `assets/anatomy/hero_albedo_fit.webp` | 0.22 MB | 4096 × 4096 |
| JavaScript, HTML, CSS, first figure, CT image | about 0.55 MB | served compressed |

Triangle totals against the plan's budgets: the hero plus the slice are about 1.85 million triangles on every tier. The plan allows 2.5 million on High and **1 million on Mid**.

GPU memory estimate (textures as uncompressed RGBA8 with mipmaps, meshes from glTF-Transform's per-mesh size): maps ~357 MB, hero meshes ~72 MB, slice ~15 MB, about **444 MB** before render targets, against **300 MB** on mobile. This is an estimate from asset sizes, not a measurement.

### Frame pacing and hitches

| Run | Outcome |
|---|---|
| Repo `npm run perf`, Mid (WebGL2, CPU 4×) | Timed out at its 30-minute limit with no result; the walk needs ~2,770 wheel steps and managed about one every 5 s. |
| Time-boxed walk, Mid, CPU 4×, 240 s | 1,122 of 60,938 px, still on plate 1; median 167 ms, ~6 fps. |
| Time-boxed walk, Mid, no throttle, 300 s | 1,320 px, reached plate 2; median 217 ms, ~4.6 fps. |
| Repo cold-load test (High, WebGPU) | Timed out waiting 120 s for convergence (software High takes ~8 min). |
| `npm run hitch` | Not run: it needs the same full walks, twice, on High. |

None of these numbers say anything about real devices. They confirm only that frame timing can't be done with software rendering.

### Capture suite (functional, light subset)

Passed: axe on the static tier, `/method/`, `/credits/`, `/glossary/`; the static tier test (every plate has its figure and description). Failed: static fallback figure capture, which waits 90 s for High-tier convergence. The full capture suite and the Firefox pass were not run.

## Ranked recommendations

Ordered by expected gain for the effort, with the hero-throughout plan (phase H4, "Size and speed") in mind. Gains are estimates from the asset numbers above.

1. **Hero maps to KTX2 at 2048 (High) and 1024 (Mid).** Evidence: 24.2 MB of the payload and ~357 MB estimated GPU memory are the four 4096 maps; the plan budgets 2K on High and 1K on Mid. UASTC for the normal map, ETC1S for albedo, `albedo_fit` and ORM, as plan H4 says. Expected gain: roughly 20 MB less transfer and GPU texture memory down by an order of magnitude, since KTX2 stays compressed on the GPU (about 1 byte per pixel or less, versus 4). Independent of the warp, so it can be done before H0's look test; check the look on the opening and plate 41 close-ups.
2. **Rebuild the hair to a budget, with a Mid variant.** Evidence: 26.16 MB `hero.glb`, almost all hair; ~1.13M vertices, ~66 MB GPU, 3.4M vertices per render pass, and 1.85M triangles total on Mid against a 1M budget. Plan H4's target (about 2 MB, fewer and wider strands, fewer points per strand) would cut about 24 MB of transfer and most of the vertex load. Do it with the H3 groom work, because strands near the flap and the facelift incision need handling there anyway; agree the vertex budget per tier first so H3 builds to it.
3. **Strip portrait-only data and the shell hair from `slice.glb`.** Evidence: `portrait_hair`, `portrait_scalp`, shell `hair` and the fitted `skin` are still in the 6.58 MB slice (plan says 1.70 MB is portrait-only). Expected gain: about 1.7 MB transfer, a few MB of GPU memory, and fewer skin shader variants (audit P2-12). Plan H1 retires these; it costs little and can go first.
4. **Measure the first-plate shader build with the hero.** Pre-hero it was about 5 s of the 8 to 10 s convergence on the RTX 3070, and the hero adds skin, eyes and hair materials. In software, High took 4 to 8 minutes to converge versus 7 s on Mid. That is not a device number, but it points at the High pipeline and the new materials. Run `node tools/capture/coldload.mjs` on the PC; if long tasks after ready grow, compile hero materials during the download (three's async compile) and merge material variants.
5. **Decide the payload budget with numbers after 1 to 3.** Pre-hero anatomy was 4.58 MB; plan says ~4.9 MB once portrait data is gone. Adding a 2 MB hair and three to four KTX2 maps will probably land around or above 8 MB; this is a projection, not a measurement. If it is over, plan H4 already leaves Matt the choice between streaming a lighter first hero and raising the budget. Text and the static figure already show at about 0.5 MB, which keeps the page readable while the hero loads.
6. **Fix the perf harness before the H5 revalidation** (next section), so the H5 numbers are trustworthy and comparable.

## Harness fixes

These came up while running the harness in a fresh environment. They match or extend audit finding P2-1.

- **`record()` merges into the existing `m5-report.json`** and stamps a hard-coded header (`gpu: 'NVIDIA GeForce RTX 3070 (driver 617.14)'`, `browser: 'Chrome (Playwright channel "chrome")'`). On any other machine the report would be mislabelled and could mix old and new sections. Start a fresh report per run and read the adapter and renderer from the page (`requestAdapter().info`, `WEBGL_debug_renderer_info`) and the browser version from Playwright.
- **`afterAll` throws `ENOENT` when no test recorded a result**, which adds a second, misleading error to every failed run. Skip the comparison when there is no report.
- **The walk can't finish on slow hardware.** A full walk is ~2,770 wheel steps inside a single 30-minute test, after a 90 to 120 s convergence wait. Add a sampled mode (for example a fixed set of transitions, or a time box that records how far it got) so slower devices report something.
- **Browser choice is hard-coded** (`channel: 'chrome'`, `headless: false`). Allowing an executable path and headless mode from the environment lets CI or a cloud run do the payload and functional subsets.
- **Split payload from frame timing.** The cold-load bytes test needs no GPU but sits in the same spec and waits for High-tier convergence; as its own test on Mid it runs anywhere in seconds.
- **`astro preview` under Playwright's `webServer`:** in this VM, Astro 7.3.5 started the preview server in the background and returned at once, so Playwright reported "Process from config.webServer exited early". Reusing an already-running server worked around it. Worth a check on the PC and in any CI.

## What still needs real hardware

- `npm run perf` and `npm run hitch` on the RTX 3070 PC, at HEAD, with the hero: High at 1600 × 1000 and 1440p, Mid on WebGL2 with CPU 4×, and the hitch detector. Compare with `baseline.json`.
- `node tools/capture/uncapped.mjs` for GPU headroom, including Mid, which has no uncapped run yet.
- `node tools/capture/coldload.mjs` for the shader-build cost (item 4).
- GPU memory after a full read-through, on Chrome's task manager or `about:gpu`.
- The plan's Mid targets: an iPhone 13 class and a Pixel 7 class phone, an Iris Xe class laptop, Safari on macOS and iOS, and a 4G cold load.
- The full capture suite and the Firefox pass.

## Raw data

The cloud run's JSON, logs, `gltf-transform inspect` output and the scratch scripts are kept outside the repo, with the project's notes. None of them is committed here.
