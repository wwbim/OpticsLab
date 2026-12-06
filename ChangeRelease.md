# 变更记录 / Release Changelog

本文档记录 OpticsLab 几何与波动光学教学实验室自初代版本至当前版本的已验证功能演进与关键修复记录。  
This document records all verified feature milestones and key fixes of OpticsLab from initial release to the current state.

> **版本号命名规则 / Versioning Convention**:  
> - 当前处于单一版本主线 `v1` 架构（纯单文件 [`optics-lab.html`](./optics-lab.html) 独立交付）；  
> - 完整版本标识格式采用 `v1.<YYMMDDHHMM>`，小数点后 10 位数字记录里程碑归档年月日时分（早期基线统一归档为 `v1.0`）。  
> - OpticsLab follows a single-edition `v1` standalone architecture ([`optics-lab.html`](./optics-lab.html) as the sole deliverable);  
> - Milestone tags use `v1.<YYMMDDHHMM>` timestamps (earlier baseline consolidated under `v1.0`).

---

## [v1.2612070055] - 2026-12-07 00:55

### 2D ↔ 2.5D 立体融合渲染、物理光学材质与不透明剖切仪器系统 / Hybrid 2D ↔ 2.5D Studio Renderer, Physical Optical Glass & Opaque Cutaway Instruments
- **Three.js 2.5D 物理渲染融合（100% 离线单文件交付）/ Three.js 2.5D Physical Optics Fusion (Standalone Offline HTML)**
  1. **一体点击互切的 `2D 简图 / 2.5D 立体` 视图模式**：默认进入 `2.5D 立体` 视图，顶栏提供单一整枚互切按钮（点击任意位置即平滑推拉 `FOV 12° \~ 36°` 完成 `~370 ms` 无缝转换），与 `2D 简图` 共用光路核心与交互坐标，保留直尺、量角器、去重角度标注、反向延长线及 `3×` 旋转手柄。
  2. **16 类物理光学元件与真实光束表现**：内置 `RoomEnvironment` 环境反射与 `transmission: 1.0` 玻璃材质（无镜框自反射重影，棱镜/厚透镜/玻璃砖内部光路清晰穿透可见）、3D 圆柱高斯光晕、共线白光合并叠加、连续 7 色棱镜色散，以及 256×256 有机水波法线与 GLSL 水底焦散玻璃水箱。
  3. **面向透镜的「F」字发光卡与厚透镜前后主焦点**：去除发光体箭头，2.5D 下「F」字卡片朝向凸透镜发光并支持 `XY` 自由拖拽；厚透镜精确呈现前弧面主焦点 $F_1$（$\text{FFL}$）与后弧面主焦点 $F_2$（$\text{BFL}$）。
  4. **5 台不透明剖切仪器与解剖级眼球**：开普勒/伽利略/牛顿望远镜、复式显微镜与单反相机配备暗色不透明工程半剖壳体、雕塑感单反相机剖面机身（无畸变高透五棱镜）以及巩膜/视网膜/虹膜/角膜解剖级眼球模型。
  5. **高对比度暗室专题视觉**：移除浅色投影皮肤并专注高对比度暗室光学光束表现。
  1. **Unified Single-Click `2D / 2.5D` View Mode**: Starts in `2.5D` studio mode with a single-pill toggle (clicking anywhere transitions smoothly across `FOV 12° \~ 36°` in `\~370 ms`) with exact 1:1 optical parity, interactive ruler/protractor, de-clustered angle annotations, virtual rays, and `3×` handles.
  2. **All 16 Optical Components & Volumetric Beams**: Features `RoomEnvironment` PBR glass without collar self-reflection or internal beam occlusion, cylindrical Gaussian beam halos, white-ray merging, continuous 7-color dispersion ribbons, and an animated organic-ripple water tank with GLSL caustics.
  3. **Lens-Facing `'F'` Card & Thick-Lens Dual Foci**: Removed arrows, oriented the 2.5D `'F'` card toward optics with free `XY` dragging, and added exact Gullstrand $F_1$ / $F_2$ focal points for thick lenses.
  4. **5 Opaque Cutaway Instruments & Layered Eyeball**: Built dark anodized cutaway housings with metallic cut edges across all 5 optical instruments (including sculpted SLR camera cutaway & clear dielectric pentaprism) plus multi-layered anatomical eyeball.
  5. **Dark Lab Visual Focus**: Streamlined to Dark Lab contrast by removing the light-theme toggle for crisp volumetric beam clarity.

---

## [v1.2612061357] - 2026-12-06 13:57

### 移动端/折叠屏/平板全尺寸响应式界面、多指触控手势与可选离线 PWA / Mobile, Foldable & Tablet Responsive UI, Multi-Touch Gestures & Optional Offline PWA
- **零安装门槛的跨端浏览器适配 + 渐进式网页应用（PWA）/ Zero-Install Mobile Browser UX & Optional PWA**
  1. **四段式响应式布局与折叠屏多列重排**：手机与折叠屏展开态（`<= 840px`）默认打开「光屏·计算」页并在有光屏时将光屏监视器置顶第一行；`560px \~ 840px` 折叠屏展开态自动启用器件 `auto-fill` 多列网格、光屏/定量计算左右并排及参数滑块双列布局；`height <= 500px` 手机横屏切换为右侧竖向 4 图标切换栏 + 右侧滑出半屏抽屉，彻底释放横屏光路画布空间。
  2. **平板（`841px \~ 1100px`）防重叠与顶栏收纳**：`<= 1150px` 顶栏收拢次要开关至 `⋯` 折叠菜单并修复 CSS Grid 宽度约束；小平板竖屏默认隐藏左栏并在展开时将 `#inquiryCard` 嵌入左侧栏底部，横屏默认展开左栏并令 `#inquiryCard` 向右避让；`☰` / `⚙` 开关在面板展开时顺移到边缘方便收起。
  3. **多指触控手势与智能相机适配 (`fitCameraToElements`)**：`#opticsCanvas` 支持 `touch-action: none`、双指捏合缩放平移、`pointerType === 'touch'` 放大命中热区及光屏模糊 `shadowBlur` 回退；切换预设或跨断点缩放时自动计算不被抽屉遮挡的有效画布区，确保所有光学器件完整居中可视。
  4. **单文件兼容的可安装 PWA**：新增 `manifest.webmanifest`、图标（`192×192`、`512×512`、`apple-touch-icon`）及 `Network-First` 策略 `sw.js`，仅在 `http:` / `https:` 协议下动态挂载 manifest 并注册 Service Worker，本地 `file://` 双击打开零报错且照常 100% 离线运行。
  1. **Responsive Layouts & Foldable Multi-Column Reflow**: Mobile & unfolded foldable viewports (`<= 840px`) open on the Screen & Telemetry tab by default with the screen monitor promoted first when a screen exists; `560px \~ 840px` unfolded screens switch to `auto-fill` multi-column parts, side-by-side monitor/telemetry, and 2-column sliders; phone landscape (`height <= 500px`) moves navigation to a compact right-edge vertical rail with a slide-out side drawer.
  2. **Tablet Overlap Fix & Overflow Menu**: Fixed CSS Grid sizing (`minmax(0, 1fr)`), moved secondary topbar controls into a `⋯` menu below `1150px`, docked `#inquiryCard` cleanly to the bottom of `#sidebarLeft` in tablet portrait, shifted `#inquiryCard` rightward when left panel is open in tablet landscape, and slid `☰` / `⚙` toggles alongside open drawers.
  3. **Multi-Touch Gestures & Smart Camera Auto-Fit (`fitCameraToElements`)**: Added `touch-action: none`, two-finger pinch-zoom/pan, enlarged touch hit radii, `shadowBlur` fallback for `ctx.filter`, and automatic viewport fitting that excludes open mobile drawers and overlay sidebars.
  4. **Zero-Interference Installable PWA**: Added `manifest.webmanifest`, PNG icons, and a `Network-First` `sw.js`, mounted dynamically only under `http:` / `https:` so local `file://` launches remain 100% standalone and console-clean.

---

## [v1.2612021923] - 2026-12-02 19:23

### 浏览器主语言自动检测、非中英文默认英文与手动切换记忆 / Browser Language Auto-Detection, English Fallback & Manual Persistence
- **智能初始语言检测 + 无刷新页签标题同步 / Smart Initial Locale Detection & Dynamic Document Title**
  1. 新增 `detectInitialLanguage()`：首次打开且无本地记录时，优先读取浏览器首选主语言（`navigator.languages[0]` / `navigator.language`），`zh*`（含简繁体 `zh-CN` / `zh-TW` / `zh-HK` 等）自动选择中文，英语及其他所有语种默认使用英文。
  2. 点击顶栏语言切换按钮后安全记录 `localStorage`（`opticslab_lang`），刷新后优先保留用户手动选择（无存储权限环境下自动平滑降级）。
  3. 在 `updateLanguageUI()` 中同步更新 `document.title` 与 `<html lang>`，并随同 [`optics-lab.html`](./optics-lab.html) 同步生成 [`index.html`](./index.html) 同构入口供 GitHub Pages 直接使用。
  1. Added `detectInitialLanguage()` to inspect primary browser locale (`navigator.languages[0]` / `navigator.language`), selecting `'zh'` for `zh*` variants and defaulting to `'en'` for English and all other locales.
  2. Persists manual language switches in `localStorage` (`opticslab_lang`) with safe fallback when storage is unavailable.
  3. Synced `document.title` inside `updateLanguageUI()` and provided identical [`index.html`](./index.html) alongside [`optics-lab.html`](./optics-lab.html) for GitHub Pages root deployment.

---

## [v1.2612012155] - 2026-12-01 21:55

### 消除液面人眼监视器「F」成像宽度连续拖拽抖动 / Eliminate "F" Width Jitter During Continuous Distance Changes
- **精确弧矢光程二分求解 + 平滑自动缩放边界 / Analytic Snell Bisection `uSag` & Smooth Probe-Fit Auto-Fit Bounds**
  1. **修复离焦角度采样跳变引起的 `eyeAspectInfo` 抖动**：将 `probeEyeRay` 内通过离散最小 `|lensV|` 胜出光线选取 `uSag` 的逻辑（会随距离微调在上下物点与 `0.78°` 探测步长之间来回跳档），替换为对物体中心 `pMid` 与眼瞳 `eyeLens` 之间跨水面的 **28 步单调二分精确斯涅尔定律求解**，直接给出光滑连续的 3D 弧矢等效物距 $u_{\text{sag}} = \frac{n_{\text{air}}}{n_w} L_1 + L_2$。
  2. **修复自动放大（Auto-Fit）边缘截断引起的 `pxPerCm` 锯齿**：在 `computeMonitorViewport()` 中对高密度眼瞳探测成像（`h.fromProbe`）改为直接基于 `fitFEndpointsFromHits()` 的平滑主光线端点 `[vBase, vTip]` 计算 `vCenter` 与 `viewHalfCm`，消除最外缘光线进出眼瞳孔径造成的缩放比例锯齿抖动。
  3. 在 `x = -18.5 \~ -1.0 cm` 连续扫描（`0.1 cm` 步长）与 `18/18` 回归测试中验证成像宽高变化光滑连续。
  1. Replaced discrete best-ray `eyeAspectInfo` selection inside `probeEyeRay` with a **28-step monotonic Snell bisection** between `pMid` and `eyeLens`, producing a strictly continuous $u_{\text{sag}} = (n_{\text{air}}/n_w)L_1 + L_2$.
  2. Updated `computeMonitorViewport()` to derive `Auto-Fit` framing from smooth `fitFEndpointsFromHits()` chief-ray endpoints when probe hits are present, eliminating `pxPerCm` sawtooth jitter from rim rays clipping the pupil boundary.
  3. Verified `18/18 PASS` regression checks and smooth sweeps across `x = -18.5 \~ -1.0 cm`.

---

## [v1.2612012145] - 2026-12-01 21:45

### 水下折射真实变形渲染（横纵压扁/拉伸畸变 + 非线性中杠偏移 + 近临界角稳像）/ True Underwater Aspect & Non-Linear Distortion on Retina Monitor
- **物理级横纵比与非线性变形呈现 / True 3D Sagittal Aspect Ratio & Non-Linear Bar Position**
  1. 在 `traceAllRays()` 的主光线探测中同步求解 3D 弧矢等效物距 $u_{\text{sag}} = \frac{n_2}{n_1} L_1 + L_2$（`eyeAspectInfo`），使 `renderScreenCanvas()` 中的「F」横向宽度按真实横向角放大率计算，而垂直高度严格遵循入射面内的液面折射压缩，从而在接近临界角时真实呈现水下物体**变扁、变矮变胖**（或水下看水上物体被拉高）的视觉畸变。
  2. 在 `fitFEndpointsFromHits()` 中基于 3×3 最小二乘解出的离焦斜率 $k_{\text{defocus}}$ 消除离焦后计算 `sNorm = 0.5` 真实中横杠占比 `midFrac`，还原液面折射导致上下半部非线性压缩/拉伸的比例偏移。
  3. 同步为 `probeEyeRay` 增设近临界角 `0.15°` 局部加密补采与跨高度 `measureBlurHits` 兜底测量，消除因角放大率陡增导致单光线掉帧时 `blurPx` 突变归零的问题；补充 `verify_physics.mjs` **Test 18e** 验证（18/18 PASS）。
  1. Computed the 3D sagittal optical path $u_{\text{sag}} = (n_2/n_1)L_1 + L_2$ (`eyeAspectInfo`) in `traceAllRays()`, decoupling horizontal angular width from vertical tangential refraction compression in `renderScreenCanvas()` so underwater "F" visibly squashes near the critical angle.
  2. Extracted defocus-corrected `midFrac` at `sNorm = 0.5` in `fitFEndpointsFromHits()` to render non-linear upper/lower vertical warping instead of a fixed 50% crossbar.
  3. Added adaptive `0.15°` local probe subdivision near $\theta_c$ and cross-level `measureBlurHits()` fallback to prevent `blurPx` from snapping to zero when tip rays thin down to 1 hit; verified via **Test 18e** (`18/18 PASS`).

---

## [v1.2612012133] - 2026-12-01 21:33

### 液面情景新增「仅显示入眼成像光束」开关与全反射自动回退展示 / Eye-Imaging Beam Toggle & Auto-Fallback to Multi-Angle Fan
- **教科书级精简入眼成像光束 + 阻挡自动回退 / Textbook Clean Eye-Imaging Beam (`eyeBeamOnly`) with Auto-Fallback**
  1. 在液面折射预设（`water_refraction`）中默认开启 `state.eyeBeamOnly`：基于 `probeEyeRay` 探测出的入眼角度，在画布上仅绘制物体端点（基点 `sNorm = 0` 与顶端 `sNorm = 1`）各自上/中/下 3 条代表性入眼折射光线（后台仍保留完整 5 高度眼瞳探测保证视网膜精确无抖动成像）。
  2. 当物体移入全反射（TIR）盲区或超出视野导致 `probeRetinaHits === 0` 时，自动回退绘制默认的多角度发散光束，直观展示水面全反射或光路偏离原因，并在探究卡实时显示状态提示（`#inqEyeBeamStatus`）。
  3. 在左上角「探究实验指引」卡片（`#cb-inq-eye-beam`）与「发光物体」右侧属性面板（`#cb-insp-eye-beam`）同步提供开关。
  1. Enabled `state.eyeBeamOnly` by default in `water_refraction`, drawing only 3 representative pupil-spanning rays per endpoint (`sNorm = 0` and `sNorm = 1`) from `probeEyeRay` while preserving full 5-height background retina imaging.
  2. Automatically falls back to the full multi-angle diverging fan whenever `probeRetinaHits === 0` (TIR blind zone or out-of-FOV) with a live status indicator (`#inqEyeBeamStatus`) to visualize total internal reflection.
  3. Added synchronized toggles in both the Inquiry Card (`#cb-inq-eye-beam`) and Luminous Object inspector (`#cb-insp-eye-beam`).

---

## [v1.2612012124] - 2026-12-01 21:24

### 液面情景平滑稳像、主光线 3×3 拟合与精确 TIR/视野区分修复 / Water Preset Stability, Chief-Ray 3×3 Fit & Exact TIR vs. FOV Detection
- **消除横向拖拽时的跳变与偶发倒像 / Eliminated Size Jumping & Occasional Inversion During Horizontal Dragging**
  1. 在 `traceAllRays()` 中为液面人眼情景增设高密度无绘制眼瞳探测通道（`probeEyeRay`：`181` 角度单色 / `121` 角度白光，不增加画布线数负担），彻底消除离散光束间隙导致的掉帧与边缘跳变。
  2. 严格限定 `isEyeLens` 仅接受前表面（`locD.u > 0`）入瞳光线，且 `isRetina` 监视器仅采纳经晶状体折射的 `viaEyeLens` 命中点，杜绝背面/旁路光线漏入导致脑补倒像反转。
  3. 升级 `fitFEndpointsFromHits()`：在存在 `lensV` 眼瞳坐标时采用 3×3 最小二乘 $(1, s, v_{\text{lens}})$ 求解主光线像高（并要求至少 `3` 个高度采样且跨度 $\ge 0.4$），完全消除失焦及边缘裁切引起的大小跳动与符号翻转。
  1. Added a dense, zero-draw pupil probe pass (`probeEyeRay`: `181` mono / `121` spectral angles) in `traceAllRays()` for water-surface eye imaging, eliminating discrete-ray gaps without cluttering the canvas.
  2. Enforced front-pupil entry (`locD.u > 0`) on `isEyeLens` and strict `viaEyeLens` filtering on `isRetina` screens to prevent back-of-eye leakage inversions.
  3. Upgraded `fitFEndpointsFromHits()` to a 3×3 OLS fit over $(1, s, v_{\text{lens}})$ evaluated at $v_{\text{lens}} = 0$ (requiring $\ge 3$ sample levels), removing defocus/clipping size jumps and flips.

- **精确区分全反射盲区与超出视野/发散角 / Exact TIR Blind Zone vs. Out-of-FOV Classification**
  1. 改由物体中心指向人眼的直视线与液面交点精确判定是否发生全反射（`tirBlocked`），与超出人眼视野或发散角范围（`outOfFov`）区分展示；同步更新 `verify_physics.mjs` **Test 18**（18/18 PASS）。
  1. Replaced loose 0-hit TIR fallback with exact line-of-sight water-surface TIR verification (`tirBlocked` vs. `outOfFov`), verified across horizontal sweeps in **Test 18** (`18/18 PASS`).

---

## [v1.2612012106] - 2026-12-01 21:06

### 新增液面折射与视深虚像预设、顶栏预设菜单体验修复与仪器编号重排 / Liquid Surface Refraction Preset, Preset Bar UX Fix & Instrument Renumbering
- **新增基础光学实验 9「液面折射与视深虚像 (人眼成像)」/ New Preset 9: Apparent Depth & Water Surface Refraction (`water_refraction`)**
  1. 在液槽水体（`n_d = 1.33`）下方放置可自由拖拽的发光物体「F」，经液面 Snell 折射进入斜上方 `3.0 cm` 人眼晶状体与 `2.6 cm` 视网膜光屏，在视网膜监视器中实时呈现清晰正立「F」像（默认 `f_eye = 2.23 cm`，`tipSpread < 0.04 cm`）。
  2. 扩展 `traceAllRays()` 对出射液面并入眼的光线进行反向延长线聚类，在画布中直接绘制**高于实物的虚线「虚像 (视深)」**箭头，并在遥测区实时显示实际深度 $h$ 与视深 $h'$。
  3. 支持全自由拖拽与刚体眼球绑定（`eyeGroup`）：可将物体拖出水面、将人眼拖入水下观察岸上物体，或在临界角 $\theta_c \approx 48.8^\circ$ 之外观察水面全反射（TIR）盲区；同步补充 `verify_physics.mjs` **Test 18**（18/18 PASS）。
  1. Added `water_refraction` (`n_d = 1.33` water body, free-draggable underwater `luminous_object` + rigid `3.0 cm` / `2.6 cm` anatomical eye) rendering a sharp perceived upright "F" on the retina (`f_eye = 2.23 cm`, `tipSpread < 0.04 cm`).
  2. Extended `traceAllRays()` to cluster backward extensions of eye-entering refracted rays and draw the **raised dashed Virtual Image** arrow on canvas along with real depth $h$ vs. apparent depth $h'$ telemetry.
  3. Enabled rigid-body eyeball dragging/rotation (`eyeGroup`), supporting underwater eye placement, above-water object dragging, and water-surface TIR blind-zone detection; verified via **Test 18** (`18/18 PASS`).

- **顶栏预设菜单交互修复与编号重排 / Preset Menu Hover Fix, Left Label & Instrument Renumbering**
  1. 在预设下拉菜单左侧新增双语标签「**预设情景** / **Preset**」（`#ui-preset-label`），并分离 `select:hover` 与 `button:hover` 样式、显式指定 `option` / `optgroup` 实体背景色，消除鼠标悬停在下拉框上时高亮色延伸至整个展开菜单的问题。
  2. 将「实际光学仪器」分组内 5 台设备编号由 `9\~13` 重设为 **`1\~5`**，与「基础光学原理 `1\~9`」分组各自独立顺排。
  1. Added the left-side **"预设情景 / Preset"** label (`#ui-preset-label`) and separated `select:hover` from `button:hover` with explicit `option`/`optgroup` background styling so hover tint no longer bleeds across the expanded native dropdown popup.
  2. Renumbered the 5 Optical Instrument presets from `9\~13` to **`1\~5`**, cleanly separating numbering from Fundamental Optics `1\~9`.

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
