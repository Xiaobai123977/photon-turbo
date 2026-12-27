# Photon Turbo 优化待办清单（TODO）

基于 RTX 5070 Laptop + i9-14900HX（`2560×1600 @ 240Hz`，MC 26.4.1 + Sodium 0.9.4 + Iris 1.12.5 Vulkan 1.4）实测基准整理：
- 当前成果：`极致` `141–144 fps` → `均衡极致` `160 fps`（原生）/ `179 fps`（TAAU，`frameLimiter=0%`）→ `极速高帧` `228–230 fps`（+60%）
- 当前剩余主要瓶颈：`[1] submit ≈ 1.68 ms`（Pass 数量与 Vulkan 提交）、`[2] render ≈ 1.22 ms`（阴影与几何提交）、`[3] frameLimiter ≈ 0.87 ms`

---

## P1：专打 CPU / Vulkan `submit` 与 `render`（目标：稳稳压过 240Hz）

- [ ] **合并 `composite19`（调色）进 `final.fsh`（严格零画质损失，-1 Vulkan Pass）**
  - 涉及节点：`program-composite`、`program-final`、`shader-config`
  - 涉及文件：`shaders/program/c19_color_grading.fsh`、`shaders/program/final.fsh`、`shaders/shaders.properties`
  - 思路：当 `MOTION_BLUR` 与 `FXAA` 均关闭（默认状态）时，直接在 `final.fsh` 内联完成 `c19` 调色并通过 `program.world0/composite19.enabled` 关闭 `composite19`，省掉 1 次 `2560×1600` 全屏读写 + 1 次 Vulkan RenderPass 提交（预计省 `~0.15–0.25 ms`）。
- [ ] **在 `极速高帧 (High FPS)` 中评估关闭 `SH_SKYLIGHT`（-1 Compute Pass）**
  - 涉及节点：`program-deferred`、`shader-config`
  - 涉及文件：`shaders/program/d4a_generate_sky_sh.csh`、`shaders/shaders.properties`
  - 思路：停掉 `program.world0/deferred4_a.enabled` 计算着色器，改用常规天空环境光；需对比日出/日落与洞穴口光照观感是否基本无差。
- [ ] **在 `极速高帧 (High FPS)` 中评估关闭 `ENTITY_SHADOWS` / 缩短 `shadowDistance` 至 `48.0`**
  - 涉及节点：`program-shadow`、`shader-config`
  - 涉及文件：`shaders/shaders.properties`、`shaders/settings.glsl`
  - 思路：进一步压低 `[2] render` 的阴影区块与生物实体提交开销（基地/农场/刷怪塔场景收益更明显），预计可再省 `~0.15–0.30 ms`。
- [ ] **评估关闭 `CLOUD_SHADOWS` 以停掉 `prepare` (`p0_clouds_prep`) Pass（-1 Pass）**
  - 涉及节点：`program-final`（`p0_clouds_prep`）、`shader-config`
  - 涉及文件：`shaders/program/p0_clouds_prep.fsh`、`shaders/shaders.properties`
  - 思路：若地面移动云影在 `极速高帧` 档位感知较弱，可探索按开关禁用 `prepare` 阶段进一步减少 Vulkan `submit`。

---

## P2：进阶渲染与场景专项优化

- [ ] **合并/精简 14 通道 Bloom（`c5`–`c18`）**
  - 涉及节点：`program-composite`、`include-post`
  - 涉及文件：`shaders/program/c5_c10_bloom_downsample.fsh` ～ `c14_c18_bloom_upsample.fsh`、`shaders/shaders.properties`
  - 背景：实测 14 个 Bloom Pass 在 Vulkan 下吃掉了约 `1.14 ms` 的 `[1] submit`（净提帧 +11 fps）。
  - 思路：为 `均衡极致` 提供精简版 6–8 Pass（或 Compute Shader）Bloom，在保留泛光观感的同时收回大部分 Vulkan `submit` 开销。
- [ ] **拆分 `gbuffers_all_translucent.fsh`（20 KB）水面与普通半透明路径**
  - 涉及节点：`program-gbuffers`、`include-surface`
  - 涉及文件：`shaders/program/gbuffers_all_translucent.fsh`
  - 思路：按 `PROGRAM_GBUFFERS_WATER` 拆分，减少非水面半透明对象（玻璃、冰、粒子）的寄存器压力。
- [ ] **评估 MC 26.4+ 独立半透明实体/粒子着色器开关（`USE_SEPARATE_ENTITY_DRAWS`）**
  - 涉及节点：`program-gbuffers`、`shader-config`
  - 涉及文件：`shaders/shaders.properties`、`shaders/settings.glsl`
  - 思路：在实体/粒子密集场景实测开启与合并绘制的 Vulkan Pipeline 切换开销差异。
- [ ] **下界 / 末地 / 洞穴 / PBR 材质包专项实测与调优**
  - 涉及节点：`dimension-nether`、`dimension-end`、`program-gbuffers`
  - 思路：补充非主世界维度与开启 PBR/POM 时的帧率基线，针对性调优水雾、下界雾与 POM 步数。

---

## P3：外部引擎与驱动跟踪（非光影源码层）

- [ ] 关注 **Minecraft 26.4.x + Iris 1.12.x + Sodium 0.9.x** 后续更新，复测 `[1] submit`（当前 `1.54–2.68 ms`）及 `DXGI` 互操作开关的引擎侧提速效果。
- [ ] 测试 **NVIDIA Smooth Motion**（RTX 50 系驱动级插帧）搭配 `均衡极致`（`160–179 fps`、`p99.5 = 162`）锁定 `240Hz` 的实际观感与延迟。
