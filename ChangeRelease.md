# 变更记录 / Release Changelog

本文档记录 OpticsLab 几何与波动光学教学实验室自初代版本至当前版本的已验证功能演进与关键修复记录。  
This document records all verified feature milestones and key fixes of OpticsLab from initial release to the current state.

> **版本号命名规则 / Versioning Convention**:  
> - 当前处于单一版本主线 `v1` 架构（纯单文件 [`optics-lab.html`](./optics-lab.html) 独立交付）；  
> - 完整版本标识格式采用 `v1.<YYMMDDHHMM>`，小数点后 10 位数字记录里程碑归档年月日时分（早期基线统一归档为 `v1.0`）。  
> - OpticsLab follows a single-edition `v1` standalone architecture ([`optics-lab.html`](./optics-lab.html) as the sole deliverable);  
> - Milestone tags use `v1.<YYMMDDHHMM>` timestamps (earlier baseline consolidated under `v1.0`).

---

## [v1.2612012015] - 2026-12-01 20:15

### 5 台光学仪器写实比例重构、写实设备轮廓升级、牛顿调焦与单反成像修复 / Realistic-Proportion Instrument Rework, Cutaway Outlines, Newtonian Focusing & SLR Finder Fix
- **全系列写实几何比例与解剖级眼球轮廓 / Realistic Proportions & Anatomical Eyeball Cutaway (`drawEyeOutline`)**
  1. 统一将 5 台实体光学器材（开普勒望远镜、伽利略望远镜、牛顿望远镜、复式显微镜、单反五棱镜）的人眼晶状体口径收紧至真实相对比例 **`3.0 cm`**、视网膜光屏收紧至 **`2.6 cm`**（严格小于眼瞳以彻底消除边缘光线绕过晶状体直射视网膜造成的假虚斑）、眼点距收紧至 **`2.0 \~ 2.2 cm`**、眼球前后径设于 **`2.8 cm`**；望远镜与单反物体移至远端，复式显微镜标本紧贴物镜前 **`4.5 cm`**。
  2. 全面升级 [`drawInstrumentOutlines()`](./optics-lab.html#L3296-L3505) 与 `drawEyeOutline()`：眼球新增前突角膜弧、完整巩膜、上下虹膜光阑、视网膜后视神经柱及目镜贴合眼杯；望远镜增设遮光罩与阶梯调焦筒，牛顿式补充前口加强圈、主镜尾座与副镜蜘蛛架，显微镜升级中央留孔载物台与下方 C 形支架臂，单反重构紧凑卡口反光镜箱与镜头遮光罩。
  1. Standardized all 5 optical instruments (Keplerian, Galilean, Newtonian, Compound Microscope, SLR Pentaprism) to realistic proportions: **`3.0 cm`** eye lens, **`2.6 cm`** retina (preventing marginal ray bypass), **`2.0 \~ 2.2 cm`** eye relief, and **`2.8 cm`** eyeball depth, with distant targets for telescopes/SLR and tight **`4.5 cm`** working distance for the microscope specimen.
  2. Upgraded `drawInstrumentOutlines()` and `drawEyeOutline()`: added protruding cornea dome, full sclera globe, iris diaphragm ticks, optic nerve stub, and eyecup collar alongside instrument-specific dew shields, stepped focusers, OTA/spider mounts, holed specimen stage with C-arm stand, and compact SLR mirror box/lens hood cutaways.

- **牛顿反射式望远镜消除有限共轭模糊与晶状体真调焦响应 / Newtonian Crisp Focus & Live Eye-Lens Accomodation**
  1. 将牛顿预设物距推远至 `x = -75 cm`（`u₁ = 89 cm`），优化 45° 副镜定位（`x = 3.5 cm`）与侧目镜焦距（`f₂ = 3.5 cm`），彻底消除有限共轭抛物面慧差，使默认 `f_eye = 2.8 cm` 下达到极锐利成像（`tipSpread = 0.0173 cm < 0.04 cm`，对应 `0 px` 模糊）。
  2. 验证晶状体 `2.2 \~ 3.5 cm` 调焦区间灵敏度：将 `f_eye` 偏调至 `2.4 cm` 或 `3.2 cm` 时，`tipSpread` 迅速扩展至 `0.29 cm` / `0.25 cm`，在监视器上直观再现清/虚对焦过渡。
  1. Moved Newtonian target to `x = -75 cm` (`u₁ = 89 cm`) with optimized diagonal (`x = 3.5 cm`) and side eyepiece (`f₂ = 3.5 cm`), eliminating finite-conjugate coma so nominal `f_eye = 2.8 cm` renders a razor-sharp image (`tipSpread = 0.0173 cm < 0.04 cm`, `0 px` blur).
  2. Tuned and verified `f_eye` accommodation (`2.2 \~ 3.5 cm`): detuning to `2.4 cm` or `3.2 cm` expands `tipSpread` to `0.29 cm` / `0.25 cm` for unmistakable focus/defocus feedback on the retina monitor.

- **单反五棱镜取景器高大等比「F」像与场镜收束 / SLR Compact Pentaprism, Fresnel Condenser & Monitor Auto-Scaling Fix**
  1. 紧凑化 [`getSLRPentaprismGeometry()`](./optics-lab.html#L998-L1012)（`W = 4.8 cm, yB = 2.5 cm`），并在对焦屏平面加入真实单反**菲涅耳场镜（`f = 4.0 cm`）**收束离轴光线，确保全部 `5/5` 边缘光线顺利通过 `3.0 cm` 眼瞳并在视网膜形成高大清晰正立「F」（`|vTip| = 0.339 cm, tipSpread = 0`）。
  2. 同步修正 `computeMonitorViewport`（半视场下限由 `1.1 cm` 调优至 `0.38 cm`）与 `renderScreenCanvas`（最小宽度下限由 `20 px` 调整为 `8 px`、最小笔划 `2.8 px`），消除小尺寸物像被拉扁变形问题。
  3. 同步更新 `verify_physics.mjs` Test 17 并通过全部 **17/17 项自动化回归断言**。
  1. Compacted `getSLRPentaprismGeometry()` (`W = 4.8 cm, yB = 2.5 cm`) and added a realistic focusing-screen **Fresnel condenser lens (`f = 4.0 cm`)** to steer off-axis tip bundles cleanly through the `3.0 cm` eye lens (`5/5` hits, `|vTip| = 0.339 cm`, `tipSpread = 0`).
  2. Refined `computeMonitorViewport()` (`viewHalfCm` min floor lowered from `1.1` to `0.38 cm`) and `renderScreenCanvas()` (`wPx` min `8 px`, `strokeT` min `2.8 px`) to prevent squashed small-scale "F" rendering, verified across **17/17 PASS** in `verify_physics.mjs`.

---

## [v1.3] - 2026-12-01

### 新增 5 台实体光学器材预设与人眼视网膜光屏监测闭环 / Initial 5 Instrument Presets & Eye Retina Screen Imaging
- **双组分组预设下拉菜单与器材安全锁定机制 (`instrumentLocked`)**
  1. 将预设菜单重构为 `<optgroup>` 双分组结构：**「基础光学实验 1\~8」**与**「光学仪器与实体设备 9\~13」**，首次引入开普勒望远镜、伽利略望远镜、牛顿反射式望远镜、复式显微镜与单反相机五棱镜取景器。
  2. 引入元件级 `instRule` 约束规则：开启实体器材锁定模式时固定各镜片光学共轴位置并限定合法调节范围，防止误拖毁坏复杂折叠光路。
  3. 为 5 台仪器接入 `eyeLens` 与带有 `isRetina: true` 标记的视网膜光屏，并在正方形光屏监视器中实现**人眼大脑视觉正像矫正**，直观区分望远镜/显微镜倒立像与伽利略/单反正立取景像。
  1. Reorganized preset selector into `<optgroup>` groups (Basic Optics 1\~8 & Optical Instruments 9\~13), introducing Keplerian, Galilean, Newtonian, Compound Microscope, and SLR Pentaprism presets.
  2. Added per-element `instRule` constraints under `instrumentLocked` mode to protect coaxial alignment while providing safe focal/object adjustment ranges.
  3. Equipped all 5 instruments with `eyeLens -> retina screen (isRetina: true)` plus brain-rectified upright/inverted "F" rendering inside the live screen monitor.

---

## [v1.2] - 2026-12-01

### 连续光谱临界角 TIR 二分逼近与截断边缘光晕溢出 / Continuous Spectrum Partial-TIR Bisection & Truncated Edge Glow
- **部分全反射波段精修与物理泛光 / Partial-TIR Wavelength Subdivision & Feathered Glow**
  1. 针对白光经过三棱镜、厚透镜及多级球内反射发生的**临界波长分裂（Partial-TIR split）**，当相邻采样波长分支路径不同时自动触发 `5+3` 步波段细化采样与 `3` 次二分逼近锁定临界波长 $\lambda_c$。
  2. 引入随入射角逼近临界角时的 **Fresnel 透射能量衰减系数**，避免被 TIR 截断的光谱带出现生硬黑切。
  3. 对因几何遮挡或全反射而起止波长未达 `400 \~ 700 nm` 边界的光谱分支，在截断边缘沿邻近波长梯度方向额外绘制低透明度渐变泛光（`glowBands`），并补充 Test 16 断言（覆盖无截断棱镜零泛光、厚透镜 `~483.8 nm` 单次分裂与球内 5 次反弹 `~418.8 nm` 多级分裂）。
  1. Implemented `5+3` subdivision and 3-step bisection around partial-TIR critical wavelengths $\lambda_c$ when spectral neighbors diverge across transmission and internal reflection branches.
  2. Added Fresnel transmittance attenuation toward grazing/critical thresholds to eliminate harsh cutoffs.
  3. Added tapered boundary glow (`glowBands`) on TIR-truncated spectral edges along local dispersion gradients, verified via Test 16 across non-split prisms, single-split thick lenses (`~483.8 nm`), and multi-bounce spheres (`~418.8 nm`).

---

## [v1.1] - 2026-12-01

### 正圆球透镜精确闭合、厚透镜非球面支持与抛物面反射镜 / Exact Ball Lens Closure, Aspheric Thick Lenses & Parabolic Mirrors
- **正圆球透镜 (`ballLock`) 与非球面厚透镜（抛物面 / 双曲面）/ Ball Lens & Aspheric Profiles**
  1. 扩充厚透镜参数调节范围并新增**锁定正圆球 (`ballLock`)**：自动联动 $R_2 = -R_1$、$d = \text{口径} = 2R_1$；在全圆球模式下改用圆心角跨度覆盖（而非有限弦高插值或矩形边界截取），彻底消除上下顶点处的水平折线段与近掠射边界虚假全反射（Test 13 & Test 15 验证）。
  2. 为 `thick_lens` 增加**球面 / 抛物面 / 双曲面**三种面型选项及矢高精确求根求解，清晰展示双曲面消球差聚焦 vs 抛物面负球差特性（Test 14 验证）。
  3. 为 `spherical_mirror` 新增**抛物面镜**切换复选框（$u = -v^2/(4f)$），使预设 7「凹面反射镜聚焦」与牛顿望远镜主镜能够对任意高度平行光零球差汇聚（Test 12 验证）。
  1. Expanded thick-lens parameter ranges and added **Ball Lens Lock (`ballLock`)** syncing $R_2 = -R_1$ and $d = \text{aperture} = 2R_1$, replacing chord clipping with true angular-span intersection to eliminate polar flat segments and grazing TIR glitches (Tests 13 & 15).
  2. Added **Spherical / Parabolic / Hyperbolic** surface modes with high-precision root finding to `thick_lens` (Test 14).
  3. Added toggleable **Parabolic Mirror** ($u = -v^2/(4f)$) support to `spherical_mirror`, enabling aberration-free convergence in Preset 7 and the Newtonian primary (Test 12).

---

## [v1.0] - Initial Baseline

### OpticsLab 初代单文件仿真平台建立 / Initial Standalone Geometric & Wave Optics Platform
- **单文件离线核心引擎与基础 8 预设 / Single-File Engine & 8 Classic Experiments**
  1. 完成零外部依赖单文件 [`optics-lab.html`](./optics-lab.html) 架构、Dark/Light 主题与 `EN / 中` 实时双语词典。
  2. 实现 16 类几何光学与波动光学元件求交、矢量 Snell 定律与连续光谱带（`dispersionBands`）、虚像反向延长线聚类、杨氏双缝干涉强度计算，内置预设 1\~8。
  3. 实现交互画布、直尺与量角器测量工具、高斯公式定量遥测面板及支持 Auto-Fit 与「F」字像拟合的正方形实时光屏监视器（Tests 1\~11 验证）。
  1. Established the zero-dependency standalone `optics-lab.html` architecture, Dark/Light themes, and instant `EN / 中` localization.
  2. Implemented ray tracing across 16 optical/wave element types with Cauchy dispersion bands, virtual ray clustering, Young's double-slit intensity distribution, and Classic Presets 1\~8.
  3. Delivered interactive ruler & protractor overlays, Gaussian telemetry panel, and live square screen monitor with Auto-Fit "F" image fitting (Tests 1\~11).
