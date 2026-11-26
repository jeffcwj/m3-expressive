# Jetpack Compose Material3 1.5+ Expressive 实操参考

本参考基于已验证的 `androidx.compose.material3:material3:1.5.0-beta01`（Compose 1.12 / BOM `2026.09.00`）真实 API 整理。

## 1. 依赖与主题接线

- **最低前提**：Material3 正式版 1.4.0 中大量 Expressive API 仍为 `internal`，需使用 `material3:1.5.0-beta01` 及以上；`material3-ripple 1.5` 要求 `minSdk >= 24`。
- **注解**：文件顶部加 `@file:OptIn(androidx.compose.material3.ExperimentalMaterial3ExpressiveApi::class)`。
- **主题容器**：用 `MaterialExpressiveTheme` 替换旧 `MaterialTheme`：

```kotlin
MaterialExpressiveTheme(
    colorScheme = colorScheme,
    motionScheme = MotionScheme.expressive(),
    typography = AppTypography,
    content = content,
)
```

- **Emphasized 字阶**：Material3 1.5 的 `Typography` 原生自带全部 15 个强调属性，直接通过 `MaterialTheme.typography.titleMediumEmphasized`、`headlineLargeEmphasized`、`labelLargeEmphasized` 等调用（与 15 个常规字阶并存）。
- **弹簧动效规格**：直接从主题取用，不手写 magic number：
  - 空间运动：`MaterialTheme.motionScheme.fastSpatialSpec()` / `defaultSpatialSpec()` / `slowSpatialSpec()`
  - 颜色/透明度：`MaterialTheme.motionScheme.fastEffectsSpec()` / `defaultEffectsSpec()` / `slowEffectsSpec()`

---

## 2. 按钮形变与 Expressive 组件 API 映射

### 2.1 按钮按压形变（最易遗漏）
`Button`、`FilledTonalButton`、`ElevatedButton`、`OutlinedButton`、`TextButton` 均有 `shapes: ButtonShapes` 重载；图标按钮用 `IconButtonDefaults.shapes()`：

```kotlin
Button(
    onClick = onPrimary,
    shapes = ButtonDefaults.shapes(), // 必须用 shapes=，传 shape= 会关闭按压形变
    modifier = Modifier.heightIn(min = 48.dp),
) { /* ... */ }

FilledTonalButton(
    onClick = onSecondary,
    shapes = ButtonDefaults.shapes(),
) { /* ... */ }

FilledIconButton(
    onClick = onToggle,
    shapes = IconButtonDefaults.shapes(),
) { /* ... */ }
```

### 2.2 图标按钮、二态切态与 Tooltip（深浅色/收藏/工具栏范式）
通用二态开关（深浅色切换、收藏、静音、列表/网格切换）优先使用 `IconToggleButton` / `FilledTonalIconToggleButton`（带 `IconButtonDefaults.toggleableShapes()`），未选显示 `Icons.Outlined.*`、选中切 `Icons.Filled.*`，并配 `TooltipBox` + `PlainTooltip`（长按/悬停提示动作）：

```kotlin
TooltipBox(
    positionProvider = TooltipDefaults.rememberTooltipPositionProvider(),
    tooltip = { PlainTooltip { Text(label) } },
    state = rememberTooltipState(),
) {
    FilledTonalIconToggleButton(
        checked = darkMode,
        onCheckedChange = onToggleDarkMode,
        shapes = IconButtonDefaults.toggleableShapes(),
    ) {
        Icon(
            imageVector = if (darkMode) Icons.Filled.DarkMode else Icons.Outlined.LightMode,
            contentDescription = label, // 纯图标按钮必须写明动作；图文共存时则传 null
        )
    }
}
```

- **尺寸与 Vibrant 色阶**：`IconButtonDefaults` 提供 `extraSmallContainerSize` / `smallContainerSize` / `mediumContainerSize` / `largeContainerSize` / `extraLargeContainerSize`（支持 Narrow / Default / Wide）与 `iconButtonVibrantColors()` / `iconToggleButtonVibrantColors()`。
- **RTL 镜像图标**：返回、前进、发送、列表、新窗口打开等方向类图标，一律从 `Icons.AutoMirrored.Outlined.*` / `Icons.AutoMirrored.Filled.*` 引入，不再使用已废弃的非镜像版本。
- **按钮内图文共存**：Leading Icon 尺寸取 `18.dp`（默认按钮）或 `20–24.dp`（中大按钮），间距 `6–8.dp`，图标 `contentDescription = null`（由按钮文字承担语义）。

### 2.3 核心 Expressive 原生组件速查

| 设计组件 | Compose Material3 1.5 API | 关键要点 |
| --- | --- | --- |
| Connected Button Group | `ToggleButton` + `ButtonGroupDefaults.connectedLeadingButtonShapes()` / `connectedMiddleButtonShapes()` / `connectedTrailingButtonShapes()` + `ButtonGroupDefaults.ConnectedSpaceBetween` | 选中使用 Full 圆角形变；单选/多选清晰 |
| Standard Button Group | `ButtonGroup` + `ButtonGroupScope` | 超宽溢出自动收进 `ButtonGroupDefaults.OverflowIndicator` |
| Split Button | `SplitButtonLayout(leadingButton = { SplitButtonDefaults.LeadingButton(...) }, trailingButton = { SplitButtonDefaults.TrailingButton(...) })` | 尾钮图标随 `checked` 旋转 `180f` 并补 `contentDescription` |
| FAB Menu | `FloatingActionButtonMenu` + `ToggleFloatingActionButton` + `FloatingActionButtonMenuItem` | 控制在 2–6 项，返回键先收起菜单 |
| Floating Toolbar | `HorizontalFloatingToolbar` / `VerticalFloatingToolbar` + `FloatingToolbarDefaults` | 进入二级页/详情页隐藏底部 `NavigationBar` 后使用 |
| Flexible Navigation Bar | `ShortNavigationBar` / `ShortNavigationBarItem` | 3–5 项；Compact 窗口使用 |
| Collapsed / Expanded Rail | `WideNavigationRail` + `WideNavigationRailItem` + `rememberWideNavigationRailState()` | Medium+ 窗口使用；展开态替代 Drawer |
| Loading Indicator | `ContainedLoadingIndicator(Modifier.size(48.dp))` / `LoadingIndicator(Modifier.size(40.dp))` | 仅用于 `<5s` 短等待；不要同时配旋转动画 |
| Wavy Progress | `LinearWavyProgressIndicator(progress = { p })` / `CircularWavyProgressIndicator` | 确定进度传 lambda `progress = { ... }`，不确定省略参数 |

---

## 3. 35 种 MaterialShapes 与品牌/图标处理

`androidx.compose.material3.MaterialShapes` 提供 35 种内置几何形状，通过 `androidx.compose.material3.toShape()` 转为 Compose `Shape`（`@Composable` 扩展函数）：

- **基础与几何**：`Circle`、`Square`、`Slanted`、`Arch`、`Fan`、`Arrow`、`SemiCircle`、`Oval`、`Pill`、`Triangle`、`Diamond`、`ClamShell`、`Pentagon`、`Gem`
- **饼干与花瓣（Hero 徽章最常用）**：`Cookie4Sided`、`Cookie6Sided`、`Cookie7Sided`、`Cookie9Sided`、`Cookie12Sided`、`Clover4Leaf`、`Clover8Leaf`、`Flower`、`Puffy`、`PuffyDiamond`、`Bun`、`Heart`
- **放射与像素**：`Sunny`、`VerySunny`、`Burst`、`SoftBurst`、`Boom`、`SoftBoom`、`Ghostish`、`PixelCircle`、`PixelTriangle`

**常见坑点**：
1. **自适应应用图标（`R.mipmap.ic_launcher`）不能直接传给 `painterResource`**（Compose `painterResource` 不支持 `<adaptive-icon>`，运行时会抛异常）。
   - 若要着色放进 `MaterialShapes` 徽章：使用纯矢量前景 `R.drawable.ic_launcher_foreground`（注意自适应前景自带安全区留白，实际字形只占 108dp 画布的 ~35–40%，绘制时需按容器约 `1.15×` 放大并微调偏移）。
   - 若要原样显示系统桌面图标：使用 `AndroidView` + `ImageView.setImageResource(R.mipmap.ic_launcher)`。
2. **背景氛围形状克制**：至多 2 枚低透明度（`0.18–0.28f`）`primaryContainer` / `tertiaryContainer` 形状放在画布边缘，不在内容滚动区重复出现。

---

## 4. 高频工程模式与避坑清单

### 4.1 分段列表（Segmented List）
列表和设置项统一使用分段圆角替代逐项厚卡片（外圆角 `24dp`、内圆角 `4dp`、项间 `2dp`）：

```kotlin
fun segmentShape(index: Int, count: Int): Shape {
    val top = if (index == 0) 24.dp else 4.dp
    val bottom = if (index == count - 1) 24.dp else 4.dp
    return RoundedCornerShape(topStart = top, topEnd = top, bottomStart = bottom, bottomEnd = bottom)
}
```

未选底色用 `surfaceContainerLow`，选中底色用 `secondaryContainer`，按下时可轻微缩放 `0.98f`。

### 4.2 `AnimatedContent` 状态切换防闪断
页面底部或局部在「加载态 ↔ 错误态 ↔ 静默态」间切换时，**不要只把枚举当 `targetState` 而在内部读外部变化后的状态**（退出帧会瞬间变 null 导致硬切）。应把每态数据封装进 sealed interface 并用 `contentKey = { it::class }`（同一类状态仅更新文案时不重播进出场动画）：

```kotlin
private sealed interface BottomState {
    data class Loading(val text: String) : BottomState
    data class Error(val message: String, val canOffline: Boolean) : BottomState
    data object Quiet : BottomState
}

AnimatedContent(
    targetState = bottomState,
    contentKey = { it::class },
    label = "bottomState",
) { state -> /* 始终只消费 lambda 参数 state */ }
```

### 4.3 弹窗弹簧入场与操作栏防挤爆
- 对话框入场可在 `AlertDialog` 上叠加弹簧缩放与淡入（`scale: 0.88f -> 1f`, `dampingRatio = 0.62f`, `stiffness = Spring.StiffnessMediumLow`），保留系统窗口关闭动画。
- 操作栏只放主操作（`Button`）与最多一个弱取消/跳过（`TextButton`）；如果有「浏览器打开 / 复制链接 / 进入单机」等辅助操作，用 `OutlinedButton` 或 `FilledTonalButton` 放进弹窗正文底部，避免 `dismissButton = { Row { ... } }` 在窄屏下换行撞车。

### 4.4 一级页共享底栏 vs 二级页自动隐藏
- 像音乐软件迷你播放条这类一级主页共享底栏，优先用 `Box` 悬浮叠放在 `MainNav` 底部（卡片外侧保持透明、透出背后滚动列表），用 `onSizeChanged` 实测悬浮条高度并通过 `CompositionLocal` 下发给各一级页，各页滚动容器内部底部与底部 FAB 自动加上该高度——既做到透明悬浮，又保证滑到底部最后一项完整露出零遮挡。
- 进入任意二级页/详情页/全屏工具时隐藏共享底栏（注入高度归 `0.dp`）；在平板双栏模式下同步根据子页状态控制显隐。

### 4.5 Material3 1.5 常见迁移坑
- `MenuAnchorType` 已重命名为 `ExposedDropdownMenuAnchorType`。
- `LocalClipboardManager` 已废弃，复制到剪贴板改用系统 `ClipboardManager` 或 `LocalClipboard`。
- `ListItem` 旧重载已废弃，优先使用 `content` 尾随 lambda 新签名。
- 自适应导航优先使用 `NavigationSuiteScaffold` + `ListDetailPaneScaffold`，并监听实际窗口尺寸（`BoxWithConstraints` / `WindowAdaptiveInfo`），矮窗口（`<520dp`）自动收紧 Hero 尺寸与纵向留白。
