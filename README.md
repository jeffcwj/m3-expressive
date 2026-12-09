# m3-expressive

Material 3 Expressive 通用设计与实现规范技能，覆盖官方设计原则、Token、组件选型边界、响应式五档布局与 Jetpack Compose Material3 1.5+ 实操避坑。

## 内容结构

- `SKILL.md`：核心原则、色彩/圆角/字阶/图标与图文搭配/动效/安全区速查、组件使用边界、五档响应式断点与五问、高频反模式与交付核查清单。
- `references/tokens-and-components.md`：完整 10 级圆角、30 档字阶（15 Baseline + 15 Emphasized）、Material Symbols 四大可变轴与图文选型矩阵、状态层/Elevation/间距、Compose 弹簧与 Web CSS `cubic-bezier` 曲线及全量组件精确 dp 规格。
- `references/compose-m3-expressive.md`：基于 `material3:1.5.0-beta01+` 真实 API 核验的 Jetpack Compose 落地指南（`MaterialExpressiveTheme`、`MaterialShapes` 35 形状、`ButtonDefaults.shapes()`、`IconToggleButton` 与 `PlainTooltip`、`Icons.AutoMirrored`、分段列表、透明悬浮底条、`AnimatedContent` 防闪断与 1.5 迁移坑点）。
- `references/phone-landscape-and-tablet.md`：手机矮横屏与平板双栏自适应规范（三形态严格分治、手机横屏紧凑尺度与自适应字号、宽屏顶栏内嵌搜索与按宽度分层、预览类左图右控双栏、原地切换防抖动，以及 Compose `Dialog`/`ModalBottomSheet` 独立窗口 `LocalDensity` 重置修复模板）。
- `agents/openai.yaml`：技能展示元数据。

## 怎么用

安装后在对话中直接提及「按 M3 Expressive / M3 Exp」或手动调用 `/m3-expressive` 即可生效；修改界面文案时推荐配合 `ui-copy` 一起使用。

## 安装与换机迁移

- Windows（PowerShell）：
  ```powershell
  git clone https://github.com/jeffcwj/m3-expressive.git "$HOME\.agents\skills\m3-expressive"
  New-Item -ItemType Junction -Path "$HOME\.claude\skills\m3-expressive" -Target "$HOME\.agents\skills\m3-expressive"
  ```
- macOS / Linux：
  ```bash
  git clone https://github.com/jeffcwj/m3-expressive.git ~/.agents/skills/m3-expressive
  ln -s ~/.agents/skills/m3-expressive ~/.claude/skills/m3-expressive
  ```
