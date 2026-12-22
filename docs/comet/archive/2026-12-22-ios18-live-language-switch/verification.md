---
generated_from_state_version: 6
---

# 验证

## 当前结果

- 结果: **验收通过，需要你确认**
- 验证情况: **已在实现会话中完成验收**
- 目标周期: 1
- 迭代: 1
- 验证器尝试次数: 1
- 完成时间: 2026-12-22T09:02:23.577Z
- 摘要: B8 在设置面板重新出现时按控制器 bundle 的生效语言比较并至多重建一次；真机验证无需杀设置即可切换（中英双向、系统默认、冷启动、非目标页），候选 __text 与设备安装版本完全一致，偏好已还原 zh-Hant。

## 验收

| 编号 | 结果 | 来源 | 验收项 | 原因 |
| --- | --- | --- | --- | --- |
| A1 | passed | brief.md | A1：设置.app 进程不重启，NiceBarx 从 zh-Hans 切到 en 后重新进入其设置页，页面文案为英文；反向切回 zh-Hans 后重新进入，文案为简体中文。 | 最终包已装设备；设置进程不变时 zh-Hans→en 重进 NiceBarx 显示英文，en→zh-Hans 重进显示简体中文（A1 截图与还原 zh-Hant 截图一致）。 |
| A2 | passed | brief.md | A2：NiceBarx 选择“System Default”后重新进入设置页，页面恢复系统语言。 | 选 System Default 后重进，页面回到系统语言（英文），偏好键删除；截图 A2-system-default.jpg。 |
| A3 | passed | brief.md | A3：安装修复版本并重启设置.app 后，首次进入已配置语言的 NiceBarx 设置页直接显示配置语言，无旧语言闪现、无重复构建。 | 配置 zh-Hans 后杀设置并重启，0.8s 首帧即中文、稳定后中文；A4 日志同时证明首入不 reload；__text 哈希证明设备安装的是当前候选。 |
| A4 | passed | brief.md | A4：首次进入目标面板不会额外触发 `reloadSpecifiers`；仅当语言相对上次出现发生变化时重建一次（运行日志验证）。 | 诊断构建仅多日志：首入 record zh-Hans 无 reload；切 en 后重进仅 1 条 reload zh-Hans -> en；代码首现分支亦只记录不重建。 |
| A5 | passed | brief.md | A5：未配置语言覆盖的系统设置页与插件面板不受影响：不崩溃、不被反复重建；现有资源型覆盖在重启设置.app 后仍正常。 | General 与未覆盖的 QuickCCDismiss 面板正常打开无崩溃；冷启动后资源型覆盖仍生效（A3）。 |
| A6 | passed | brief.md | A6：适配器路径未被改动：B5 hook、注册表与 `bundleName` 不变量保持原样，刷新逻辑对适配器 bundle 使用其声明语言（代码审查）。 | git diff 仅新增 B8 代码；TLAdapters.h 与 B5 NSLocale hook 未改；刷新语言使用 TLAdapterForBundle + configuredLanguageForAdapter + adapterSupportsLanguage。 |

## 检查

| Agent 报告的检查 | 结果 | 执行与证据 | 验收项 | 执行原因 |
| --- | --- | --- | --- | --- |
| roothide 构建 | passed | SCHEMES=roothide THEOS=/opt/theos ./scripts/build_packages.sh；打包验收通过；out/ 下 roothide arm64e deb 60004 bytes。 | A3 | — |
| A1 进程内双向切换（真机） | passed | SE2 iOS 18.4，设置进程不变：zh-Hans→en 后重进 NiceBarx 显示英文；en→zh-Hans 后重进显示简体中文。截图 /tmp/tlwork/evidence/A1-en-to-zh.jpg、A1-zh-to-en.jpg。 | A1 | — |
| A2 系统默认回落（真机） | passed | 选择 System Default 后重进 NiceBarx，页面回到系统语言（英文），无强制覆盖。截图 /tmp/tlwork/evidence/A2-system-default.jpg。 | A2 | — |
| A3 冷启动首帧（真机） | passed | 配置 zh-Hans 后杀掉并重启设置.app，点进 NiceBarx 0.8s 首帧即中文，稳定后仍中文，无旧语言帧。截图 A3-cold-first-frame.jpg、A3-cold-settled.jpg。 | A3 | — |
| A4 首次不重建/变化仅一次（诊断日志） | passed | 与最终包逻辑相同的诊断构建仅多 4 行 NSLog：首入仅 record zh-Hans；切到 en 后重进仅 1 条 reload zh-Hans -> en；无首入 reload。日志 /tmp/tlwork/evidence/A4-b8.log。 | A4 | — |
| A5 非目标页与冷启动资源覆盖（真机） | passed | General 与未配置覆盖的 QuickCCDismiss 面板正常打开无崩溃；重启设置后资源型覆盖仍生效（见 A3）。截图 A5-general.jpg、A5-non-target-plugin.jpg。 | A5 | — |
| A6 适配器路径未改动（代码审查） | passed | git diff 仅新增 B8 辅助函数与 PSListController hook；TLAdapters.h 无改动，B5 NSLocale hook 未改；刷新语言使用 TLAdapterForBundle + configuredLanguageForAdapter + adapterSupportsLanguage。 | A6 | — |
| 最终包安装与偏好还原 | passed | 重新安装无诊断日志的最终包并重启设置；把 NiceBarx 恢复为用户原来的 zh-Hant，重进面板显示繁体中文（进程内切换）。截图 restore-zh-Hant.jpg。 | A1, A3 | — |
| 候选一致性（设备 dylib __text 哈希） | passed | 重新构建后，arm64e 与 arm64 的 __TEXT,__text SHA-256 均与设备已安装 dylib 完全一致（arm64e e2081a8142561948cc1b8d9cb13b0ec44ecd8ca2d63c868d8c34468862d01ae5；arm64 b74443979aa2386216bb365d4fc8870ee92fc53838116def98cd1e7b4aa392cf）；其余 142 字节差异位于 UUID/签名/metadata 区。 | A1, A2, A3, A5 | — |

- roothide 构建 · reused · Builder #0
- A1 进程内双向切换（真机） · reused · Builder #1
- A2 系统默认回落（真机） · reused · Builder #2
- A3 冷启动首帧（真机） · reused · Builder #3
- A4 首次不重建/变化仅一次（诊断日志） · reused · Builder #4
- A5 非目标页与冷启动资源覆盖（真机） · reused · Builder #5
- A6 适配器路径未改动（代码审查） · reused · Builder #6
- 最终包安装与偏好还原 · reused · Builder #7
- 候选一致性（设备 dylib __text 哈希） · new

### Builder 报告的证据

以下为 Builder 报告，不等同于 Runtime 检查凭据或独立验收结果。

- roothide 构建: passed — SCHEMES=roothide THEOS=/opt/theos ./scripts/build_packages.sh；打包验收通过；out/ 下 roothide arm64e deb 60004 bytes。
- A1 进程内双向切换（真机）: passed — SE2 iOS 18.4，设置进程不变：zh-Hans→en 后重进 NiceBarx 显示英文；en→zh-Hans 后重进显示简体中文。截图 /tmp/tlwork/evidence/A1-en-to-zh.jpg、A1-zh-to-en.jpg。
- A2 系统默认回落（真机）: passed — 选择 System Default 后重进 NiceBarx，页面回到系统语言（英文），无强制覆盖。截图 /tmp/tlwork/evidence/A2-system-default.jpg。
- A3 冷启动首帧（真机）: passed — 配置 zh-Hans 后杀掉并重启设置.app，点进 NiceBarx 0.8s 首帧即中文，稳定后仍中文，无旧语言帧。截图 A3-cold-first-frame.jpg、A3-cold-settled.jpg。
- A4 首次不重建/变化仅一次（诊断日志）: passed — 与最终包逻辑相同的诊断构建仅多 4 行 NSLog：首入仅 record zh-Hans；切到 en 后重进仅 1 条 reload zh-Hans -> en；无首入 reload。日志 /tmp/tlwork/evidence/A4-b8.log。
- A5 非目标页与冷启动资源覆盖（真机）: passed — General 与未配置覆盖的 QuickCCDismiss 面板正常打开无崩溃；重启设置后资源型覆盖仍生效（见 A3）。截图 A5-general.jpg、A5-non-target-plugin.jpg。
- A6 适配器路径未改动（代码审查）: passed — git diff 仅新增 B8 辅助函数与 PSListController hook；TLAdapters.h 无改动，B5 NSLocale hook 未改；刷新语言使用 TLAdapterForBundle + configuredLanguageForAdapter + adapterSupportsLanguage。
- 最终包安装与偏好还原: passed — 重新安装无诊断日志的最终包并重启设置；把 NiceBarx 恢复为用户原来的 zh-Hant，重进面板显示繁体中文（进程内切换）。截图 restore-zh-Hant.jpg。
- 已知限制: 适配器型面板本机无安装样本，B8 对适配器路径仅做代码审查与同一机制推理，未做真机动态验证。
- 已知限制: A3 的“无旧语言闪现”依据 0.8s 首帧截图与 A4 的“首入不 reload”日志，不是逐帧录屏。

## 阻塞项

- **user**: Verification passed; user acceptance is required before Archive. — next: `await-user`

## 风险与跳过的工作

- PSListController 子类若重写 viewWillAppear: 且不调用 super，B8 不会触发；本机 NiceBarx 与非目标面板未出现该情况。
- 适配器型面板本机无实机样本，仅代码审查；其刷新仍依赖插件重新查询本地化接口（既有已知限制）。
- A3 的“无旧帧”依据 0.8s 首帧截图与 A4 的“首入不 reload”日志，非逐帧录屏。

## 之前的迭代

| 目标周期 | 迭代 | 尝试 | 结果 | 未解决项 | 摘要 | 完成时间 |
| ---: | ---: | ---: | --- | --- | --- | --- |
| 1 | 1 | 1 | pass | — | B8 在设置面板重新出现时按控制器 bundle 的生效语言比较并至多重建一次；真机验证无需杀设置即可切换（中英双向、系统默认、冷启动、非目标页），候选 __text 与设备安装版本完全一致，偏好已还原 zh-Hant。 | 2026-12-22T09:02:23.577Z |



## 结论

B8 在设置面板重新出现时按控制器 bundle 的生效语言比较并至多重建一次；真机验证无需杀设置即可切换（中英双向、系统默认、冷启动、非目标页），候选 __text 与设备安装版本完全一致，偏好已还原 zh-Hant。
