# 手机矮横屏与平板双栏自适应设计规范（Android / Jetpack Compose）

本文档补充 `SKILL.md` 第三节，专门解决 **手机横屏（宽屏但极矮，如 `850–930 × 360–420dp`）** 与 **平板竖/横屏（`600–1200 × 600–1024dp`）** 共存时的布局、密度、动效与独立窗口缩放问题。

---

## 1. 三形态严格分治（严禁把手机横屏与平板混为一谈）

不要仅凭 `windowWidthDp >= 840dp` 套用同一套桌面/平板规格。现代手机横屏宽度虽已达 Expanded 档，但垂直可视高度只有 `360–430dp`，套用标准 M3 64dp 顶栏、52dp 搜索栏和 72dp 列表项会立刻挤爆屏幕；反过来，若把紧凑态误套到平板，平板会显得局促小气。

必须明确区分三种形态：

| 形态 | 判定条件 | 导航与栏数 | 尺寸与字号策略 |
| --- | --- | --- | --- |
| **手机竖屏** | `!isLandscape && smallestScreenWidthDp < 600` | 底栏（Bottom Bar），单栏 | 标准 M3 尺寸；极窄屏（`sw < 380dp`）字号可微缩 `0.95x` |
| **手机矮横屏** | `isLandscape && smallestScreenWidthDp < 600` | 紧凑侧栏（Narrow Rail `64–68dp`），双栏（`maxWidth >= 600dp`） | **启用紧凑横屏态**：按可视高度自适应缩字号 + 控件/留白同步收紧 |
| **平板（竖/横）** | `smallestScreenWidthDp >= 600` | 标准侧栏（Rail `80–96dp` / Expanded Rail），单或双栏 | **始终保持标准 M3 尺寸与 `1.0x` 字号**，绝不套用手机紧凑态 |

推荐在根主题向下提供两个独立的 `CompositionLocal`：
- `LocalPhoneLandscape`：`isLandscape && configuration.smallestScreenWidthDp < 600`
- `LocalCompactLandscape`：`phoneLandscape && userCompactModeEnabled`（所有平板恒为 `false`）

---

## 2. 手机矮横屏自适应字号与紧凑尺度基线

### 2.1 按可视高度自动缩放字号
当设备处于手机矮横屏时，按 `screenHeightDp` 阶梯计算自适应字号倍率，并与用户手动字号偏好相乘后限幅（`0.65f..2.0f`）：

```kotlin
fun computeAdaptiveFontMultiplier(
    isLandscape: Boolean,
    smallestScreenWidthDp: Int,
    screenHeightDp: Int,
): Float = when {
    isLandscape && smallestScreenWidthDp < 600 -> when {
        screenHeightDp <= 360 -> 0.82f
        screenHeightDp <= 420 -> 0.86f
        screenHeightDp < 520 -> 0.90f
        else -> 0.94f
    }
    !isLandscape && smallestScreenWidthDp in 1..379 -> 0.95f
    else -> 1.0f
}
```

### 2.2 手机矮横屏控件尺度对照（仅缩字号不缩控件会比例失调）

| 组件 / 元素 | 标准（手机竖屏 / 平板） | 手机矮横屏紧凑态 | 关键细节 |
| --- | --- | --- | --- |
| `TopAppBar` 高度 | `64dp` | `42–44dp` | 动作按钮 `34–36dp`，图标 `19dp`，副标题 `labelSmall` 单行省略 |
| `NavigationRail` 宽度 | `80–96dp`（平板可展开） | `64–68dp`（固定紧凑） | 顶部菜单/底部快捷按钮须与导航项严格水平居中对齐 |
| `PrimaryTabRow` 高度 | `48dp` | `36dp` | 保留底部 `0.5dp` 结构分隔线，便于区分标签栏与内容区 |
| 搜索栏 `PillSearchField` | `52dp`（独立一行） | `36–38dp`；**宽屏工具页内嵌顶栏 `32–36dp`** | 宽屏优先把搜索框嵌进 TopAppBar（宽 `172–220dp`），省出一整行垂直视野 |
| `FilterChip` 筛选行 | `34–36dp` | `30dp`（`labelSmall`） | 外包 `LocalMinimumInteractiveComponentSize provides Dp.Unspecified` 去隐形 48dp 上下留白；多组筛选默认折叠由顶栏筛选图标展开 |
| 列表行 / 分段项 | 最小高 `56–72dp`，内边距 `16dp` | 最小高 `46–50dp`，内边距 `10–12dp` | 保持分段列表形态（外圆角 `20–24dp` / 内圆角 `4dp` / 缝隙 `2dp`） |
| 输入框 / 操作按钮 | `48–56dp` | `38–44dp` | 横排双输入框（如地址 + 端口）短标签加 `maxLines = 1, softWrap = false` 防折行 |
| 悬浮按钮 / 保存栏 | `ExtendedFloatingActionButton` | `40dp` 高胶囊 `Surface` FAB | 有未保存修改才弹出保存 FAB，不在矮屏常驻一整条底部状态卡片 |
| 分区标题间距 | `top 8–14dp, bottom 4dp` + 组间 `8dp` | `top 4–8dp, bottom 2dp` + 组间 `4dp` | 标题与上下分段卡片必须保留呼吸留白，不紧贴卡片边缘 |
| 结构分隔线 | `0.5.dp`, `outlineVariant.copy(alpha = 0.5f)` | 同左 | 侧栏边缘、List-Detail 中缝、TabRow 底部保持同一线宽与透明度 |

---

## 3. 宽屏与横屏双栏排版模式

### 3.1 顶栏动作按「可用宽度」分层（严禁按 `compact` 反向隐藏）
- **正确原则**：顶栏放几个动作按钮取决于**水平可用宽度**（`wide = maxWidth >= 600.dp`），而不是 `compact`。
  - **宽屏（手机横屏 & 平板，`wide == true`）**：空间充裕，直接将搜索框内嵌顶栏，并展开高频动作（筛选、撤销、重做、对比表/视图切换），减少二级点击。
  - **窄屏（手机竖屏，`wide == false`）**：顶栏保持克制（搜索切换图标、筛选图标、撤销、更多 `⋮`），将重做、表格切换等次高频动作收入 `⋮` 菜单；搜索框点击图标后再在顶栏下方展开。
- **反例**：写 `if (!compact)` 展示更多按钮，会导致「更窄的手机竖屏按钮比更宽的手机横屏还多」的反直觉缺陷。

### 3.2 List-Detail 双栏细节
- **统一干净底色**：左列表与右详情容器统一使用 `surface`（配合 `0.5dp` 细分隔线划分边界），列表项/卡片用 `surfaceContainerLow`，选中项用 `secondaryContainer`。避免把整个右栏详情页套在更深的 `surfaceContainer` 灰底上，以免层次发闷。
- **双栏首帧与数据源切换不闪空态**：在双栏模式（`!singlePane`）且列表非空时，详情展示 key 应同步兜底为 `currentKey ?: lastValidKey ?: keys.firstOrNull()`，不要等 `LaunchedEffect` 异步导航后才赋值——否则首帧或切换分类瞬间右侧会闪现「无内容 / 不支持」空态文案。
- **共享顶栏通栏对齐**：若左右两栏属于同一顶层概念（如主资源页左概览右下载），顶部主标题栏横跨两栏之上，避免左侧有大标题、右侧直接顶天。
- **列表项风格一致**：同一列表提供多档信息密度（如极简 / 标准 / 详细）时，保持同一套 Expressive 分段圆角与色调语言，只增减信息字段，不在某一档突然切换回老式独立厚卡片风格。
- **单列扫描型列表不硬拆多列**：玩家列表、规则键值表等强调快速竖向扫读的清单保持单列，避免在宽屏硬拆多列破坏视线流。
- **多标签防挤爆**：详情页大量标签在宽屏可默认限制行数或提供横向滚动/展开，防止标签区吃掉半屏高度。

### 3.3 预览 / 媒体 / 3D 检查类工具双栏
- **左纯预览 + 右参数列表**：宽屏下左栏**只放 3D/图片/视频预览卡片并占满高度**；把隐藏部件、部件折叠树、涂装/动作选择、属性信息全部放进右侧独立滚动 `LazyColumn` 顶部。
- 这样展开几十个部件开关时，右侧独立滚动、左侧预览始终完整可见，支持边调部件边实时观察预览效果。

### 3.4 局部内容原地切换动效（防原地抖动）
- 当 `AnimatedContent` 在固定区域内**原地替换内容**（例如双栏设置切换右侧分类、详情页切换局部状态卡片）时，使用**无回弹纯淡入淡出**（`fadeIn(tween(160)) togetherWith fadeOut(tween(110))`）。
- 避免给原地切换叠 `scaleIn(0.985f, defaultSpatialSpec())`：极小幅度的缩放配合弹簧过冲会在肉眼观感上变成「界面在原地抽搐抖一下」。弹簧回弹仅用于弹窗进场、按钮按压形变、页面推入等有明显空间位移/形变的场景。

---

## 4. Compose 独立窗口 `LocalDensity` 重置陷阱与统一缩放（关键避坑）

### 4.1 问题根因
在 Jetpack Compose（Android）中，`Dialog`、`BasicAlertDialog`、`AlertDialog`、`ModalBottomSheet`（以及 `DropdownMenu` 使用的 `Popup`）都会创建独立的 Android 窗口和 `AndroidComposeView`。新窗口挂载 `ProvideAndroidCompositionLocals` 时会**用系统原始 `Density(context)` 覆盖父组合树的 `LocalDensity`**。

后果：
1. 应用在根 `Theme` 中通过 `LocalDensity provides scaledDensity` 注入的**用户全局字号缩放**和**手机横屏自适应字号倍率**在所有弹窗、底部弹层内全部失效；
2. 叠加标准 M3 `ListItem`（56–72dp）、`Button`（48dp）、`headlineSmall`（24sp）和 `24dp` 留白，弹窗在手机矮横屏里会显得巨大且与主界面格格不入。

### 4.2 统一解法：集中封装 Overlay Density
在全局弹窗与底部弹层封装层（如统一的 `AppAlertDialog`、`AppModalBottomSheet` 及所有自定义 `Dialog`）中，**在进入窗口前捕获宿主 `LocalDensity`**，并在窗口内容最外层重新注入：

```kotlin
/**
 * 还原被 Dialog / ModalBottomSheet 独立窗口重置的 LocalDensity。
 * - 非手机紧凑横屏（竖屏 / 平板）：原样还原宿主 Density，确保全局字号偏好在弹窗内一致生效。
 * - 手机紧凑横屏（scaleUiInCompact = true）：按 0.86x 收紧 dp 控件尺寸，并反向补偿 fontScale，
 *   使 1.sp = (d * 0.86) * (fs / 0.86) = d * fs，文字与主界面像素级同号，同时按钮/列表/留白整体协调收紧。
 * - 已自行做过横屏紧凑排版的全屏 Dialog：传 scaleUiInCompact = false，只还原字号不重复缩 dp。
 */
internal fun resolveOverlayDensity(
    inherited: Density,
    compact: Boolean,
    scaleUiInCompact: Boolean = compact,
): Density {
    if (!compact || !scaleUiInCompact) return inherited
    val uiScale = 0.86f
    return Density(
        density = inherited.density * uiScale,
        fontScale = inherited.fontScale / uiScale,
    )
}
```

落地要点：
1. **标准 `AlertDialog`（竖屏/平板）**：即使不走紧凑分支，也应对 `icon` / `title` / `text` / `confirmButton` / `dismissButton` 插槽重新 `CompositionLocalProvider(LocalDensity provides inheritedDensity)`，保证全局字号缩放一致生效。
2. **手机矮横屏 `BasicAlertDialog`**：
   - `DialogProperties(usePlatformDefaultWidth = false)` + `Modifier.padding(horizontal = 24.dp, vertical = 10.dp).widthIn(min = 320.dp, max = 520.dp)`；
   - 外圆角 `22.dp`，内容内边距 `horizontal = 18.dp, vertical = 14.dp`，标题用 `titleMedium`（SemiBold），正文外包 `Modifier.weight(1f, fill = false)` 防止长正文挤掉底部按钮栏；
   - `Surface` 外层包裹 `CompositionLocalProvider(LocalDensity provides overlayDensity)`。
3. **手机矮横屏 `ModalBottomSheet`**：
   - `sheetState = rememberModalBottomSheetState(skipPartiallyExpanded = true)`（避免在 400dp 矮屏卡在半展开态来回跳动）；
   - `sheetMaxWidth = 560.dp`，顶部圆角 `20.dp`；
   - 拖动把手替换 M3 默认 48dp 占位为紧凑 `~18dp`（`32×4.dp` 胶囊 + `padding(top = 8.dp, bottom = 6.dp)`）；
   - `dragHandle` 与 `content` 内部包裹 `CompositionLocalProvider(LocalDensity provides overlayDensity)`；
   - 弹层内标题在紧凑横屏由 `headlineSmall`/`titleLarge` 降为 `titleMedium`，底部留白从 `32.dp` 收紧到 `14–16.dp`。
4. **自定义 `Dialog(...)`（标签选择器、全屏编辑器、文件导入等）**：逐一排查工程内直接调用 `Dialog(` 的位置，统一在 `Dialog` lambda 顶部重新注入 `LocalDensity`。

---

## 5. 横屏系统栏与主题配色实用细节

- **横屏挖孔沉浸**：开启横屏沉浸到摄像头区域时，Android 11+（API 30+）切换 `WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS`，低版本/关闭时保持 `SHORT_EDGES`，并结合 `WindowInsets.safeDrawing` / `displayCutout` 保证侧栏和按钮不被挖孔遮挡。
- **动态取色去重**：在 Android 12+ 上，「跟随系统动态取色」与「莫奈壁纸取色」底层均为 `dynamicLightColorScheme` / `dynamicDarkColorScheme`，效果完全一致。主题配色列表应合并为单一入口（如「跟随系统（莫奈取色）」），Android 11 及以下自动隐藏并回退默认色，同时在读配置时兼容历史存储键。
