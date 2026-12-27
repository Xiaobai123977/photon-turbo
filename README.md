> [!IMPORTANT]
> **Derivative Notice / 衍生改版声明**
>
> This repository is a **free, non-commercial performance-optimized fork** of **[Photon Shaders](https://github.com/sixthsurge/photon)** by **Benjamin Stott ("SixthSurge")**.
> All original rights and copyright belong to SixthSurge; this repository retains the original [LICENSE](LICENSE) verbatim and is **NOT** affiliated with the original author and **MUST NOT** be redistributed on Modrinth, CurseForge, or any monetized platform.
>
> ### What's Changed / 具体优化变更
> All original profiles (`Low` / `Medium` / `High` / `Ultra`) remain visually unchanged. Two new opt-in profiles and a dedicated **Performance Turbo (`性能优化`)** submenu were added:
> 1. **Sky Early-Out (Zero Loss)** (`shaders/program/d4_deferred_shading.fsh`): Moves `gbuffer0` / `overlay` / `gbuffer1` fetches inside the terrain branch so sky pixels skip wasted full-screen texture reads.
> 2. **Balanced Volumetric Clouds (`TURBO_CLOUDS_OPT`)** (`shaders/include/sky/clouds/{cumulus,altocumulus,cumulus_congestus}.glsl`): Keeps dual-Worley primary cloud edges while skipping high-frequency 3D Worley noise inside optical-depth lighting/ambient loops, reduces lighting steps (`6→4`) with distance-preserving `step_growth = 2.71`, trims multi-scattering octaves (`8→5`), and trims redundant primary steps (`40/20 → 20/12`) with `0.085` early transmittance cutoff.
> 3. **Balanced Lighting, Shadows & SSR (`TURBO_LIGHTING_OPT`)** (`shaders/include/lighting/{shadows/pcss.glsl,shadows/ssrt.glsl,specular_lighting.glsl}`): Adds mathematically exact early return on `weight == 0.0` before the 3×3 colored shadow blur, reduces `blocker_search` (`3→2`) and PCF taps by 50% (relying on TAA blue-noise convergence), uses 1-ray temporally accumulated rough SSR when TAA is on, and trims distant SSRT steps beyond 96 blocks.
> 4. **Volumetric Fog Optimization (`TURBO_FOG_OPT`)** (`shaders/include/fog/overworld/raymarched.glsl`): Halves volumetric air-fog raymarch steps with automatic step-length normalization and adds `< 1e-3` transmittance early-out.
>
> ### New Profiles Comparison / 两个新增档位对比
>
> | Feature / Option | `Ultra Turbo` (`均衡极致`) | `High FPS` (`极速高帧`) |
> | :--- | :--- | :--- |
> | **Goal** | Keep 100% of Ultra features while cutting redundant GPU/shadow work | Cut high-cost/low-ROI hogs while preserving hero visuals for 240Hz |
> | **Shadow Map / Distance** | `1536²` / `80` blocks | `1024²` / `64` blocks |
> | **Shadows** | PCF + Shadow Color + VPS + SSRT + Entity & Block Entity Shadows | Soft PCF + Entity Shadows (Shadow Color / VPS / SSRT / Block Entities off) |
> | **Colored Lights (LPV)** | **ON** (`VOXEL_VOLUME_SIZE=64`, -87.5% voxels) | **OFF** |
> | **Clouds** | All layers ON + `TURBO_CLOUDS_OPT` | Hero **Cumulus** ON + `TURBO_CLOUDS_OPT` (secondary layers & crepuscular rays off) |
> | **Water & Reflections** | SSR + Water Waves (2 iters) + Parallax + Caustics | SSR + Water Waves (2 iters) (Parallax & Caustics off) |
> | **Fog & AO** | VL + Colored Light Shafts (`TURBO_FOG_OPT`) + GTAO (1 slice) | VL (`TURBO_FOG_OPT`, colored shafts off) + SSAO (6 steps) |
> | **Bloom (14 passes)** | **ON** | **OFF** (toggleable in `Performance Turbo` menu) |
>
> ### Benchmark Results / 实测数据
> **Test Rig**: Intel Core i9-14900HX + RTX 5070 Laptop GPU (`2560×1600 @ 240Hz`, 1.00× native), Minecraft 26.4.1 (Fabric) + Sodium 0.9.4 + Iris 1.12.5 (**Vulkan 1.4.357**), fixed river + mountain scene (`XYZ 171.8 / 75 / 87`, facing west `92° / 9°`).
>
> | Profile | `p50` FPS | `p98` / `p99.5` FPS | Shadow Sections | Notes |
> | :--- | :---: | :---: | :---: | :--- |
> | Vanilla `photon_v1.4` (`Ultra`, native 2.5K) | `141–144` | `42 / 32` | `751–810` | Baseline (`frameLimiter ≈ 46%`) |
> | Vanilla `photon_v1.4` (`Ultra + TAAU`) | `166` | `146 / 114` | `810` | `frameLimiter = 51.7%` |
> | **`Ultra Turbo` (native 2.5K)** | **`160`** | **`146 / 125`** | **`326`** | **All Ultra features kept (+13%, ~4× higher 0.5% low)** |
> | **`Ultra Turbo + TAAU`** | **`179`** | **`171 / 162`** | **`327`** | **`frameLimiter = 0.00%` (GPU bottleneck eliminated)** |
> | `Ultra Turbo + TAAU + Bloom OFF` | `190` | `177 / 169` | `326` | Saves ~1.14 ms Vulkan `submit` |
> | **`High FPS`** | **`228–230`** | — | **`355`** | **+60% over Vanilla Ultra, near 240Hz cap** |

<br><br>

<h1 align = "center">Photon Shaders</h1>

<p align = "center">A gameplay-focused shader pack for Minecraft</p>

![Screenshot](docs/images/rainbow.png)

## Acknowledgments

* Menu translations: 
  * [NakiriRuri](https://github.com/NakiriRuri) and [OrzMiku](https://github.com/Orzmiku) - Chinese Simplified (China; Mandarin)
  * [ChunghwaMC](https://github.com/ChunghwaMC) - Chinese Traditional (Taiwan; Mandarin)
  * [Jmayk](https://github.com/Jmayk-dev) - Italian
  * [Timtaran](https://github.com/Timtaran) - Russian
  * [shihyeon](https://github.com/shihyeon) - Korean
  * [DVRKHz](https://github.com/DVRKHz) - Spanish
  * [Patatagod69](https://github.com/PatataNL) - Dutch
  * sincerity - Estonian
  * [Theuska](https://github.com/Theuska) - Brazilian Portuguese
  * [FourthEcho](https://github.com/FourthEcho) - German
* [Emin](https://github.com/EminGT) - Shadow bias method from [Complementary Reimagined](https://www.complementary.dev/shaders/) (fully fixes peter panning and light leaking underground!)
* [DrDesten](https://github.com/DrDesten) - Depth tolerance calculation for SSR (helps to prevent false reflections)
* [Essentuan](https://github.com/Essentuan) - Photonics mod support
* [Jessie](https://github.com/Jessie-LC) - f0 and f82 values for labPBR hardcoded metals
* [Sledgehammer Games](https://www.sledgehammergames.com/) - Bloom downsampling method used in Call of Duty Advanced Warfare (described [here](http://www.iryoku.com/next-generation-post-processing-in-call-of-duty-advanced-warfare))
* http://momentsingrapics.de/ - Blue noise texture
* [NASA Scientific Visualization Studio](https://svs.gsfc.nasa.gov/4851) - Galaxy image

## Installation

* Photon can be used with [Iris](https://irisshaders.dev/download) (recommended) or [OptiFine](https://optifine.net/home)
* Iris is a modern shader loader with far better performance, mod compatibility and developer features than OptiFine. Some features (Colored Lighting) will only work on Iris
* Once you have your preferred shader loader installed, simply place the downloaded zip file in your `.minecraft/shaderpacks` folder

### Downloads
* [Releases](https://modrinth.com/shader/photon-shader/versions) (recommended)
* [Lastest commit](https://github.com/sixthsurge/photon/archive/refs/heads/main.zip)

## Features
* Fully revamped sky, lighting and water 
* Detailed clouds with many layers and cloud types
* Immersive weather system providing different skies each day
* Voxel-based colored lighting (enabled with Ultra profile, requires Iris)
* Screen-space reflections
* Volumetric fog
* Soft shadows with variable-size penumbras
* Detailed ambient occlusion (GTAO)
* Camera effects: bloom, depth of field, motion blur
* Much improved image quality with TAA, FXAA and CAS
* Advanced temporal upscaling (disabled by default) for low end devices
* Extensive settings menu allowing you to customize every aspect of the shader
* Full labPBR resource pack support

## Compatibility
### GPU vendors
* Nvidia 
* AMD 
* Intel 
* **_NOT_** Apple Metal
  * You may be able to get the shader pack to work by disabling some settings: try _SH Skylight_ and _Colored Shadows_.
### Shader loaders
* Iris - version 1.5 and above
* OptiFine - on Minecraft 1.16.5 and above
### Special mod support
* [Distant Horizons](https://www.curseforge.com/minecraft/mc-mods/distant-horizons)
* [Voxy](https://modrinth.com/mod/voxy)
* [Photonics](https://modrinth.com/mod/photonics)

## Showcase videos

<div align = "center">
	<a href="http://www.youtube.com/watch?feature=player_embedded&v=vxE_CVeU8Rs" target="_blank"><img src="http://img.youtube.com/vi/vxE_CVeU8Rs/0.jpg" border="0"/></a>
	<p> by iambeen
	<br><br>
</div>

<div align = "center">
	<a href="http://www.youtube.com/watch?feature=player_embedded&v=gMLFZMBK-ZQ" target="_blank"><img src="http://img.youtube.com/vi/gMLFZMBK-ZQ/0.jpg" border="0"/></a>
	<p> by CosmicNexus
	<br><br>
</div>

<div align = "center">
	<a href="http://www.youtube.com/watch?feature=player_embedded&v=_aSmM7jg9Nw" target="_blank"><img src="http://img.youtube.com/vi/_aSmM7jg9Nw/0.jpg" border="0"/></a>
	<p> by VIPUL
	<br><br>
</div>

## Community

- For questions, suggestions and news regarding this shader pack, head to my [discord server](https://discord.gg/ngEW66HScd)
- You can also [give me money](https://ko-fi.com/sixthsurge) if you want to 
