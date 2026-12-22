# Capability: folder-open-in-file-manager

## 目的

TweakLang 偏好设置的语言选择页提供“文件夹”分组，用一个按钮在第三方文件管理器中打开当前插件的 bundle 文件夹。按钮优先使用 Filza；Filza 不可用时自动回退到 Fila；两者都不可用时给出覆盖两个应用的失败提示。

## 术语

- **当前插件 bundle 文件夹**：语言选择页对应插件的 bundle 目录，由 specifier 的 `bundlePath` 属性提供。
- **Filza URL**：`filza://view` + 一次性 percent-encoded 的绝对路径。
- **Fila URL**：`fila://view` + 与 Filza 相同的一次性 percent-encoded 绝对路径；Fila 文档规定 `fila://view/<path>` 直接打开文件夹，URL 路径解码一次。

## 行为要求

### F1 入口展示

- 语言选择页在 `bundlePath` 非空时显示“文件夹”分组、页脚说明与打开按钮；`bundlePath` 为空时不显示该分组。
- 分组标题为 `Folder` / `文件夹`。

### F2 打开顺序与回退

- 点按按钮时，先对 Filza URL 调用 `UIApplication openURL:options:completionHandler:`。
- 仅当该调用返回失败（completion `success == NO`）时，才对 Fila URL 发起同样的调用。
- Filza 调用成功即停止，不再尝试 Fila。
- 两个 URL 都构造失败或都打开失败时，进入 F3 的失败提示。
- 不使用 `canOpenURL` 或安装状态探测决定顺序；顺序固定为 Filza → Fila。

### F3 失败提示

- Filza 与 Fila 均无法打开时，在主线程弹出 `UIAlertController`（Alert 样式）。
- 弹窗标题为 `File Manager Unavailable` / `无法打开文件管理器`。
- 弹窗正文为 `Couldn't open Filza or Fila. Make sure one of them is installed and its URL scheme is enabled.` / `没有成功打开 Filza 或 Fila。请确认已安装其中之一，并且当前版本支持 URL Scheme。`
- 弹窗只有一个确认按钮 `OK` / `好的`。

### F4 界面文案

- 按钮显示 `Open in File Manager` / `在文件管理器中打开`，不写具体应用名。
- 页脚说明为 `Open this tweak's bundle folder. Filza is used when available; otherwise Fila.` / `打开这个插件的 bundle 文件夹，优先使用 Filza，未安装时自动使用 Fila。`
- 文案通过 `TLLocalizedString` 读取，key 使用 `filemanager.*` 命名（`filemanager.group_title`、`filemanager.group_footer`、`filemanager.open_button`、`filemanager.unavailable_title`、`filemanager.unavailable_message`、`filemanager.unavailable_confirm`），en 与 zh-Hans 两套 `Localizable.strings` 均提供对应条目。
- 代码内 fallback 文案与 `.strings` 内容一致。

### F5 URL 构造

- 路径使用 `stringByAddingPercentEncodingWithAllowedCharacters:[NSCharacterSet URLPathAllowedCharacterSet]` 编码一次；编码失败时退回原始路径。
- Filza URL 为 `filza://view` + 编码路径；Fila URL 为 `fila://view` + 编码路径。

## 不变量

- 不改变语言覆盖能力（资源型覆盖、适配器型覆盖、B8 实时刷新）的任何行为与文案。
- 不新增网络、私有 API、后台任务或持久化写入；按钮动作只在点按时触发一次 URL 打开。
- 不修改 `Tweak.x`、`TLAdapters.h`、打包脚本。

## 已知限制

- 以 openURL 回调为准，不检测安装状态：Filza 已安装但拒绝该 URL（版本不支持 Scheme）时同样回退 Fila。
- 只支持 Filza 与 Fila，不覆盖其它文件管理器。
- 打开的目标仅为当前插件的 bundle 文件夹，不接受任意路径输入。
