# 目标

取消 TweakLang 设置页右上角的“Lang”按钮及其独立界面语言弹窗。TweakLang 自身的界面语言改为与普通插件完全相同的入口：在“已安装的插件”列表中显示 TweakLang 自身条目，点按进入同一个语言选择页，用同一套 `lang_<bundleKey>` 偏好机制切换自己的界面语言。

# 范围

已核实事实（调查结论）：

- 现状：右上角 `ui.button`（“Lang”）触发 `showInterfaceLanguagePicker`，写入 `ui_language` 偏好；`TLLocalizedString` 只读 `ui_language`。
- 现状：列表扫描在 `bundleEntryForPath:` 中显式跳过 `TweakLangPrefs` 自身（`bundleName isEqualToString:@"TweakLangPrefs"` 返回 nil）。
- TweakLangPrefs 自带 `en.lproj` 与 `zh-Hans.lproj`，PreferenceLoader 入口标签为 `TweakLang`，因此把它作为普通条目扫描即可自然得到“跟随系统 / English / 简体中文”三个选项。

实现范围：

- `tweaklangprefs/TLRootListController.m`
  - 删除右上角“Lang”按钮、`showInterfaceLanguagePicker`、`setInterfaceLanguage:` 与 `TLSetInterfaceLanguagePreference`；右上角仅保留刷新按钮。
  - 移除 `bundleEntryForPath:` 中对 `TweakLangPrefs` 的跳过，让 TweakLang 自身作为普通条目出现在列表并按现有规则排序（已定制语言的条目在前，其余按显示名）。
  - TweakLang 自身界面语言改读 `lang_TweakLangPrefs`（即自身条目的语言覆盖键）；读取时若不存在则把旧 `ui_language` 自动迁移到 `lang_TweakLangPrefs` 并删除旧键；在自身条目上重新选择语言时同时清理旧键。
  - 选择自身语言后返回列表，TweakLang 设置页立即使用新语言（沿用现有 reload 流程），无需重启设置.app。
- `tweaklangprefs/Resources/en.lproj/Localizable.strings`、`tweaklangprefs/Resources/zh-Hans.lproj/Localizable.strings`
  - 删除不再使用的 `ui.button`、`ui.picker.*` 文案（title/message/system/english/zh_hans/cancel）。
- `docs/comet/changes/interface-language-via-tweak-list/specs/preference-pane-language-override/spec.md`
  - 更新既有能力的完整目标规格：界面语言键、B1 不再跳过自身、B3 自身条目选择即时生效、新增“界面语言入口”要求。

## 目录结构

### 修改

- `tweaklangprefs/TLRootListController.m`：删除右上角语言按钮与弹窗；纳入 TweakLangPrefs 条目；界面语言改读/迁移 `lang_TweakLangPrefs`。
- `tweaklangprefs/Resources/en.lproj/Localizable.strings`：删除 `ui.button` / `ui.picker.*`。
- `tweaklangprefs/Resources/zh-Hans.lproj/Localizable.strings`：删除 `ui.button` / `ui.picker.*`。
- `specs/preference-pane-language-override/spec.md`（change 内）：完整目标规格更新。

### 明确不建

- 不修改 `Tweak.x`、`TLAdapters.h`、`TweakLang.plist`、`Root.strings`、打包脚本。
- 不新增独立界面语言页、快捷入口或其它偏好键；TweakLang 自身语言只通过列表条目设置。

# 非目标

- 不改变其它插件语言覆盖的扫描、展示名、排序、适配器与 B4/B5/B8 行为。
- 不改变 TweakLang 在设置“插件”列表中的入口（PreferenceLoader 行）或系统语言下的本地化标签。
- 不提供“每个插件多语言排序”等新列表功能，也不改变 `system` 永不写入偏好的规则。

# 关键决定

- 行为与入口完全对齐普通插件：同一个列表、同一个语言选择页、同一套 `lang_<bundleKey>` 键，键为 `lang_TweakLangPrefs`。
- 旧 `ui_language` 仅作兼容输入，一次迁移后删除，不再写入；避免双份来源。
- TweakLang 条目按现有排序规则参与（不置顶），符合“就和普通插件一样”。
- 删除 `ui.button` / `ui.picker.*` 文案，避免遗留死文案。

# Open questions

- 无。

# 验收示例

- A1: 设置页右上角不再显示“Lang”按钮，仅保留刷新按钮；界面中没有任何独立“界面语言”弹窗入口。
- A2: “已安装的插件”列表中出现 TweakLang 自身条目（显示名 TweakLang），与普通插件同样排序，语言选项为“跟随系统 / English / 简体中文”。
- A3: 在 TweakLang 条目选择“简体中文”返回列表后，TweakLang 设置页立即显示中文（分组标题、页脚、系统默认行等），无需重启设置.app；切回 English 或跟随系统同样立即生效。
- A4: 选择值写入 `lang_TweakLangPrefs`；设备上旧 `ui_language`（若存在）自动迁移到 `lang_TweakLangPrefs` 并删除，用户原有选择不丢失。
- A5: 其它插件语言覆盖不受影响：NiceBarx 面板仍按配置语言显示，B8 实时切换行为保持。
