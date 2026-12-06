# OpticsLab 🔬

> **纯前端、100% 离线单文件 2D / 2.5D 几何与波动光学互动教学实验室**  
> **A Pure Client-Side, 100% Offline Standalone 2D / 2.5D Geometric & Wave Optics Teaching Lab**  
> HTML5 Canvas 2D + Three.js WebGL 2.5D 融合驱动 • 零外部依赖 • 单文件便携式交付  
> Powered by HTML5 Canvas 2D + Three.js WebGL 2.5D • Zero External Dependency • Single-File Portable Deliverable

---

## 🌟 核心特色与物理亮点 / Key Highlights & Physics Capabilities

### 1. 🌈 真实 Snell 定律、柯西色散与临界角边缘光晕 / Exact Snell Tracing, Cauchy Dispersion & Critical-Angle Glow
- **全光谱柯西色散求解 (`400 \~ 700 nm`)**：棱镜、直角棱镜、平行玻璃砖及厚透镜均按界面几何求交并执行矢量 Snell 定律与柯西色散公式 $n(\lambda)$（支持折射率 $n_d$、阿贝数 $V_d$ 连续调节及水、海水、亚克力、普通玻璃、铅玻璃一键预设）。  
  **Full-Spectrum Cauchy Dispersion (`400 \~ 700 nm`)**: Prisms, right-angle prisms, glass slabs, and thick lenses perform exact surface-by-surface vector Snell intersection and Cauchy dispersion $n(\lambda)$, with tunable $n_d$, Abbe number $V_d$, and presets for Water, Seawater, Acrylic, Crown Glass, and Lead Glass.
- **部分全反射（Partial-TIR）区间二分与连续光谱渲染**：当白光束在临界波长 $\lambda_c$ 处分裂为透射支与全反射支时，追迹引擎自动执行 `5+3` 区间加密采样与 `3` 步二分逼近精准定位 $\lambda_c$，叠加 Fresnel 能量透射衰减，并在被 TIR 截断的光谱边界渲染物理连续的光晕泛光（Truncated Edge Glow）。  
  **Partial-TIR Bisection & Continuous Spectral Feathering**: When a white beam splits at a critical wavelength $\lambda_c$ between refraction and total internal reflection, the engine performs `5+3` subdivision and 3-step bisection to pinpoint $\lambda_c$, attenuates Fresnel transmittance, and renders feathered glow along truncated spectral edges.

### 2. 🔍 真实球面/非球面厚透镜与正圆球透镜闭合 / Real Thick Lenses, Aspherics & Exact Sphere Closure
- **三种真实光学面型切换**：厚透镜支持**球面（Spherical）**、**抛物面（Parabolic）**与**双曲面（Hyperbolic）**三种界面曲率方程，直观对比球差焦散、抛物面负球差与双曲面消球差精确聚焦。  
  **Three True Surface Profiles**: Thick lenses support **Spherical**, **Parabolic**, and **Hyperbolic** surface sag profiles for direct comparison of spherical caustic aberration vs. aberration-free hyperbolic focusing.
- **正圆球透镜闭环锁定 (`ballLock`)**：支持一键切换正圆球透镜（锁定 $R_2 = -R_1$、中心厚度 $d = \text{口径} = 2R_1$），采用圆心角覆盖区间求交消除极点附近平坦端面与虚假全反射，近掠射入射（例如 $84.8^\circ \to 35.2^\circ$）在球内形成对称多边形内接全反射星芒路径。  
  **Exact Ball Lens Closure (`ballLock`)**: One-click ball-lens mode ($R_2 = -R_1$, $d = \text{aperture} = 2R_1$) uses angular-arc intersection to eliminate flat rim artifacts near the poles and render clean grazing TIR polygonal trajectories inside the sphere.
- **反射镜面型对比**：凹/凸面镜支持一键在普通球面（$f \approx R/2$ 近轴近似、宽光束形成焦散曲线）与理想抛物面（$u = -v^2/(4f)$ 零球差聚焦）之间切换对比。  
  **Spherical vs. Parabolic Mirror**: Toggles smoothly between spherical mirrors (showing caustic foreshortening on wide beams) and parabolic mirrors ($u = -v^2/(4f)$ aberration-free focusing).

### 3. 🔭 14 个教学实验与写实比例光学仪器预设 / 14 Teaching Presets & Realistic Instrument Cutaways
- **9 个经典物理实验预设（Basic Optics 1\~9）**：涵盖凸透镜成像规律、遮挡半边透镜成像之谜、三棱镜色散与最小偏向角、全反射与直角棱镜、厚透镜球差与色差、平行玻璃砖侧移定量验证、凹面反射镜焦散 vs 抛物面、杨氏双缝干涉与彩色条纹，以及**液面折射与视深虚像（支持自由拖拽水下/水上物体与刚体人眼、体验水面全反射盲区）**。  
  **9 Classic Physics Experiments (1\~9)**: Lens equation, half-blocked lens brightness vs. completeness, prism minimum deviation, TIR breakdown, thick-lens aberrations, glass slab lateral shift, concave caustic vs. parabola, Young's double-slit white-light interference, and **Apparent Depth & Water-Surface Refraction with draggable object & rigid eyeball**.
- **5 台写实比例实体光学仪器预设（Optical Instruments 1\~5）**：包括**开普勒望远镜**、**伽利略望远镜**、**牛顿反射式望远镜**、**复式显微镜**与**单反相机五棱镜取景器**。  
  **5 Realistic-Proportion Optical Instruments (1\~5)**: **Keplerian Refractor**, **Galilean Telescope**, **Newtonian Reflector**, **Compound Microscope**, and **SLR Pentaprism Viewfinder**.
- **真实人眼规格与不透明工程剖切外壳 (`2D ↔ 2.5D`)**：统一 `3.0 cm` 人眼晶状体、贴合目镜后杯的 `2.0 \~ 2.2 cm` 眼点距、`2.8 cm` 眼球深度与 `2.6 cm` 视网膜光屏（防绕射穿帮）；2D 绘制精密矢量剖面，2.5D 自动构建面向相机敞开的不透明暗色金属剖切壳体（遮光罩、阶梯镜筒、牛顿 OTA 侧调焦开窗与蜘蛛架、显微镜全包围鼻轮物镜与 C 臂、单反相机机身剖面与无畸变晶体五棱镜）及多层次解剖级眼球，并支持结构锁定与安全滑块限位。  
  **Realistic Eyeball Scale & Opaque Cutaway Housings (`2D ↔ 2.5D`)**: Standardizes `3.0 cm` eye lens, `2.0 \~ 2.2 cm` eye relief, `2.8 cm` globe depth, and `2.6 cm` retina screen to prevent ray bypass; draws crisp 2D schematic overlays alongside solid dark-anodized cutaway 3D housings in 2.5D (dew shields, stepped focusers, notched Newtonian OTA + spider vane, enclosed microscope nosepiece + C-arm, sculpted SLR camera body + crystal pentaprism, layered eyeball) with parameter safety locks.

### 4. 🖥️ 定量光路遥测与正方形实时光屏监视器 / Quantitative Telemetry & Live Square Screen Monitor
- **高斯成像公式实时验算**：在画布共轴体系下自动识别发光物体与主成像元件，实时计算物距 $u$、像距 $v$、缩放比 $m$ 及 $1/u + 1/v$ 验证值，支持「对齐最清晰像距」一键吸附。  
  **Gaussian Formula Verification**: Automatically computes object distance $u$, image distance $v$, magnification $m$, and lens/mirror equation residual with one-click Snap-to-Focus.
- **光屏成像监视器（含内嵌与弹窗放大）**：实时重现物理「F」字像（支持大脑对视网膜倒像的正像感知矫正）、按实际边缘光线弥散宽 $\Delta v$ 渲染物理模糊、计算杨氏双缝干涉强度曲线 $\text{sinc}^2(\beta)\cdot\cos^2(\pi d\sin\theta/\lambda)$，并提供全自动框选居中（Auto-Fit）与 `1:1` 真实比例切换。  
  **Inline & Pop-Out Square Screen Monitor**: Renders reconstructed "F" images (with perceptual brain rectification on retina screens), blur driven directly by actual ray spread $\Delta v$, Young double-slit intensity profiles, and Auto-Fit vs. `1:1` physical viewport toggles.

### 5. 🛠️ 课堂演示工具与单文件便携交付 / Classroom Tools & Single-File Standalone Distribution
- **纯单文件零依赖**：全部界面、逻辑与物理渲染引擎内置于单个 `optics-lab.html` 文件中，双击即可在任意现代浏览器离线运行。  
  **Zero-Dependency Single File**: Entire application resides inside `optics-lab.html`; double-click to run offline in any modern browser without build steps or local servers.
- **教学辅助与双模一键互切完整**：支持顶栏单按钮整块点击一键平滑切换 **`2D 简图 ↔ 2.5D 立体`**（2.5D 支持画布微倾环视、真实玻璃透射、256×256 有机水波焦散与高光圆柱光束光晕），内置可拖拽旋转**直尺**与**360° 量角器**、光轴/网格吸附、法线角度标注、特殊光线与反向延长线开关、快照式撤销/重做、暗室高对比度深色视觉，以及中英文（`EN / 中`）无刷新瞬时切换。  
  **Complete Teaching Toolkit & Single-Click `2D ↔ 2.5D` Switching**: Features a single-pill smooth toggle between **`2D` Schematic & `2.5D` Studio** (with gentle 3D orbit, true glass refraction, organic water ripples + caustics, and cylindrical laser beam halos), interactive ruler and 360° protractor, axis/grid snapping, normal-angle readouts, principal/virtual rays, Undo/Redo history, Dark Lab visual focus, and instant Chinese/English localization.

---

## 🚀 快速开始 / Quick Start

双击打开 [`optics-lab.html`](./optics-lab.html) 即可在 Chrome、Edge、Firefox、Safari 等任意现代浏览器中离线运行。  
Double-click [`optics-lab.html`](./optics-lab.html) to launch offline in any modern desktop browser.

---

## 📁 仓库目录结构 / Repository Structure

```
OpticsLab/
├── index.html              # GitHub Pages 入口（与 optics-lab.html 同构）/ GitHub Pages entry (identical to optics-lab.html)
├── optics-lab.html         # 唯一交付主文件（完整前端 UI、双语词典、预设与物理渲染引擎）/ Standalone single-file deliverable
├── manifest.webmanifest    # 可选 PWA 清单（仅 HTTPS/GitHub Pages 激活）/ Optional PWA manifest (HTTPS only)
├── sw.js                   # Network-First 离线缓存 Service Worker（仅 HTTPS 激活）/ Offline PWA service worker (HTTPS only)
├── icon-192.png            # PWA 应用图标 (192x192) / PWA icon (192x192)
├── icon-512.png            # PWA 应用图标 (512x512) / PWA icon (512x512)
├── apple-touch-icon.png    # iOS/iPadOS 主屏幕图标 (180x180) / iOS/iPadOS home screen icon
├── README.md               # 项目说明文档 / Project overview and quick start
├── FEATURES.md             # 软件全量功能矩阵与待办需求池 / Unified features matrix & backlog pool
└── ChangeRelease.md        # 里程碑迭代与修复历史记录 / Release changelog
```
