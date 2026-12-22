---
generated_from_state_version: 8
---

# 验证

## 当前结果

- 结果: **已归档**
- 验证情况: **已在实现会话中完成验收**
- 目标周期: 1
- 迭代: 1
- 验证器尝试次数: 1
- 完成时间: 2026-12-22T10:58:10.307Z
- 摘要: 全部 5 项验收通过：独立界面语言入口已移除，TweakLang 自身作为普通条目经 lang_TweakLangPrefs 切换并即时生效，旧 ui_language 迁移删除，其它插件覆盖与 B8 无回归。

## 验收

| 编号 | 结果 | 来源 | 验收项 | 原因 |
| --- | --- | --- | --- | --- |
| A1 | passed | brief.md | A1: 设置页右上角不再显示“Lang”按钮，仅保留刷新按钮；界面中没有任何独立“界面语言”弹窗入口。 | 代码删除 Lang 按钮与 action sheet，updateLocalizedChrome 仅保留刷新按钮；构建包内两份 Localizable.strings 已无 ui.* key；真机截图右上角仅有刷新图标。 |
| A2 | passed | brief.md | A2: “已安装的插件”列表中出现 TweakLang 自身条目（显示名 TweakLang），与普通插件同样排序，语言选项为“跟随系统 / English / 简体中文”。 | 真机“已安装的插件”列表出现 TweakLang 条目（显示名 TweakLang），与普通条目同一比较器排序；语言页 validValues 为 system/en/zh-Hans，中文界面下英文项按共用 displayName 机制显示“英语 (en)”。 |
| A3 | passed | brief.md | A3: 在 TweakLang 条目选择“简体中文”返回列表后，TweakLang 设置页立即显示中文（分组标题、页脚、系统默认行等），无需重启设置.app；切回 English 或跟随系统同样立即生效。 | 真机往返实测：TweakLang 条目选跟随系统→页面立即英文；选英语→列表保持英文并显示 English (en)；再选简体中文→页面立即恢复中文并显示 简体中文 (zh-Hans)。全程未重启设置.app。 |
| A4 | passed | brief.md | A4: 选择值写入 `lang_TweakLangPrefs`；设备上旧 `ui_language`（若存在）自动迁移到 `lang_TweakLangPrefs` 并删除，用户原有选择不丢失。 | 构造 ui_language=zh-Hans 旧状态后重启 Settings：读取 TweakLang 页即完成迁移，plist 中 ui_language 删除、lang_TweakLangPrefs=zh-Hans；后续选择仅写该键；其他 lang_* 键保持不变。 |
| A5 | passed | brief.md | A5: 其它插件语言覆盖不受影响：NiceBarx 面板仍按配置语言显示，B8 实时切换行为保持。 | 系统英文下 NiceBarxX 面板仍显示中文；临时改 en 并重进面板即时英文、改回 zh-Hans 后即时中文，最终配置已恢复。Tweak.x / TLAdapters.h 未修改，B4/B5/B8 路径不受本次变更影响。 |

## 检查

| Agent 报告的检查 | 结果 | 执行与证据 | 验收项 | 执行原因 |
| --- | --- | --- | --- | --- |
| code-review-buttons-and-entry | passed | TLRootListController.m：updateLocalizedChrome 只保留刷新按钮，showInterfaceLanguagePicker / setInterfaceLanguage: / TLSetInterfaceLanguagePreference 已删除；bundleEntryForPath: 不再跳过 TweakLangPrefs；TLWriteLanguageOverrideValue 在 bundleKey=TweakLangPrefs 时删除 ui_language；TLInterfaceLanguagePreference 改读 lang_TweakLangPrefs 并在缺失时一次性迁移 ui_language。 | A1, A2, A4, A5 | — |
| strings-dead-keys-removed | passed | en/zh-Hans Localizable.strings 删除 ui.button 与 ui.picker.*；plutil -lint 两文件 OK；构建产物 .theos/_/Library/PreferenceBundles/TweakLangPrefs.bundle 下两份 Localizable.strings 中 ui.* key 计数均为 0。 | A1 | — |
| build-roothide-package | passed | SCHEMES=roothide ./scripts/build_packages.sh 成功：com.tune.tweaklang 1.1.8 iphoneos-arm64e，包内权限与清洁性验收通过；设备安装 1.1.8 over 1.1.8，DPKG_EXIT=0、Status install ok installed。 | A1, A2, A3, A4, A5 | — |
| device-A1-no-lang-button | passed | Settings 重启加载新 bundle 后进入 TweakLang 页：右上角只有刷新图标，无“Lang”按钮，界面无任何独立界面语言弹窗入口。截图 evidence/ilt-A1A3-tweaklang-zh.jpg。 | A1 | — |
| device-A2-self-entry | passed | “已安装的插件”列表出现 TweakLang 条目，显示名 TweakLang，与普通条目同一排序规则（已定制语言者靠前，其余按名称）；点入语言页选项为 跟随系统 / 英语 (en) / 简体中文 (zh-Hans)，即 validValues system/en/zh-Hans，英文标题按当前界面 locale 显示为“英语 (en)”。 | A2 | — |
| device-A3-immediate-switch | passed | TweakLang 条目先选“跟随系统”→页面立即变英文；再选英语 (en) 返回列表，列表页保持英文且 TweakLang 行显示 English (en)（截图 evidence/ilt-A3-tweaklang-en.jpg）；再选简体中文返回，页面立即恢复中文、行显示 简体中文 (zh-Hans)（截图 evidence/ilt-A1A3-tweaklang-zh.jpg）。全程未重启设置.app。 | A3 | — |
| device-A4-migration | passed | 真机旧键迁移：设备缺少 defaults/plutil，用 plutil 在 Mac 生成含 ui_language=zh-Hans 的二进制 plist，killall cfprefsd 后写回 com.tune.tweaklang.plist（保留 lang_CallAssistSetting、lang_NiceBarX）。重启 Settings 打开 TweakLang 页后读取 plist：ui_language 已删除，新增 lang_TweakLangPrefs=zh-Hans，TweakLang 行首帧即显示 简体中文 (zh-Hans)，其余插件键值不变。之后的选择均只写 lang_TweakLangPrefs。 | A4 | — |
| device-A5-other-override-and-b8 | passed | 系统语言为英文时，NiceBarX 面板仍按 lang_NiceBarX=zh-Hans 显示中文。为验证 B8 未被本次改动影响：经 TweakLang 列表把该条目临时改为英语 (en)，返回后重进面板即时显示英文（evidence/ilt-A5-nicebarx-en.jpg）；再改为简体中文返回，面板即时恢复中文（evidence/ilt-A5-nicebarx-zh.jpg），最终 plist 已恢复为 lang_NiceBarX=zh-Hans。git status 显示 Tweak.x / TLAdapters.h 未修改，B8 代码路径不变。 | A5 | — |

### Builder 报告的证据

以下为 Builder 报告，不等同于 Runtime 检查凭据或独立验收结果。

- code-review-buttons-and-entry: passed — TLRootListController.m：updateLocalizedChrome 只保留刷新按钮，showInterfaceLanguagePicker / setInterfaceLanguage: / TLSetInterfaceLanguagePreference 已删除；bundleEntryForPath: 不再跳过 TweakLangPrefs；TLWriteLanguageOverrideValue 在 bundleKey=TweakLangPrefs 时删除 ui_language；TLInterfaceLanguagePreference 改读 lang_TweakLangPrefs 并在缺失时一次性迁移 ui_language。
- strings-dead-keys-removed: passed — en/zh-Hans Localizable.strings 删除 ui.button 与 ui.picker.*；plutil -lint 两文件 OK；构建产物 .theos/_/Library/PreferenceBundles/TweakLangPrefs.bundle 下两份 Localizable.strings 中 ui.* key 计数均为 0。
- build-roothide-package: passed — SCHEMES=roothide ./scripts/build_packages.sh 成功：com.tune.tweaklang 1.1.8 iphoneos-arm64e，包内权限与清洁性验收通过；设备安装 1.1.8 over 1.1.8，DPKG_EXIT=0、Status install ok installed。
- device-A1-no-lang-button: passed — Settings 重启加载新 bundle 后进入 TweakLang 页：右上角只有刷新图标，无“Lang”按钮，界面无任何独立界面语言弹窗入口。截图 evidence/ilt-A1A3-tweaklang-zh.jpg。
- device-A2-self-entry: passed — “已安装的插件”列表出现 TweakLang 条目，显示名 TweakLang，与普通条目同一排序规则（已定制语言者靠前，其余按名称）；点入语言页选项为 跟随系统 / 英语 (en) / 简体中文 (zh-Hans)，即 validValues system/en/zh-Hans，英文标题按当前界面 locale 显示为“英语 (en)”。
- device-A3-immediate-switch: passed — TweakLang 条目先选“跟随系统”→页面立即变英文；再选英语 (en) 返回列表，列表页保持英文且 TweakLang 行显示 English (en)（截图 evidence/ilt-A3-tweaklang-en.jpg）；再选简体中文返回，页面立即恢复中文、行显示 简体中文 (zh-Hans)（截图 evidence/ilt-A1A3-tweaklang-zh.jpg）。全程未重启设置.app。
- device-A4-migration: passed — 真机旧键迁移：设备缺少 defaults/plutil，用 plutil 在 Mac 生成含 ui_language=zh-Hans 的二进制 plist，killall cfprefsd 后写回 com.tune.tweaklang.plist（保留 lang_CallAssistSetting、lang_NiceBarX）。重启 Settings 打开 TweakLang 页后读取 plist：ui_language 已删除，新增 lang_TweakLangPrefs=zh-Hans，TweakLang 行首帧即显示 简体中文 (zh-Hans)，其余插件键值不变。之后的选择均只写 lang_TweakLangPrefs。
- device-A5-other-override-and-b8: passed — 系统语言为英文时，NiceBarX 面板仍按 lang_NiceBarX=zh-Hans 显示中文。为验证 B8 未被本次改动影响：经 TweakLang 列表把该条目临时改为英语 (en)，返回后重进面板即时显示英文（evidence/ilt-A5-nicebarx-en.jpg）；再改为简体中文返回，面板即时恢复中文（evidence/ilt-A5-nicebarx-zh.jpg），最终 plist 已恢复为 lang_NiceBarX=zh-Hans。git status 显示 Tweak.x / TLAdapters.h 未修改，B8 代码路径不变。
- 已知限制: A2 描述中的选项“English”在中文界面下按共用机制显示为“英语 (en)”，底层候选值仍为 system/en/zh-Hans。
- 已知限制: A4 的旧键迁移通过手工写入二进制 prefs plist 并重启 cfprefsd 构造旧版本状态验证（设备无 defaults/plutil）；真实旧版本升级路径共享同一读取迁移代码。
- 已知限制: A5 的 B8 往返验证临时修改了 NiceBarX 的覆盖语言并已恢复为原值 zh-Hans。

## 阻塞项

_无。_

## 风险与跳过的工作

_未报告风险。_

## 之前的迭代

| 目标周期 | 迭代 | 尝试 | 结果 | 未解决项 | 摘要 | 完成时间 |
| ---: | ---: | ---: | --- | --- | --- | --- |
| 1 | 1 | 1 | pass | — | 全部 5 项验收通过：独立界面语言入口已移除，TweakLang 自身作为普通条目经 lang_TweakLangPrefs 切换并即时生效，旧 ui_language 迁移删除，其它插件覆盖与 B8 无回归。 | 2026-12-22T10:58:10.307Z |



## 结论

全部 5 项验收通过：独立界面语言入口已移除，TweakLang 自身作为普通条目经 lang_TweakLangPrefs 切换并即时生效，旧 ui_language 迁移删除，其它插件覆盖与 B8 无回归。
