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
- 完成时间: 2026-12-22T09:59:09.032Z
- 摘要: A1–A5 全部通过：Filza→Fila 顺序回退、最终包自动打开 Fila 并定位插件 bundle 目录、双失败弹窗、双语 UI 文案更新、语言覆盖无回归；roothide 包构建与设备二进制一致性已核对。

## 验收

| 编号 | 结果 | 来源 | 验收项 | 原因 |
| --- | --- | --- | --- | --- |
| A1 | passed | brief.md | A1: 点按“文件夹”按钮时，先尝试 Filza；仅当 Filza 的 openURL 失败时才尝试 Fila。检查方式：代码检查 + 诊断日志显示尝试顺序（本机无 Filza，可观察到 `filza://` 失败后尝试 `fila://`）。 | 代码检查确认先 filza://view、openURL 失败回调后才 fila://view；诊断日志 17:28:15 attempt filza → success=0 → attempt fila → success=1，顺序与条件回退一致。 |
| A2 | passed | brief.md | A2: 本机（未安装 Filza、已安装 Fila）点按按钮，自动打开 Fila 并定位到当前插件的 bundle 文件夹，无失败弹窗。 | 最终包真机点按自动打开 Fila 并显示 NiceBarx.bundle 目录内容（截图 evidence/fof-A2-final-fila.jpg），无失败弹窗；诊断日志 fila success=1。 |
| A3 | passed | brief.md | A3: Filza 与 Fila 都不可用时，点按按钮显示失败弹窗，弹窗文字同时覆盖 Filza 与 Fila（诊断构建让两次 openURL 均失败后观察弹窗）。 | 强制第二段失败的诊断构建点按后出现 “File Manager Unavailable / Couldn't open Filza or Fila…/ OK” 弹窗（截图 evidence/fof-A3-alert.jpg），日志两次 success=0。 |
| A4 | passed | brief.md | A4: 语言选择页“文件夹”分组的按钮与页脚文字已更新，不再只提 Filza；en 与 zh-Hans 两套文案语义一致。 | 界面显示 “Open in File Manager” 与页脚 “…Filza is used when available; otherwise Fila.”；设备安装的 zh-Hans 字符串经 plutil 核对为 “在文件管理器中打开 / 优先使用 Filza，未安装时自动使用 Fila”，两语言语义一致。 |
| A5 | passed | brief.md | A5: 语言覆盖主功能不受影响：进入 NiceBarx 面板时按已配置语言显示，实时切换行为（B8）保持。 | 系统英文环境下 NiceBarx 面板仍显示中文覆盖；git diff 仅 tweaklangprefs 三个文件，Tweak.x 与 TLAdapters.h 未修改，B8 实时切换逻辑未受影响。 |

## 检查

| Agent 报告的检查 | 结果 | 执行与证据 | 验收项 | 执行原因 |
| --- | --- | --- | --- | --- |
| code-review-sequential-fallback | passed | TLRootListController.m：openBundleFolderInFileManager: 先尝试 filza://view；completionHandler success==NO 后才通过 handleBundleFolderOpenFailureWithFallbackPrefix: 尝试 fila://view；fallback 为空时才弹窗。URL 编码沿用 URLPathAllowedCharacterSet 一次编码。 | A1 | — |
| diag-log-attempt-order | passed | 诊断构建（仅多 NSLog）真机日志：17:28:15 attempt prefix=filza://view → result success=0 → attempt prefix=fila://view → result success=1；Fila 打开 NiceBarx.bundle。证明先 Filza、失败后才 Fila。 | A1, A2 | — |
| device-open-fila-final-build | passed | 最终包安装后（Settings 重启加载新 bundle）真机点按“Open in File Manager”：自动打开 Fila 并显示 NiceBarx.bundle 目录（en.lproj、zh-Hans.lproj 等），无弹窗。截图 evidence/fof-A2-final-fila.jpg。 | A2 | — |
| device-alert-both-fail | passed | 强制第二段失败的诊断构建真机点按：日志 filza success=0 → fof-bogus success=0 后弹出 “File Manager Unavailable / Couldn't open Filza or Fila. Make sure one of them is installed and its URL scheme is enabled. / OK”。截图 evidence/fof-A3-alert.jpg。 | A3 | — |
| ui-text-updated-bilingual | passed | 最终包界面显示 “Open in File Manager” 与页脚 “Open this tweak's bundle folder. Filza is used when available; otherwise Fila.”；设备安装包中 zh-Hans Localizable.strings 为 “在文件管理器中打开 / 优先使用 Filza，未安装时自动使用 Fila” 等对应中文。 | A4 | — |
| language-override-regression | passed | 系统语言英文下进入 NiceBarx 面板仍显示中文覆盖（菜单、时间显示设置等），语言覆盖主功能正常；git diff 仅改 tweaklangprefs 三个文件，Tweak.x 与 TLAdapters.h 未变，B8 逻辑不受影响。 | A5 | — |
| build-roothide-package | passed | SCHEMES=roothide ./scripts/build_packages.sh 构建成功：com.tune.tweaklang 1.1.8 iphoneos-arm64e，包内权限与清洁性验收通过；设备安装后 TweakLangPrefs 二进制 __TEXT/__DATA 与本地构建逐段 md5 一致（仅签名元数据 40 字节差异）。 | A1, A2, A3, A4, A5 | — |

- code-review-sequential-fallback · reused · Builder #0
- diag-log-attempt-order · reused · Builder #1
- device-open-fila-final-build · reused · Builder #2
- device-alert-both-fail · reused · Builder #3
- ui-text-updated-bilingual · reused · Builder #4
- language-override-regression · reused · Builder #5
- build-roothide-package · reused · Builder #6

### Builder 报告的证据

以下为 Builder 报告，不等同于 Runtime 检查凭据或独立验收结果。

- code-review-sequential-fallback: passed — TLRootListController.m：openBundleFolderInFileManager: 先尝试 filza://view；completionHandler success==NO 后才通过 handleBundleFolderOpenFailureWithFallbackPrefix: 尝试 fila://view；fallback 为空时才弹窗。URL 编码沿用 URLPathAllowedCharacterSet 一次编码。
- diag-log-attempt-order: passed — 诊断构建（仅多 NSLog）真机日志：17:28:15 attempt prefix=filza://view → result success=0 → attempt prefix=fila://view → result success=1；Fila 打开 NiceBarx.bundle。证明先 Filza、失败后才 Fila。
- device-open-fila-final-build: passed — 最终包安装后（Settings 重启加载新 bundle）真机点按“Open in File Manager”：自动打开 Fila 并显示 NiceBarx.bundle 目录（en.lproj、zh-Hans.lproj 等），无弹窗。截图 evidence/fof-A2-final-fila.jpg。
- device-alert-both-fail: passed — 强制第二段失败的诊断构建真机点按：日志 filza success=0 → fof-bogus success=0 后弹出 “File Manager Unavailable / Couldn't open Filza or Fila. Make sure one of them is installed and its URL scheme is enabled. / OK”。截图 evidence/fof-A3-alert.jpg。
- ui-text-updated-bilingual: passed — 最终包界面显示 “Open in File Manager” 与页脚 “Open this tweak's bundle folder. Filza is used when available; otherwise Fila.”；设备安装包中 zh-Hans Localizable.strings 为 “在文件管理器中打开 / 优先使用 Filza，未安装时自动使用 Fila” 等对应中文。
- language-override-regression: passed — 系统语言英文下进入 NiceBarx 面板仍显示中文覆盖（菜单、时间显示设置等），语言覆盖主功能正常；git diff 仅改 tweaklangprefs 三个文件，Tweak.x 与 TLAdapters.h 未变，B8 逻辑不受影响。
- build-roothide-package: passed — SCHEMES=roothide ./scripts/build_packages.sh 构建成功：com.tune.tweaklang 1.1.8 iphoneos-arm64e，包内权限与清洁性验收通过；设备安装后 TweakLangPrefs 二进制 __TEXT/__DATA 与本地构建逐段 md5 一致（仅签名元数据 40 字节差异）。
- 已知限制: 本机测试设备未安装 Filza，未实测“Filza 已安装时成功打开 Filza”分支；已用诊断日志证明先尝试 filza:// 且失败后才回退 fila://。
- 已知限制: 失败弹窗由强制第二段失败的诊断构建观察；最终包与该诊断构建共享同一失败路径代码（最终包无 NSLog 与强制逻辑）。
- 已知限制: 仍只支持 Filza 与 Fila，不覆盖其它文件管理器。

## 阻塞项

- **user**: Verification passed; user acceptance is required before Archive. — next: `await-user`

## 风险与跳过的工作

- 测试设备未安装 Filza，“Filza 已安装时成功打开 Filza”的成功分支未实测；已通过代码检查与诊断日志证明先尝试 filza:// 且失败后才回退 fila://。
- 两者都失败的弹窗由强制第二段失败的诊断构建观察，最终包与该构建共享同一失败路径代码（最终包无诊断日志与强制逻辑）。
- 仍只支持 Filza 与 Fila，不覆盖其它文件管理器。

## 之前的迭代

| 目标周期 | 迭代 | 尝试 | 结果 | 未解决项 | 摘要 | 完成时间 |
| ---: | ---: | ---: | --- | --- | --- | --- |
| 1 | 1 | 1 | pass | — | A1–A5 全部通过：Filza→Fila 顺序回退、最终包自动打开 Fila 并定位插件 bundle 目录、双失败弹窗、双语 UI 文案更新、语言覆盖无回归；roothide 包构建与设备二进制一致性已核对。 | 2026-12-22T09:59:09.032Z |



## 结论

A1–A5 全部通过：Filza→Fila 顺序回退、最终包自动打开 Fila 并定位插件 bundle 目录、双失败弹窗、双语 UI 文案更新、语言覆盖无回归；roothide 包构建与设备二进制一致性已核对。
