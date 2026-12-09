---
name: m3-expressive
description: Material 3 Expressive 设计与实现规范（通用 Android / Jetpack Compose Material3 1.5+ / Web 原型）。在用户提及 M3 Expressive、M3 Exp、Material 3 Expressive，或需要按 Material 3 Expressive 设计、重做、美化、手机横屏/平板双栏响应式适配、审查页面、弹窗/弹层、组件、动效与主题层级时使用。
---

# Material 3 Expressive 设计与落地指南

核心目的：**用 containment（容器分组）、size（尺寸对比）、shape（形状与形变）、color（色调层级）和 typography（强调字阶）把视线直接引向当前页面最重要的动作**（官方 46 项研究、18,000+ 参与者验证：关键操作定位最高快 4 倍），而不是堆砌花哨装饰。

M3 Expressive 是 Material 3 的演进（不是 M4，不替代 M3）。直接基于官方 Material 3 体系与目标项目既有的主题 Seed、组件封装和资源文案落地，不另造第二套自制 UI 体系；涉及用户可见文本时配合 `ui-copy`。

## 一、核心视觉规则

1. **色彩与 Surface 层级（色调代替阴影）**
   - 层级靠 tone-based surface 角色推进：`surface` → `surfaceContainerLow` → `surfaceContainer` → `surfaceContainerHigh` → `surfaceContainerHighest`，**不用阴影堆卡片层级，不用毛玻璃 blur / 霓虹渐变**。
   - 语义分工：`primary` 给页面主操作，`secondaryContainer` 给选中态/次级强调，`tertiaryContainer` 给状态或小面积点缀，`error` / `errorContainer` 给错误反馈（不与 tertiary 混淆）。
   - 深色模式使用独立的 dark tonal palette（绝不反相浅色）；默认跟随系统深浅色，支持动态色或项目品牌 Seed；文本对比度小字 ≥4.5:1、大字 ≥3:1，颜色绝不是唯一状态表达（必配图标或文字）。

2. **圆角 10 级与抽象形状边界**
   - 常用档位：小标签 `4dp` / 小控件 `8dp` / 标准容器与输入框 `12–16dp` / 分段列表外圆角 `24dp`（内圆角 `4dp`、缝隙 `2dp`） / 弹窗与 BottomSheet 顶部 `28dp` / 按钮・Chip・搜索栏・激活指示器 `Full`（胶囊）。
   - **嵌套圆角公式**：`inner = outer - padding`，父子容器不用同一圆角。
   - **抽象 Shape（35 种 MaterialShapes）硬边界**：仅用于启动页 Hero、品牌徽章、头像或媒体装饰，且保持低饱和度克制；**禁止把 `48dp` 或抽象多边形套在文字密集卡片、表单或错误提示容器上**。

3. **字阶 30 档（15 Baseline + 15 Emphasized）**
   - Emphasized 仅加强字重与字距、不改字号和行高，只给**选中态、主操作、标题、编辑式内容**，禁止全页加粗。
   - **页面标题用 `Title Large`（22/28sp）**，不用 Display；仅启动页品牌字标或独立 Hero 允许用 `Display`（36–57sp）。
   - 中文行高按 medium language height 自然撑开，不硬编码过窄 `lineHeight` 或固定高度容器防裁切；延迟、版本号、存储容量等数值可用等宽字体作为次级信息。

4. **图标系统与图文搭配（Material Symbols）**
   - 统一使用 Material Symbols，同一区域保持单一风格（Outlined / Rounded / Sharp 不混排）；**未选中用 Outlined（`FILL=0`），选中/激活态切 Filled（`FILL=1`）**；深色模式下可降 `GRAD`（`-25`）减弱高对比眩光；方向类图标（返回、发送、列表、前进）按 RTL 镜像（Compose 用 `Icons.AutoMirrored`），通用概念（齿轮、放大镜、太阳/月亮）不镜像。
   - **该用图标就用图标，别硬写纯文字**：
     - **纯图标（`IconButton` / `IconToggleButton`）**：App Bar 尾部动作、Toolbar、卡片辅助角标，以及一眼可辨的高频/二态操作（深浅色切换 `LightMode`/`DarkMode`、搜索、刷新、收藏、静音、网格/列表切换、分享、复制、关闭、更多）；**必须**补 `contentDescription` / `aria-label` 与悬停/长按 `PlainTooltip`。
     - **图标 + 短文字（Leading Icon + Label）**：主/次按钮（「启动」「下载」「重新检查」）、顶层导航项、Filter/Assist/Input Chips、菜单项、多态分段按钮组（如「跟随系统 / 浅色 / 深色」配 `BrightnessAuto` / `LightMode` / `DarkMode`）；图标设为装饰性（`contentDescription = null`）防朗读重复；切换型带字按钮前后字数尽量接近防跳动。
     - **纯文字（无图标）**：语义抽象难以单图标表达的操作（「同意并继续」「暂不更新」「取消」）、弹窗弱次级 `TextButton`、信息密集纯文字 `Tab`（48dp 高）。
   - **绝不用 Emoji（🌙 / ☀️ / ⚙️）冒充系统图标**，也不把生僻自造图标做成无标签纯图标按钮让人猜谜。

5. **物理弹簧动效（Spatial vs Effects）**
   - 优先使用 `MotionScheme.expressive()` 物理弹簧 token，不手写死板线性时长。
   - **Spatial（带轻微回弹，阻尼 0.6–0.8）**：用于位置、缩放、旋转、圆角形变（页面转场、弹窗入场、按钮按压形变、FAB 展开、Tab 指示器滑动）。
   - **Effects（阻尼 1.0，绝不回弹）**：仅用于颜色和透明度变化（遮罩淡入、态层变化、纯淡入淡出）。
   - **Reduced Motion**：系统关闭动画时停用位移/无限 morph，但必须保留颜色、选中态与进度数值等全部状态反馈；动效绝不阻塞用户点击。

6. **间距、触控与 Edge-to-Edge 安全区**
   - 统一用 `4dp / 8dp` 网格（Compact 页边距 `16dp`、Medium+ `24dp`、卡片内边距 `16–20dp`、按钮间隔 `8–10dp`）；所有可点元素触控目标 **≥48×48dp**（小尺寸按钮外扩热区）。
   - 全屏与底部操作必须按真实 `WindowInsets.safeDrawing` / `navigationBars` / `imePadding` 避让状态栏、刘海、手势条与输入法；全屏覆盖层（如编辑器）只消费一次 IME inset，绝不靠写死 `bottom = 56.dp` 赌边距。

## 二、组件选型与使用边界

| 需求场景 | 首选 Expressive 组件 | 必须遵守的边界 |
| --- | --- | --- |
| 按钮层级 | `Button`（主）> `FilledTonalButton`（次）> `OutlinedButton`（辅助）> `TextButton`（弱操作） | 一处只留 1 个主按钮；统一启用 `shapes = ButtonDefaults.shapes()` 按压形变；有直观对应图标时加 Leading Icon 强化识别；标签动词短称单行不折行（`maxLines = 1, softWrap = false`） |
| 图标按钮 / 切换图标 | `IconButton` / `FilledTonalIconButton` / `FilledIconButton` / `OutlinedIconButton` 及对应 `Toggle` 变体 | 支持 XS–XL 五档高度 × Narrow/Default/Wide 三档宽度 × Round/Square；启用 `IconButtonDefaults.shapes()` / `toggleableShapes()`；Toggle 未选 Outlined、选中 Filled；必配 `contentDescription` 与 `PlainTooltip` |
| 互斥筛选 / 视图切换 | Connected `ButtonGroup`（2dp 缝隙，选中态形变 Full） | 替代旧 `SegmentedButton`；支持图文或纯图标；不用于独立二态开关设置项 |
| 主动作 + 衍生动作 | `SplitButton`（主按钮 + 下拉尾按钮） | 尾按钮须表达展开/收起并旋转形变；菜单与尾按钮对齐；主按钮不因菜单展开变色 |
| 2–6 个相关浮动动作 | `FAB Menu`（从 FAB 展开 56dp 胶囊项） | 只承载 2–6 个紧密相关动作；不用于 Extended FAB；不用 M2 stacked small FAB |
| 二级页/详情底部操作 | `FloatingToolbar`（64dp 高、Full 圆角）或悬浮操作条 | **严禁与 `NavigationBar` 同时出现**——进详情/二级页隐藏主底栏后才能放 FloatingToolbar |
| 顶层主导航 | Compact 用 `ShortNavigationBar` / `NavigationBar`（3–5 项）；Medium+ 用 `WideNavigationRail` / `NavigationRail`（3–7 项） | 目的地固定；图标未选 Outlined、选中 Filled；**平板/横屏绝不把底栏拉宽**；Expanded Rail 替代旧抽屉 |
| 顶栏 | Small（64dp）/ Medium・Large Flexible / Search App Bar | 尾部只放 **1–2 个**图标动作，至多 1 个 Filled/Tonal 高亮；操作多时转 Toolbar 或菜单，不用纯文字钮塞满顶栏；滚动用填充色分隔不用阴影 |
| 菜单与选项列表 | Expressive `Menu`（Standard 日常 / Vibrant Tertiary 高强调） | 优先用小间隙或细分割线对相关动作分组（不逐项画粗线）；常用动作配 Leading Icon（装饰性）与 Trailing 快捷键/Badge |
| 标签页与筛选标签 | `PrimaryTabRow`（纯字 48dp / 图文 64dp）；`Chips`（Assist / Filter / Input / Suggestion） | Chips 成组出现不单放；Filter 选中显勾选图标；Tab 图标须简洁易辨，复杂分类用纯文字 |
| 卡片与列表 | 列表用 Segmented / Expressive List（56 / 72 / 88dp，外 24 / 内 4 / 缝 2）；独立主体用 Filled / Elevated / Outlined `Card` | **不把每个列表项做成厚卡片墙**；卡片按强调度选用变体（Filled < Elevated < Outlined），不混搭堆叠阴影 |
| 短等待 vs 进度条 | `<5s` 短等待用 `ContainedLoadingIndicator` / `LoadingIndicator`；明确进度用 `LinearWavyProgressIndicator` / `CircularWavyProgressIndicator` | LoadingIndicator 绝不做纯装饰，也不替代可算进度的下载条；波浪进度条必配真实数值/百分比，禁假进度 |
| 提示与角标 | `PlainTooltip`（图标说明）/ `RichTooltip`（标题+说明+操作）；`Badge`（Small 圆点 / Large 计数） | 悬停/长按纯图标按钮必配 PlainTooltip；Badge 贴在图标或导航项右上角 |
| 弹窗与弹层 | Basic Dialog（28dp 圆角） / Modal BottomSheet（顶 28dp + `32×4` 拖手） | **一次只做一件事**；Dialog 底部操作栏最多放主+次两个按钮（备用链接/辅助操作收进正文区或 BottomSheet）；普通轻反馈用 Banner / Snackbar |

## 三、响应式五档断点、手机横屏分治与自适应五问

按**当前窗口宽度**（`WindowSizeClass` / `BoxWithConstraints`）适配，同时必须把**手机矮横屏**（`smallestScreenWidthDp < 600` 且横屏，如 `890×400dp`）与**平板**（`smallestScreenWidthDp >= 600`）严格分治：平板竖横一律保持标准尺寸，仅手机矮横屏启用紧凑缩放与矮屏排版。

| 断点 / 形态 | 窗口尺寸特征 | 常见形态 | Pane 数 | 主导航 | 内容宽与密度策略 |
| --- | --- | --- | --- | --- | --- |
| Compact | 宽 `<600dp` | 手机竖屏、折叠屏合盖 | 1 | Bottom Bar | 满宽（左右 `16dp`），标准尺寸 |
| **手机矮横屏** | `sw < 600dp` 且横屏（高常 `<480dp`） | 手机横屏 | 2（推荐） | 紧凑 Rail（`64–68dp`） | 启用自适应字号倍率 + 紧凑顶栏（`42–44dp`）/内嵌搜索/紧凑弹层 |
| Medium | 宽 `600–839dp`（`sw ≥ 600`） | 平板竖屏、折叠屏展开 | 1（推荐）或 2 | Collapsed Rail（`80dp`） | 保持标准尺寸；列表/卡片可双列 |
| Expanded | 宽 `840–1199dp`（`sw ≥ 600`） | 平板横屏、小桌面 | 2（推荐） | Rail（`96dp`）/ Expanded Rail | 保持标准尺寸；详情/表单设 `widthIn(max = 720.dp)` |
| Large | 宽 `1200–1599dp` | 大桌面 | 2 | Rail / Expanded Rail | 主内容 `max = 1200–1440dp` |
| Extra-large | 宽 `≥1600dp` | 超宽屏 | 2–3 | Expanded Rail | 禁止单列拉满整屏 |

每次做宽屏或横屏适配，按顺序检查五问：**Reveal**（多出的空间展示什么辅助信息）、**Divide**（是否拆为 List-Detail 双栏；预览类工具左纯预览、右参数列表）、**Resize**（限制单行最大阅读宽度）、**Reposition**（居中或对齐辅助栏，宽屏工具页搜索框优先内嵌顶栏）、**Swap**（底栏换 Rail、紧凑弹窗换内联面板；顶栏动作显隐按可用宽度 `wide` 决定，绝不按 `compact` 反向隐藏）。

## 四、高频反模式（设计、实现与评审必拦）

1. **主按钮扎堆**：同一卡片或弹窗并排两个主色 `Button` 抢焦点（正确：1 个 `Button` + 其余降级为 `FilledTonalButton` / `OutlinedButton` / `TextButton`）。
2. **窄屏横排挤爆**：把说明文字 + 多个按钮硬塞进一行 `Row`，导致贴边、按钮文案折成两行或操作栏溢出（正确：错误/状态区做成独立圆角卡片，上文下钮或合理折行，按钮用 2–4 字短动词）。
3. **传 `shape =` 吃掉形变**：在 Compose Material3 1.5 里给按钮传 `shape = RoundedCornerShape(...)` 会覆盖默认按压形变，必须用 `shapes = ButtonDefaults.shapes()`（图标按钮用 `IconButtonDefaults.shapes()`）。
4. **双底栏 / 遮挡列表**：`FloatingToolbar` 与 `NavigationBar` 同屏，或悬浮卡片盖住列表最后一项 / FAB（正确：一级页共享底条用 `Column` 独立停靠槽位，二级页收起底栏再放工具栏）。
5. **退出动画内容闪断**：`AnimatedContent` 只传枚举状态却在内容里读外部已变更的 `stage`，导致退出帧瞬间变空；应直接传携带快照的 sealed state 并配 `contentKey = { it::class }`。
6. **纯文字硬代通用图标 / Emoji 充图标**：把深浅色切换、刷新、搜索、收藏、视图切换做成干巴巴的纯字按钮（如「深色」「浅色」），或拿 🌙 / ☀️ / ⚙️ 当图标；应改用 Material Symbols 图标按钮（配 `PlainTooltip`）或图标 + 短文字。
7. **文字区滥用抽象形状**：把 `Cookie`、`SoftBurst` 或 `48dp` 圆角直接套在多行正文、表单或列表卡上。
8. **伪 M3 样式**：沿用 M2 阴影叠卡片、App Bar 塞满文字钮或多个主色钮、固定亮色背景、硬编码底部 `dp` 代替安全区、无视 `1.3× / 2.0×` 字体缩放。
9. **手机横屏与平板混用 / 顶栏按 `compact` 反向收起**：把手机矮横屏当平板放大或把紧凑态污染到平板，或用 `if (!compact)` 控制顶栏按钮导致竖屏按钮反比横屏多（正确：以 `smallestScreenWidthDp < 600 && isLandscape` 隔离手机紧凑态，顶栏动作显隐按可用宽度 `wide` 分层）。
10. **弹窗与 BottomSheet 丢失 `LocalDensity` 缩放**：在 Compose 独立窗口里直接放 `Dialog` / `ModalBottomSheet` 导致全局字号与手机横屏缩放被系统重置，弹窗文字与控件突兀偏大（正确：进入窗口前捕获宿主 `LocalDensity` 并在内容外层重新注入，手机矮横屏同步按 `~0.86x` 收紧控件并补偿 `fontScale`）。
11. **原地切换误加回弹缩放导致抖动**：设置详情或状态卡片原地切换内容时叠 `scaleIn(0.985f)` + 弹簧回弹，看起来像原地抖动（正确：原地替换内容使用无回弹淡入淡出 `tween`）。

## 五、按需查阅的详细参考

- **完整数值 Token、图标系统、组件精确 dp 规格与 Web CSS 动效曲线**：需要查 10 级圆角全表、30 档字阶、Material Symbols 四大可变轴与图文选型矩阵、状态层/Elevation/间距、全部组件精确尺寸，或做 HTML/CSS 原型时，读 [`references/tokens-and-components.md`](references/tokens-and-components.md)。
- **Jetpack Compose Material3 1.5+ 实操 API 与避坑**：在 Android Compose 项目中写 M3 Expressive 代码（`MaterialExpressiveTheme`、`MaterialShapes` 35 形状、`ButtonDefaults.shapes()`、`IconToggleButton` 与 `PlainTooltip`、`Icons.AutoMirrored`、`ContainedLoadingIndicator`、`LinearWavyProgressIndicator`、`SplitButtonLayout`、`ButtonGroupDefaults`、分段列表模式、图标缩放与 1.5 破坏性变更）时，读 [`references/compose-m3-expressive.md`](references/compose-m3-expressive.md)。
- **手机矮横屏与平板双栏规范、Overlay Density 缩放与避坑**：做手机横屏紧凑适配、平板 List-Detail 双栏、预览工具左预览右控制、宽屏顶栏内嵌搜索、原地切换防抖动，或修复 `Dialog` / `ModalBottomSheet` 横屏字号/尺寸偏大时，读 [`references/phone-landscape-and-tablet.md`](references/phone-landscape-and-tablet.md)。

## 六、交付前核查

- [ ] **视觉层级**：每屏主操作 3 秒内可识别；卡片层级靠 surface container 色调区分而非阴影；页面标题不超过 `Title Large`（启动页 Hero 除外）；无文字密集容器套用抽象 shape；嵌套圆角满足 `inner = outer - padding`；分组标题与上下卡片保留呼吸留白。
- [ ] **图标与文字搭配**：通用快捷操作与二态开关优先用 Material Symbols 图标（或图标 + 短文字）而非纯文字/Emoji；同一区域图标风格一致、选中态切 Filled、方向类图标走 `AutoMirrored`；纯图标配 `contentDescription` 与 `PlainTooltip`，图文共存时图标设 `contentDescription = null`。
- [ ] **控件与导航**：按钮主次分明且启用按压形变；单行短动词无异常折行与贴边；App Bar 动作按可用宽度分层（宽屏可内嵌搜索并展开高频动作，窄竖屏克制收入菜单）；`FloatingToolbar` 不与 `NavigationBar` 同屏；短等待用 `LoadingIndicator`、明确进度用波浪进度条配真实数值；弹窗操作栏不拥挤。
- [ ] **响应式、手机横屏与独立窗口**：手机竖屏 / 手机矮横屏 / 平板三态隔离互不污染；双栏首帧非空时不闪空态，预览类工具左纯预览右选项；`Dialog` / `ModalBottomSheet` 均还原宿主 `LocalDensity` 且在手机横屏比例协调；状态栏、刘海/挖孔、导航条、IME 安全区无遮挡且不重复消费。
- [ ] **动效与无障碍**：空间位移走 spatial、颜色/透明度与原地内容切换走无回弹 effects/`tween`；浅色/深色/动态色对比度达标且无重复动态取色项；触控目标 ≥48×48dp（紧凑横屏图标热区合理外扩）；`1.3× / 2.0×` 字体与 Reduced Motion 下信息与操作均完整。
