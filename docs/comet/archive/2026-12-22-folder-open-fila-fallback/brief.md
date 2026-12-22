# 目标

TweakLang 偏好设置的语言选择页里有一个“文件夹”分组，按钮用于在 Filza 中打开当前插件的 bundle 文件夹。现在除 Filza 外还要支持 Fila（https://github.com/owngoal-dev/Fila）：

- 优先用 Filza 打开；
- Filza 不可用（未安装或无法处理 URL Scheme）时，自动改用 Fila；
- 两者都不可用时给出提示，提示文字覆盖两个应用；
- 同步修改界面文字（按钮、页脚说明、失败弹窗），不再只写 Filza。

# 范围

- `tweaklangprefs/TLRootListController.m`
  - 文件夹打开逻辑按 `filza://view<percent-encoded path>` → `fila://view<percent-encoded path>` 顺序尝试：前一个 `openURL` 完成回调失败才尝试下一个，两者都失败才弹窗。
  - 回退判定采用“实际 openURL 失败后再试下一个”，不使用 `canOpenURL`（Settings 进程的 `LSApplicationQueriesSchemes` 不可控）。
  - Localizable 的字符串 key 从 `filza.*` 调整为 `filemanager.*`，代码与两套 `.strings` 同步更新。
  - 失败提示文案覆盖 Filza 与 Fila。
- `tweaklangprefs/Resources/en.lproj/Localizable.strings`：英文按钮、页脚、失败弹窗文字。
- `tweaklangprefs/Resources/zh-Hans.lproj/Localizable.strings`：简体中文按钮、页脚、失败弹窗文字。

已核实事实（调查结论）：

- Fila 项目文档说明 URL Scheme 为 `fila://`，`fila://view/<path>` 可直接打开文件夹（URL 路径解码一次），与现有 `filza://view<path>` 用法一致。
- 本机测试设备（iPhone SE2，iOS 18.4，roothide）已安装 Fila（bundle id `com.mlgm.fila`，`/Applications/Fila.app`，Info.plist 注册 scheme `fila`），未安装 Filza——正好覆盖“Filza 缺失自动回退 Fila”的真机场景。

## 目录结构

### 修改

- `tweaklangprefs/TLRootListController.m`：打开文件夹逻辑改为 Filza→Fila 回退；更新 Localizable key 与失败提示。
- `tweaklangprefs/Resources/en.lproj/Localizable.strings`：英文按钮/页脚/弹窗文案。
- `tweaklangprefs/Resources/zh-Hans.lproj/Localizable.strings`：简体中文按钮/页脚/弹窗文案。

### 新建

- `docs/comet/changes/folder-open-fila-fallback/specs/folder-open-in-file-manager/spec.md`：文件夹打开能力的完整目标规格。

### 明确不建

- 不改 `Tweak.x`、`TLAdapters.h`、打包脚本、`README.md`（README 未描述该按钮功能）。
- 不新增其它文件，不引入新依赖或私有 API。

# 非目标

- 不改变语言覆盖、实时切换（B8）与适配器逻辑。
- 不新增 Filza/Fila 之外的第三方文件管理器支持。
- 不新增“打开任意路径/其它目录”的入口，仍只打开当前插件的 bundle 文件夹。
- 不显示应用图标、版本等安装信息，也不在页面加载时探测安装状态（若 Q1 选择动态名称方案，仅以 URL Scheme 探测决定按钮文字）。

# 关键决定

- 回退顺序固定为 Filza → Fila，由用户明确指定。
- 失败判定以 `UIApplication openURL:options:completionHandler:` 的实际回调为准，成功即停止尝试，不做额外探测。
- URL 编码沿用现有方式（`URLPathAllowedCharacterSet` 一次编码）；Fila 文档说明路径解码一次，与现有编码兼容。
- Q1 用户选择“通用命名”：按钮不写应用名，显示“在文件管理器中打开 / Open in File Manager”，页脚与失败弹窗说明覆盖 Filza 与 Fila。具体文案：
  - 分组标题：`Folder` / `文件夹`（不变）。
  - 页脚：`Open this tweak's bundle folder. Filza is used when available; otherwise Fila.` / `打开这个插件的 bundle 文件夹，优先使用 Filza，未安装时自动使用 Fila。`
  - 失败弹窗标题：`File Manager Unavailable` / `无法打开文件管理器`。
  - 失败弹窗正文：`Couldn't open Filza or Fila. Make sure one of them is installed and its URL scheme is enabled.` / `没有成功打开 Filza 或 Fila。请确认已安装其中之一，并且当前版本支持 URL Scheme。`
  - 字符串 key 由 `filza.*` 改为 `filemanager.*`。

# Open questions

- 无。Q1 已由用户确认（通用命名）。

# 验收示例

- A1: 点按“文件夹”按钮时，先尝试 Filza；仅当 Filza 的 openURL 失败时才尝试 Fila。检查方式：代码检查 + 诊断日志显示尝试顺序（本机无 Filza，可观察到 `filza://` 失败后尝试 `fila://`）。
- A2: 本机（未安装 Filza、已安装 Fila）点按按钮，自动打开 Fila 并定位到当前插件的 bundle 文件夹，无失败弹窗。
- A3: Filza 与 Fila 都不可用时，点按按钮显示失败弹窗，弹窗文字同时覆盖 Filza 与 Fila（诊断构建让两次 openURL 均失败后观察弹窗）。
- A4: 语言选择页“文件夹”分组的按钮与页脚文字已更新，不再只提 Filza；en 与 zh-Hans 两套文案语义一致。
- A5: 语言覆盖主功能不受影响：进入 NiceBarx 面板时按已配置语言显示，实时切换行为（B8）保持。
