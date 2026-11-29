# QQ 美化 · Material 3（qqmoremd）

基于 **LSPosed / libxposed API 102** 的 **QQ 换肤 / Material You 主题模块**。

| 项目 | 值 |
| --- | --- |
| 应用 ID | `io.github.haperwu.qqmoremd` |
| 目标宿主 | QQ `com.tencent.mobileqq` **9.3.85** |
| 模块版本 | 0.1.0（versionCode 1） |
| Xposed API | 102（需 LSPosed 2.x + root） |
| 源码 | <https://github.com/HaperWu/qqmoremd> |

---

## 它做什么

QQ 自带的夜间模式 / 主题包都不是 Material Design 3 那一套，想跟随系统壁纸取色、自由选色板风格，只能靠改主题包或换图标包。

本模块走另一条路：**不碰 QQ 的 APK、不装主题包、不改 QQ 自身设置**，而是在 QQ 进程里拦截「取色」这一动作，把 QQ 原本要用的颜色翻译成 Material You 色板里的对应角色色。

- **纯运行时换肤**：不写 QQ 的 data 分区，不下载任何东西。
- **Material You 优先**：配色由 Material Color Utilities 从种子色推导，跟随系统动态取色（Android 12+），提供 6 种官方色板风格。
- **克制可控**：换肤强度分档（关闭 / 基础 / 完整），系统栏样式独立开关，随时可以整体退回 QQ 原貌。
- **自绘设置页**：模块自带 Compose 设置页，可选 Material 3 或 Miuix 两种界面风格。

### 核心能力

| 能力 | 说明 |
| --- | --- |
| MD3 动态配色 | 从系统壁纸取色作种子色，生成整套 Material 3 角色色并套用到 QQ |
| 手动种子色 | 关闭动态取色后，用 `#RRGGBB` 指定种子色 |
| 6 种调色板风格 | TonalSpot / Vibrant / Expressive / Content / FruitSalad / Neutral |
| 三级换肤命中 | 资源 ID 命中 → 颜色原值命中 → 运行时色调归类 |
| 沉浸式系统栏 | 状态栏 / 导航栏背景与图标明暗，各自独立开关 |
| 圆角统一 | 统一 `mq_corner_radius` 圆角矩形 / 胶囊背景 |
| 强制深色文字 | 浅色模式下把过浅的文字压成 on_surface，避免浅底浅字 |
| QQ 内悬浮面板 | 在 QQ 界面内直接开关各项能力，不用反复退出重进设置页 |
| 跨进程配置同步 | 模块 App → 宿主 QQ 的设置下发（含宿主回写广播） |
| QQ 自有资源树接管 | 接管 `SkinEngine` / `QUITintHelper`，把 QQ 自己 `r/` 树里的颜色与 9-patch 图片换成色板色（**顶栏已实测换色成功**） |
| v2 主题引擎接管 | 接管 `com.tencent.theme.v2.loader.b` 与 `com.tencent.theme.v2.attr.b`，把 v2 主题的取色 / 取图换成色板色（**已实测换色成功**） |
| 会话列表换色 | 拦会话列表颜色的唯一出口 + 行背景装配，把白底换成色板底色（**已实测换色成功**，白底 35.93% → 0.99%） |
| 颜色普查诊断 | 统计宿主里各颜色原值的角色判定情况 |
| 换肤分组诊断 | 按分组二分定位是哪一层 Hook 出的问题 |

---

## 环境要求

- **LSPosed 2.x**（支持 Xposed API 102）+ root
- Android 8.0（API 26）及以上；系统动态取色需要 Android 12+
- QQ `com.tencent.mobileqq`（实测 9.3.85）

## 安装

1. 在 LSPosed → 模块 中启用本模块，**作用域勾选 QQ（`com.tencent.mobileqq`）**。
2. 强杀重启 QQ（部分设置项需要重启 QQ 生效）。
3. 打开模块设置页调整配色；也可直接在 QQ 内用悬浮面板快速开关。

设置页入口：

```bash
adb shell am start -n io.github.haperwu.qqmoremd/.ui.ConfigActivity
```

## 设置项速查

| 键名 | 含义 | 默认值 | 需要重启 QQ？ |
| --- | --- | --- | --- |
| `mq_enabled` | 换肤总开关 | `1`（开） | 是 |
| `mq_ui_theme` | 模块设置页风格（material / miuix） | `material` | 否 |
| `mq_color_mode` | 配色模式：跟随系统 / 浅色 / 深色 | `0`（跟随系统） | 是 |
| `mq_dynamic_color` | 是否跟随系统壁纸取色 | `1`（开） | 是 |
| `mq_palette_style` | 调色板风格 | `0`（TonalSpot） | 是 |
| `mq_seed_color` | 手动种子色 | `#6750A4` | 是 |
| `mq_skin_level` | 换肤强度：关闭 / 基础 / 完整 | `2`（完整） | 是 |
| `mq_corner_radius` | 圆角半径（dp） | `16` | 是 |
| `mq_status_bar` | 状态栏样式（透明） | `1` | 否 |
| `mq_nav_bar` | 导航栏样式（透明） | `1` | 否 |
| `mq_force_dark_text` | 浅色模式强制深色文字 | `0`（关） | 是 |
| `mq_overlay_enabled` | QQ 内悬浮控制面板 | `0`（关） | 是 |
| `mq_log` | 调试日志（logcat） | `0`（关） | 否 |

> 逐条说明见源码仓库 `docs/使用说明.md`。

## 注意事项

- 模块只在运行期改变 QQ 读到的颜色值，**不修改 QQ 的任何资源文件与数据**。
- **换肤范围与 QQ 版本相关**：真机哨兵实测表明，真正由 QUI token 表驱动的是聊天气泡；顶栏走的是 QQ 自有资源树接管（已实测成功）；换肤强度分档就是用来控制覆盖范围的。
- QQ 升级后若某个界面未换色，属于宿主内部实现变化，可用「换肤分组诊断」二分定位；也可先用「关闭」档确认模块本身无异常。
- 若切换配色后 QQ 异常，强杀 QQ 恢复，并把 `mq_skin_level` 降到基础或关闭。

## 源码与文档

- 源码：<https://github.com/HaperWu/qqmoremd>
- `docs/使用说明.md` —— 面向使用者的设置项逐条说明
- `docs/FAQ.md` —— 常见问题排查
- `docs/LibXposed_API102_模块开发指南.md` —— API 102 逆向与开发指南
- `docs/qq_internals.md` —— QQ 9.3.85 内部结构侦察报告
- `docs/qq_skin_map.md` —— QQ 颜色资源映射表分析
- `docs/skin_loader.md`、`docs/list_background.md` —— 资源树加载链与会话列表背景分析

## 第三方组件

| 组件 | 版本 | 许可证 |
| --- | --- | --- |
| `io.github.libxposed:api` / `:service` / `:annotation` | 102.0.0 / 102.0.0 / 1.0.0 | Apache-2.0 |
| `androidx.compose.material3:material3` | 1.5.0 | Apache-2.0 |
| `androidx.activity:activity-compose` | 1.13.0 | Apache-2.0 |
| `androidx.core:core-ktx` | 1.13.1 | Apache-2.0 |
| `top.yukonga.miuix.kmp:miuix-*-android` | 0.9.5-rc01 | Apache-2.0 |
| `com.materialkolor:material-color-utilities-android` | 6.0.0 | Apache-2.0 |
| `org.jetbrains.kotlinx:kotlinx-coroutines-android` | 1.10.2 | Apache-2.0 |

> 本页仅承载模块说明与下载入口；源码许可与完整说明以源码仓库为准。
