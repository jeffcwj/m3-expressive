# M3 Expressive 完整 Token、组件规格与 Web 动效参考

本文件汇总 Material 3 Expressive 官方规范正文与 Material3 Token 精确数值，供视觉设计、Web 原型与精确尺寸核对时查阅。冲突时以目标工程锁定的 Material3 版本源码为准。

## 1. 官方研究依据与规范入口

- **研究规模**：46 项研究、18,000+ 参与者（2025-05 公开）。关键操作定位速度最高快 4 倍，45+ 岁用户与年轻用户定位速度持平。
- **官方参考页**：
  - 概览与研究：`m3.material.io/blog/building-with-m3-expressive`、`design.google/library/expressive-material-design-google-research`
  - 组件：`components/{button-groups,split-button,fab-menu,toolbars,loading-indicator,progress-indicators,navigation-bar,navigation-rail,app-bars,lists,dialogs}/overview`
  - 样式与布局：`styles/{shape/overview-principles,typography/type-scale-tokens,color/system/overview,motion/overview}`、`m3/pages/breakpoints`

---

## 2. 圆角（10 级 Shape Corner Scale）

| Token | 值 | 典型用途 |
| --- | ---: | --- |
| `CornerNone` | `0dp` | 全宽分区、贴边容器 |
| `CornerExtraSmall` | `4dp` | 小标签、Snackbar、菜单项/分段列表内角 |
| `CornerSmall` | `8dp` | 小控件、微章、输入框内部 |
| `CornerMedium` | `12dp` | 标准卡片、菜单 |
| `CornerLarge` | `16dp` | 卡片、列表容器、标准 FAB、输入框（Expressive 常用） |
| `CornerLargeIncreased` | `20dp` | Expressive 卡片 / Sheet 内部容器 |
| `CornerExtraLarge` | `28dp` | Dialog、BottomSheet 顶部、悬浮快捷条/状态卡 |
| `CornerExtraLargeIncreased` | `32dp` | Hero、较大焦点容器 |
| `CornerExtraExtraLarge` | `48dp` | 大尺寸装饰容器（禁用在密集文本区） |
| `CornerFull` | `50%` | 按钮、Chip、搜索栏、FAB Menu 项、导航激活指示器 |

- 嵌套圆角硬规则：`innerRadius = max(outerRadius - padding, 4dp)`。
- 分段列表常用规格：外圆角 `24dp`、相邻内圆角 `4dp`、项间距 `2dp`。

---

## 3. 字体（30 档：15 Baseline + 15 Emphasized）

Emphasized 与 Baseline 共用同一字号与行高，仅调整字重（weight）和字距（tracking）。

| Style | Size (sp) | Line height (sp) | Tracking (sp) | Baseline weight | Emphasized weight |
| --- | ---: | ---: | ---: | --- | --- |
| Display large | 57 | 64 | -0.2 | Regular | Medium |
| Display medium | 45 | 52 | 0 | Regular | Medium |
| Display small | 36 | 44 | 0 | Regular | Medium |
| Headline large | 32 | 40 | 0 | Regular | Medium |
| Headline medium | 28 | 36 | 0 | Regular | Medium |
| Headline small | 24 | 32 | 0 | Regular | Medium |
| Title large | 22 | 28 | 0 | Regular | Medium |
| Title medium | 16 | 24 | 0.2 | Medium | Bold |
| Title small | 14 | 20 | 0.1 | Medium | Bold |
| Body large | 16 | 24 | 0.5 | Regular | Medium |
| Body medium | 14 | 20 | 0.2 | Regular | Medium |
| Body small | 12 | 16 | 0.4 | Regular | Medium |
| Label large | 14 | 20 | 0.1 | Medium | Bold |
| Label medium | 12 | 16 | 0.5 | Medium | Bold |
| Label small | 11 | 16 | 0.5 | Medium | Bold |

- 页面顶栏标题：`Title Large`（22/28）；启动页品牌 Hero 可用 `Display Small / Medium`。
- 中文遵循 medium language height，不强行压低 `lineHeight`。

---

## 4. 色彩、状态层、Elevation 与间距

### 4.1 色彩与对比度
- 26+ 核心 color roles（含扩展共 45 个），支持三档对比度：Standard / Medium（≥3:1）/ High（7:1，作用于前景内容而非抬高容器）。
- 最低可读对比度：小字 ≥4.5:1，大字（≥18sp 或 ≥14sp Bold）≥3:1。
- 表面层级顺序：`surface` → `surfaceContainerLowest` / `Low` / `Default` / `High` / `Highest`。

### 4.2 状态层（State Layer Opacity）

| 状态 | Opacity |
| --- | ---: |
| hover | `0.08` |
| focus | `0.10` |
| pressed | `0.10` |
| dragged | `0.16` |
| disabled container | `0.10–0.12` |
| disabled label / icon | `0.38` |

### 4.3 Elevation

| Level | 值 | 典型组件 |
| --- | ---: | --- |
| Level 0 | `0dp` | 普通卡片、列表容器（靠色调分层） |
| Level 1 | `1dp` | 轻微抬升卡片 / 悬浮条 |
| Level 2 | `3dp` | 菜单、浮层操作条 |
| Level 3 | `6dp` | FAB、Dialog、Search bar |
| Level 4 | `8dp` | 临时高层级浮层 |
| Level 5 | `12dp` | 最高层级浮层 |

### 4.4 间距基线（4 / 8dp 网格）

| 场景 | 推荐值 |
| --- | --- |
| 页面左右边距（Compact） | `16dp`（独立居中页如启动页可用 `24dp`） |
| 页面左右边距（Medium / Expanded） | `24dp` |
| 区块垂直间距 | `16 / 24 / 32dp` |
| 卡片内 padding | `16–20dp` |
| 列表行左右 padding | `16dp` |
| 图标与文字间距 | `6–8dp`（按钮内）/ `12–16dp`（列表行） |
| 并排按钮间距 | `8–10dp`（Connected 组内为 `2dp`） |
| 最小触控目标 | `48×48dp` |

---

## 5. 物理弹簧动效 Token（Compose & Web 等价表）

### 5.1 Compose Expressive Spring Token

| Token | Damping Ratio | Stiffness | 适用场景 |
| --- | ---: | ---: | --- |
| `fastSpatial` | `0.6` | `800` | 按钮按压形变、开关、Tab 指示器、FAB 展开 |
| `defaultSpatial` | `0.8` | `380` | 页面转场、弹窗/Sheet 进入、卡片展开 |
| `slowSpatial` | `0.8` | `200` | 大面积容器/全屏 Hero 过渡 |
| `fastEffects` | `1.0` | `3800` | 轻触态层、小型退出淡出 |
| `defaultEffects` | `1.0` | `1600` | 颜色切换、遮罩淡入、Tab 内容淡入淡出 |
| `slowEffects` | `1.0` | `800` | 大面积色块/主题过渡 |

Standard 方案中 spatial 阻尼提高到 `0.9`（几乎不回弹），effects 保持阻尼 `1.0`。

### 5.2 Web / CSS 原型等价曲线

| 语义 | `cubic-bezier(...)` | 时长 |
| --- | --- | ---: |
| Expressive fast spatial | `cubic-bezier(0.42, 1.67, 0.21, 0.90)` | `350ms` |
| Expressive default spatial | `cubic-bezier(0.38, 1.21, 0.22, 1.00)` | `500ms` |
| Expressive slow spatial | `cubic-bezier(0.39, 1.29, 0.35, 0.98)` | `650ms` |
| Expressive fast effects | `cubic-bezier(0.31, 0.94, 0.34, 1.00)` | `150ms` |
| Expressive default effects | `cubic-bezier(0.34, 0.80, 0.34, 1.00)` | `200ms` |
| Expressive slow effects | `cubic-bezier(0.34, 0.88, 0.34, 1.00)` | `300ms` |

### 5.3 典型交互动效参数
- **顶层 Tab 切换（Fade through）**：退出 `90ms` 淡出；进入 `320ms`（前 30% 透明）+ 缩放 `0.96 → 1.0`。
- **子页面 Push / Pop**：水平位移约宽度 12%（~48dp）+ 淡入，`420ms` EmphasizedDecelerate；返回反向。
- **首屏内容 Stagger**：每项错开 `30–38ms`，最多错开 `6` 项，后续项无延迟直接显示。
- **Dialog 入场**：缩放 `0.88–0.92 → 1.0` + 淡入（spatial spring）；Scrim `200ms` effects 淡入；关闭后焦点回到触发控件。
- **FAB 展开**：图标旋转 `45°` + 圆角 `16dp → Full`（fast spatial）；菜单项自下而上 `40ms` stagger。
- **Reduced Motion**：系统开启移除动画时，duration 降至 `0` / 停用无限 morph 与位移，仅保留瞬时状态切换。

---

## 6. 全量 15 类 Expressive 组件精确规格

1. **Buttons**：高度 XS `32dp` / S `40dp`（默认）/ M `56dp` / L `96dp` / XL `136dp`；图标 `20dp`（XS/S）/ `24dp`（M）/ `32dp`（L）；Round 默认 Full 圆角，按压时形变到小一档圆角（shape morph），不改变外框占位尺寸。
2. **Button Groups**：
   - **Connected**：项间 `2dp` 缝隙，外端 Full、内部小圆角，选中项形变为 Full，支持单选/多选/必选，取代旧 Segmented Button。
   - **Standard**：项间 `12dp`，每项独立形状，按压时相邻项可轻微让位。
3. **Split Button**：主按钮与下拉尾按钮间隔 `2dp`、整体 Full 圆角；XS–XL 五档高度（XS/S 必外扩热区至 `48×48dp`）；展开菜单时尾按钮图标旋转且内角形变，菜单与尾按钮对齐。
4. **FAB / FAB Menu**：标准 FAB `56×56dp`、圆角 `16dp`、Level 3；FAB Menu 展开 `2–6` 个 `56dp` 高 Full 圆角胶囊动作项，所有 FAB 尺寸共用一套菜单项尺寸；打开态关闭 FAB 与菜单项形成色彩对比。
5. **Floating / Docked Toolbar**：高 `64dp`，外边距 `16dp`，左右内边距 `8dp`，钮间 `4dp`，Full 圆角，可选 vibrant 配色，可与 FAB 配对；**禁止与 Navigation Bar 同屏**。
6. **Navigation Bar（Flexible / Short）**：高 `64–80dp`，`3–5` 个固定顶层目的地；激活指示器 Full 圆角，图标 `24dp`，选中标签用 `secondary`。
7. **Navigation Rail**：Collapsed 宽 `80–96dp`、Expanded 宽 `220–360dp`（替代旧 Navigation Drawer）；`3–7` 个目的地 + 可选顶部 FAB；纵向项激活指示器 `56×32dp`。
8. **App Bars**：Small `64dp` / Medium Flexible `112–136dp` / Large Flexible `120–152dp` / Search App Bar `56dp` Full 圆角；只放 `1–2` 个关键动作；滚动变色不加阴影。
9. **Lists（Standard / Segmented / Expressive）**：单行 `56dp` / 双行 `72dp` / 三行 `88dp`；Expressive List 强化选中态并可支持行内动作组（窄屏仅选中行展开）。
10. **Dialogs & Bottom Sheets**：Basic Dialog `28dp` 圆角、`surfaceContainerHigh`、标题 `Title Large`、正文 `Body Medium`；Bottom Sheet 顶 `28dp` 圆角、拖手 `32×4dp`、内容内边距 `16–24dp`。
11. **Loading Indicator**：容器 `48dp`、图形 `38dp`，分 `Contained` 与无容器两种；仅用于 `<5s` 短等待与下拉刷新。
12. **Wavy Progress Indicators**：Linear 轨道高 `4dp`（波浪高 `10dp`、振幅 `3dp`、波长 `40dp`）；Circular 直径 `40dp`（波浪 `48dp`、线宽 `4dp`）；用于确定进度或长耗时任务，必配真实数值。
13. **Switch**：轨道 `52×32dp`，滑块选中 `24dp` / 未选 `16dp` / 按压 `28dp`，未选描边 `2dp`。
14. **Slider**：激活轨道 `16dp`，滑块高 `44dp` 宽 `4dp`（含热区），停靠点 `4dp`。
15. **Snackbar**：单行 `48dp` / 双行 `68dp`，`4dp` 圆角（`CornerExtraSmall`），`inverseSurface` / `inverseOnSurface`。
