# 历史更新

以下内容从原 README 迁入，保留各版本发布时的正文和验证范围；其中的“本版”“当前”等表述指对应历史版本。

[返回项目首页](README.md)

## 0.5.57 更新（历史）

版本号 `0.5.57`，构建号 `271`。本版汇总自 `0.5.55` 以来的更新。

- 组合卡片支持添加 5G，切换后会再次读取系统开关状态。磁贴显示系统 5G 开关状态，实际网络依赖设备、运营商和覆盖情况。修复首次打开成员列表时部分应用磁贴缺失的问题。
- 统一控制中心、通知、音乐卡片和音量浮窗的高光效果，改善异形卡片的内凹边缘和夜间底色。
- 提高浅色画布中图标与文字的可读性。当前配置经系统界面确认应用后显示“已应用”，原生模糊验证信息保留在诊断记录中，失败和等待状态仍会提示。

沿用原正式签名和五个 LSPosed 作用域。覆盖安装后重启 SystemUI，编辑布局后点「推送修改」。若准备降级，建议先导出配置备份。

归档验证记录：2,204 项单元测试、64 项发布工具测试和 12 项 Android 16 模拟器硬件渲染测试通过。HyperOS 真机上的 LSPosed 注入、5G 切换和原生模糊效果仍待验证。

[下载 0.5.57 正式 APK](https://github.com/Xposed-Modules-Repo/io.github.yudigaga.fusionstatusbar/releases/tag/271-0.5.57) · [0.5.57 更新、签名与验证范围](https://github.com/yudigaga/FusionStatusBar/releases/tag/v0.5.57)

## 0.5.55 更新（历史）

版本号 `0.5.55`，构建号 `269`。本版汇总自 `0.5.47` 以来的控制中心更新。

- 音乐卡片折叠后自动补位，支持单独调整未播放布局。三格长卡可临时缩至两格，播放时恢复。
- 组合卡片支持预设形状、自由拼接和逐角圆角编辑。缺角里可以放独立磁贴。
- 可隐藏系统控制中心底部的“编辑”按钮，默认关闭。修复壁纸画布与设置页之间切换后的属性弹窗问题。

沿用原签名和原有五个 LSPosed 作用域。覆盖安装后重启 SystemUI，编辑完布局后点「推送修改」。建议在降级前导出配置备份，旧版可能无法识别异形卡片和逐角设置。

实际显示与系统界面组件版本有关。未在 HyperOS 真机上验证本版的 LSPosed 注入和交互效果。

[下载 0.5.55 正式 APK](https://github.com/Xposed-Modules-Repo/io.github.yudigaga.fusionstatusbar/releases/tag/269-0.5.55) · [0.5.55 更新、签名与验证范围](https://github.com/yudigaga/FusionStatusBar/releases/tag/v0.5.55)

## 0.5.47 更新（历史）

版本号 `0.5.47`，构建号 `261`。相对已发布的 `0.5.46`，主要更新：

- 新增“杂项 → 截屏 → 去除截图、录屏和投屏限制”，默认关闭，供本人已获授权的本机内容使用。开启后可在截图、录屏和投屏时显示应用标记为安全的窗口；原生敏感内容与设备策略检查继续执行，该选项与截屏剪贴板设置独立。
- “桌面 → 指纹快捷启动”的“解锁后按住时长”支持滑块及数字输入，范围 `400～1000` 毫秒，默认 `500` 毫秒；旧配置低于 `400` 毫秒时按 `500` 毫秒读取。
- 更新指纹快捷面板与模块预览的外观，加入光环、图标和标题的显现动画。“展开动画时长”为 `0～600` 毫秒，默认 `260` 毫秒，`0` 表示直接完成展开。

本版沿用已有五个 LSPosed 作用域。新截图选项需勾选 System（system / system_server）并整机重启后使用。指纹快捷启动需先在系统设置中开启并配置可用项，效果依赖兼容的原生面板。

构建、签名和自动化验证范围见主仓发布页。未进行真机安装、LSPosed 注入、目标 ROM 或运行性能验收。

[下载 0.5.47 正式 APK](https://github.com/Xposed-Modules-Repo/io.github.yudigaga.fusionstatusbar/releases/tag/261-0.5.47) · [0.5.47 更新、签名与验证范围](https://github.com/yudigaga/FusionStatusBar/releases/tag/v0.5.47)

## 0.5.46 更新（历史）

版本号 `0.5.46`，构建号 `260`。相对已发布的 `0.5.40`，主要更新：

- 控制中心的柔光玻璃、高光玻璃和自适应玻璃分别保存 `0～200%` 折射强度，默认 `100%`；设为 `0%` 仅关闭折射。
- 新增默认关闭的“展开时采样背景”：每次展开低分辨率采样一次下层非受保护画面，仅在内存中模糊处理，收起或锁屏等状态变化时清除。采样开关不随导出备份或预设转移，场景沿用本机选择。
- 补齐常见磁贴在添加列表和画布中的预览图标，为缺少有效标签的磁贴提供本地化名称，保留应用自定义名称和宿主图标。
- 调整画布缩放、磁贴形状和玻璃随移动及动画更新的绘制；自适应玻璃随壁纸明暗刷新系统菜单，处理音量轨道玻璃重复叠加。
- 玻璃折射与高光渲染警告遵循既有“模块日志”开关。

本版沿用已有五个 LSPosed 作用域。控制中心外观编辑后仍需推送到手机。

构建、签名和自动化验证范围见主仓发布页。未进行真机安装、LSPosed 注入、目标 ROM 或运行性能验收。

[下载 0.5.46 正式 APK](https://github.com/Xposed-Modules-Repo/io.github.yudigaga.fusionstatusbar/releases/tag/260-0.5.46) · [0.5.46 更新、签名与验证范围](https://github.com/yudigaga/FusionStatusBar/releases/tag/v0.5.46)

## 0.5.40 更新（历史）

版本号 `0.5.40`，构建号 `254`。相对已发布的 `0.5.39`，主要更新：

- 状态栏监测新增稳定数字宽度、智能避让、按充电或阈值显示及动态刷新；状态栏布局新增通知折叠计数与自动增强对比度。
- 状态栏空白处可选双击锁屏、长按执行动作、水平滑动调节亮度。
- 控制中心支持独立横屏布局、拖动吸附、自动折叠音乐卡片，以及随壁纸明暗变化的自适应玻璃；手动材质保持原选择。
- 新增自定义快捷磁贴，原生磁贴和组合成员可分别绑定单击、双击与长按动作，支持应用、桌面快捷方式、Intent、SEVO 链接及预设系统操作。
- 状态栏和控制中心可分别按应用、方向与时段切换场景；控制中心使用所选预设，场景规则与未推送草稿分开保存。
- 减少重复布局写入和宿主资源查询，调整后台配置同步与缓存更新，保留保存、同步和实际挂载的独立状态反馈。

新增自动策略与手势默认关闭，沿用已有五个 LSPosed 作用域。升级前可导出配置备份；控制中心编辑后仍需推送到手机。

正式包使用原证书签名并启用 R8，构建与验证记录见主仓发布页。未进行真机安装、LSPosed 注入、目标 ROM 或运行性能验收。

[下载 0.5.40 正式 APK](https://github.com/Xposed-Modules-Repo/io.github.yudigaga.fusionstatusbar/releases/tag/254-0.5.40) · [0.5.40 更新、签名与验证范围](https://github.com/yudigaga/FusionStatusBar/releases/tag/v0.5.40) · [功能与实施记录](https://github.com/yudigaga/FusionStatusBar/blob/main/docs/optimization-implementation-20261226.md) · [集中测试清单](https://github.com/yudigaga/FusionStatusBar/blob/main/docs/status-control-0.5.40-checklist.md)

## 0.5.39 更新（历史）

版本号 `0.5.39`，构建号 `253`。相对已发布的 `0.5.38`，主要更新：

- 新增“杂项 → 手势导航 → 隐藏小白条”，默认关闭。开启后隐藏全面屏手势提示条；在主显示屏的手势导航模式下，键盘未显示且未强制显示按钮时移除应用底部的导航占位，保留手势触控区域。
- 开关随配置保存和备份，旧配置缺少该字段时保持关闭。

本版沿用已有五个 LSPosed 作用域。

正式包的构建、签名和自动化验证结果见本版发布说明。本版没有设备、真实 LSPosed 回调或目标 ROM 验收，不能将本地验证视为实机效果确认。

[下载 0.5.39 正式 APK](https://github.com/Xposed-Modules-Repo/io.github.yudigaga.fusionstatusbar/releases/tag/253-0.5.39) · [0.5.39 更新、签名与验证范围](https://github.com/yudigaga/FusionStatusBar/releases/tag/v0.5.39)

## 0.5.38 更新（历史）

版本号 `0.5.38`，构建号 `252`。相对已发布的 `0.5.36`，主要更新：

- 新增“设置 → 模块维护 → 模块日志”，默认开启。关闭后，各注入进程读取新设置后停止 Fusion 主动写入的日志，保留历史和导出；该开关不控制 LSPosed 框架、系统或其他模块独立记录的日志。
- 调整多实例状态栏时钟与定时刷新：自定义格式按需每秒或每分钟更新，仅在有可见时钟且亮屏时定时更新；通知时钟也使用可见性调度。
- 调整通知高光玻璃的背景、文字对比度及边缘反光。对已识别的 OEM 透明背景配合调整可见标准通知中的中性文字，切换模板或关闭效果时恢复宿主颜色；不保证任意自定义通知或 ROM 的显示效果。

本版沿用已有五个 LSPosed 作用域。

正式包的构建、签名和自动化验证结果见本版发布说明。本版没有设备、真实 LSPosed 回调或目标 ROM 验收，不能将本地验证视为实机布局效果确认。

[下载 0.5.38 正式 APK](https://github.com/Xposed-Modules-Repo/io.github.yudigaga.fusionstatusbar/releases/tag/252-0.5.38) · [主仓发布页](https://github.com/yudigaga/FusionStatusBar/releases/tag/v0.5.38) · [0.5.38 更新、签名与验证范围](https://github.com/yudigaga/FusionStatusBar/blob/v0.5.38/docs/release-notes-v0.5.38.md)

## 0.5.36 更新（历史）

版本号 `0.5.36`，构建号 `250`。相对已发布的 `0.5.34`，本版包含以下布局修订：

- 包含 0.5.35 对隐藏闹钟图标后稳定布局空隙的修订。
- 修订隐私提示退出后的网速布局恢复。
- 沿用现有 19 项状态图标显示设置及五个作用域，没有新增 LSPosed 作用域。

正式包的构建、签名和自动化验证结果见本版发布说明。本版没有设备、真实 LSPosed 回调或目标 ROM 验收，不能将本地验证视为实机布局效果确认。

[下载 0.5.36 正式 APK](https://github.com/Xposed-Modules-Repo/io.github.yudigaga.fusionstatusbar/releases/tag/250-0.5.36) · [主仓发布页](https://github.com/yudigaga/FusionStatusBar/releases/tag/v0.5.36) · [0.5.36 更新、签名与验证范围](https://github.com/yudigaga/FusionStatusBar/blob/v0.5.36/docs/release-notes-v0.5.36.md)

## 0.5.34 更新（历史）

版本号 `0.5.34`，构建号 `248`，使用正式证书和 Release R8。主要更新：

- 新增 19 项状态栏图标显示设置。
- 高光玻璃在 OEM 私有模糊能力未知时使用可恢复的 Canvas 兼容表面；不代表原生 MiGlass 实现。
- 调整通知背景绘制与恢复、通知时钟边界，以及网速布局和生命周期处理。

本次验证：Release R8 构建及正式证书签名完成，`lintVitalRelease` 通过。0.5.34 未重跑单元测试，未运行完整 lint。0.5.33 历史记录中的 `1,852` 项中有 `26` 项失败，与 0.5.32 基线失败集一致，但不构成 0.5.34 的测试证据。没有设备、真实 LSPosed 回调或目标 ROM 验收。

[下载 0.5.34 正式 APK](https://github.com/Xposed-Modules-Repo/io.github.yudigaga.fusionstatusbar/releases/tag/248-0.5.34) · [主仓发布页](https://github.com/yudigaga/FusionStatusBar/releases/tag/v0.5.34) · [0.5.34 更新、签名与验证范围](https://github.com/yudigaga/FusionStatusBar/blob/v0.5.34/docs/release-notes-v0.5.34.md)

## 0.5.27 更新（历史）

版本号 `0.5.27`，构建号 `241`，沿用正式证书和 Release R8。以下为相对已发布 `0.5.25` 的累计更新：

- 新增“杂项 → 扫描与确认 → 隐藏首页风险提醒”，默认关闭，与“锁定 666 分”独立。开启后隐藏普通手机管家首页的危险/风险结论文案，病毒扫描、优化加速卡片使用普通颜色和中性说明，并隐藏红点。
- 补齐顶部和底部“正在体检…”的过滤，包括显入动画重新显示时的处理；底部实际结果文案保留。关闭开关时恢复原生显示，原生体检、扫描、优化和真实评分继续执行。
- 设置标题和说明覆盖七种界面语言。本版没有新增 LSPosed 作用域。

该扩展适配 `com.miui.securitycenter` 的 `13.8.0-261020.0.1`（versionCode `40001380`），其他版本不套用这组映射。顶部与体检文案适配普通 `MainContentFrame`，Lite、Pad、Fold 及结果页不在本次范围。

原始归档包含 **32 项相关 Release 测试**，失败、错误和跳过均为 `0`；lint 为 `0` 错误、`142` 条警告，高风险政策通过；R8 为 `8.13.19`。本版未重复全量测试，也未执行 Debug 构建。手机安装、R8 后真实 LSPosed 回调、ART 去优化、体检动画及目标 ROM 效果尚未实机验收。

[本版更新、签名与验证范围](https://github.com/yudigaga/FusionStatusBar/blob/v0.5.27/docs/release-notes-v0.5.27.md) · [首页提醒实现报告](https://github.com/yudigaga/FusionStatusBar/blob/v0.5.27/docs/2026-11-13_reverse-security-home-reminders-report.md) · [体检文案补充报告](https://github.com/yudigaga/FusionStatusBar/blob/v0.5.27/docs/2026-11-13_security-home-scanning-report.md)

## 0.5.25 更新（历史）

- 版本号 `0.5.25`，构建号 `239`；以下为相对已发布 `0.5.24` R8 正式版的更新。
- 新增“设置 → 界面 → 应用语言”，提供跟随系统及简中、繁中、英、日、韩、俄、西七种语言。每种语言覆盖 `850` 条 string，包含设置、导航、对话框、控制中心画布与编辑器、无障碍提示，以及手机管家 26 项设置的分类、标题和说明。
- 切换前等待设置保存或已明确发起的控制中心发布成功；保存失败时取消切换。重建后恢复页面、滚动位置、编辑会话和杂项设置，并重新提交尚未完成的明确保存目标。未推送草稿保持草稿，保留发布期间的后续修改。
- 语言选择由 Android 原生 `LocaleManager` 保存；跟随系统会清除应用语言覆盖。切换模块界面语言无需重启 SystemUI 或手机管家，不改变这些宿主进程的全局语言。用户文本、配置键、已保存的时钟格式和既有中文农历语义保留。
- 延续 `0.5.24` 已启用的 Release R8 压缩、优化和混淆；标准构建、验证及 CI 改为只处理 Release，并核对成品 DEX 的 R8 标记与 mapping 编译器版本、映射 ID。原有充电显示、截屏剪贴板和手机管家扩展保持独立，本版没有新增 LSPosed 作用域。

[下载正式 APK](https://github.com/Xposed-Modules-Repo/io.github.yudigaga.fusionstatusbar/releases/tag/239-0.5.25) · [0.5.25 更新说明与验证范围](https://github.com/yudigaga/FusionStatusBar/blob/v0.5.25/docs/release-notes-v0.5.25.md) · [多语言实现说明](https://github.com/yudigaga/FusionStatusBar/blob/v0.5.25/docs/2026-11-09_app-languages.md)

沿用原正式证书，可覆盖更新 `0.5.24` 及后续本地正式签名版本。已有系统、SystemUI、插件、桌面与手机管家作用域及首次加载系统侧截图保护的整机重启要求保持适用；具体功能边界见下方历史说明。

本版原始归档记录 Release `208` 类、`1,598` 项完整单元测试通过，失败、错误和跳过均为 `0`；lint 为 `0` 错误、`145` 条警告，高风险政策通过。本轮 Python 工具回归 `62` 项和独立 R8 成品验包通过；本次发布未执行 Debug 构建或验收。R8 版本为 `8.13.19`，外部入口、构造和回调另有静态核验。普通 JVM 单测执行在混淆前类上，Robolectric 重建和静态 APK 检查不能代替手机验收。本版尚未验证手机安装、真实语言自动重建与跨重启持久化、R8 后实际 LSPosed 回调、ROM、硬件或服务效果；远端 CI 以本版发布提交的 GitHub Actions 为准。

最终 APK 见[主仓 v0.5.25 发布页](https://github.com/yudigaga/FusionStatusBar/releases/tag/v0.5.25)；R8 mapping、合并规则、seeds、usage、测试和 lint 报告随验证附件提供。构建来源和最终签名信息见[本次构建记录](https://github.com/yudigaga/FusionStatusBar/blob/v0.5.25/artifacts/release-v0.5.25.json)。原始构建保留 `buildMode=local_dirty_signed`、`sourceCommit=fe7bb9d230781985779e11e7151fc509acffd59f`、`sourceDirty=true` 和 `validationInput=existing_build_outputs`；随附源码快照、文件索引和补丁记录当时的未提交改动，发布提交与 APK 构建来源分别记录。

正式 APK 大小：`3,875,941` 字节，SHA-256：`ce5d19fd99bf16aba7b02a807d5bbde248b4143fd8e87a3b627884b528d1989c`。签名证书 SHA-256：`ccfaf42f8f14bb36973aeb971572fcc956a256196f68ff088340dfa7eca96fe2`。

## 0.5.24 更新（历史）

- 版本号 `0.5.24`，构建号 `238`，沿用末位满 100、中间位满 10 的版本进位规则。以下为相对 `0.5.21` 的累计更新。
- “融合图标 → 显示 → 充电时显示充电图标”默认开启；关闭后充电期间显示电量数字，保留圆环配色、位置与缩放。旧配置缺少该字段时默认开启。
- “杂项 → 截屏 → 截屏自动写入剪贴板”默认关闭。开启后在系统侧 SettingsProvider 保护 Secure 设置 `mi_screen_shots_write_clipboard_enable=1`；关闭时写回 `0` 并解除保护，保留原系统权限和跨用户检查。
- “杂项 → 手机管家扩展”新增 26 项独立开关，默认全部关闭；仅适配 `com.miui.securitycenter`、`13.8.0-261020.0.1`、versionCode `40001380`，未知版本不套用新增映射。涵盖隐私与出行、扫描与确认、游戏/视频工具箱、电池与充电，另提供 `1～60` 分钟的参考亮屏时间显示粒度，默认 `1` 分钟，仅改变显示粒度。
- Release 先启用 R8 代码压缩、优化和混淆，再生成正式签名包；精确保留 LibXposed 入口及回调，未启用资源压缩。优化 APK 的入口、Manifest/XML 构造和枚举配置边界已单独验包，映射中有 `523` 个模块类型重命名。

[下载正式 APK](https://github.com/Xposed-Modules-Repo/io.github.yudigaga.fusionstatusbar/releases/tag/238-0.5.24) · [0.5.24 更新说明与验证范围](https://github.com/yudigaga/FusionStatusBar/blob/v0.5.24/docs/release-notes-v0.5.24.md)

使用原正式证书签名，可覆盖更新 `0.5.21`。本版没有新增 LSPosed 作用域；升级时核对系统、SystemUI、插件、桌面与手机管家作用域已勾选。从更早版本升级时，仍按 [0.3.197 升级说明](https://github.com/yudigaga/FusionStatusBar/blob/v0.3.197/docs/release-notes-v0.3.197.md) 核对 **System（system / system_server）** 作用域。已有图标位置与缩放设置保留。

首次加载系统侧截图保护时，需勾选系统作用域并整机重启；后续修改开关按配置通知应用，无需每次重启。手机管家扩展需勾选 `com.miui.securitycenter`，安装新版后重启手机管家相关进程或手机，修改选项后可能需要重建对应页面或工具箱；仅重启 SystemUI 不等于重启手机管家。

手机管家选项主要开放本地入口、支持判断、名单或显示，不会增加缺失硬件。风扇、游戏音效和独显增强标为 UI 功能；超分、插帧、HDR、影院和充电仍依赖原生服务与硬件。“三秒进游戏”不保证进入耗时，填充展示不保证扩大视野；视频工具箱温度选项不解除底层硬件温控。影院缺少杜比支持时可能导致手机管家崩溃，晕车缓解与车祸检测仍需真实传感器。完整边界见[手机管家实施报告](https://github.com/yudigaga/FusionStatusBar/blob/v0.5.24/docs/2026-11-09_security-center-13.8-report.md)。

本版归档记录 Debug、Release 各 `204` 类、`1,572` 项完整单元测试通过，失败、错误和跳过均为 `0`；两种变体 lint 均为 `0` 错误、`101` 条警告。Python 工具测试 `45` 项通过，其中包含 `17` 项 R8 验包回归。普通 JVM 单元测试执行在混淆前类上，优化 APK 的结构检查另有记录；两者都不能代替设备验收。本版手机安装、真实 LSPosed 回调、目标 ROM、硬件与服务效果尚未验收；远端 CI 以发布提交的 GitHub Actions 为准。

R8 的 `mapping.txt`、最终规则、seeds、usage、`r8-verification.json` 和两套测试、lint 报告随[源码发布页的验证附件](https://github.com/yudigaga/FusionStatusBar/releases/tag/v0.5.24)提供。签名、APK 元数据与验证范围见 [0.5.24 更新说明](https://github.com/yudigaga/FusionStatusBar/blob/v0.5.24/docs/release-notes-v0.5.24.md)及[本次构建记录](https://github.com/yudigaga/FusionStatusBar/blob/v0.5.24/artifacts/release-v0.5.24.json)。

当前高光玻璃没有实现真实背景折射，尚未完成目标 ROM 的真实 MiGlass 绘制、视觉和稳定性验收。

正式 APK 大小：`3,335,213` 字节，SHA-256：`c81924b0db367c26822c3032476eb1fbba59c02b49ff05b9e574e42886eb3789`。本次从干净源码提交 `e2ab818` 重新构建，归档为 `official_signed`。签名证书 SHA-256：`ccfaf42f8f14bb36973aeb971572fcc956a256196f68ff088340dfa7eca96fe2`。

## 0.3.173 更新（历史）

汇总 0.3.152-0.3.173 的控制中心布局、材质与绘制修复，统一音乐和融合中心的形状与底色，修复磁贴遮罩和重启后材质恢复，并新增系统菜单扩展。

[完整更新说明](https://github.com/yudigaga/FusionStatusBar/blob/v0.3.173/docs/release-v0.3.173.md)

正式包继续使用 `io.github.yudigaga.fusionstatusbar` 和原签名，可覆盖 0.3.150 及后续正式版。历史 0.3.173 验证记录未进行实体手机安装、SystemUI 注入或目标 ROM 验收。
