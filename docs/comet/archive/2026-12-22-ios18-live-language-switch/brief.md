# 目标

修复 iOS 18 上 TweakLang 的语言切换必须“杀掉设置.app 才生效”的问题：在 TweakLang 中修改目标插件偏好面板的语言后，无需结束设置.app，离开并重新进入该插件设置页即显示新语言；切回“系统默认”同样即时恢复。

# 范围

## 调查结论（真机实测）

- 设备：iPhone SE 2（iPhone12,8），iOS 18.4，roothide，TweakLang 1.1.8 诊断构建。
- 测试对象：NiceBarx（`com.niceios.nicebarx14`，标准 `.lproj` / `Localizable.strings` 资源型 bundle）。
- 根因：设置.app 在同一进程内缓存偏好面板的 `PSListController` 实例（本机为 `NBXRootController`）。从目标页返回再进入时复用同一实例，不重建 specifier，也不再调用 `NSBundle` 本地化接口，因此 B4/B5 的翻译结果停留在首次构建时的语言。实测日志：16:19:14 首次进入（en）→ 16:19:59 切到 zh-Hans → 16:21:13 重新进入，期间没有任何 `localizedStringForKey:` 调用，页面仍为英文；杀掉 Preferences 进程后重新进入才显示中文。
- 修复原型（真机验证）：hook `-[PSListController viewWillAppear:]`，比较该控制器对应 bundle 当前生效语言与上次出现时的语言，不同时调用 `reloadSpecifiers`。重新进入时日志显示本地化接口按新语言重新调用，NiceBarx 页面即时切换成功。
- 进程重启并非问题根因：Darwin 通知、`loadPreferences()` 重载映射、strings 缓存清空均正常（16:19:59 日志确认映射已切到 zh-Hans）；失效点只在设置.app 的控制器缓存。

## 目录结构

### 修改

- `Tweak.x`：新增 `PSListController` 的 `viewWillAppear:` hook；用关联对象记录每个控制器上次出现时生效的语言，语言变化时调用一次 `reloadSpecifiers`。生效语言：资源型取 `targetLanguageForBundle`，适配器型取该适配器已声明且已配置的语言，均无则为系统默认。首次出现只记录、不重建；现有 B4/B5 字符串解析逻辑不变。
- `README.md`：删除“如果没有立即生效，先完全退出设置.app”的旧说明，改为“返回后重新进入该面板即生效（iOS 18 无需退出设置.app）”。
- `docs/comet/changes/ios18-live-language-switch/specs/preference-pane-language-override/spec.md`：完整目标规格，在既有 B1–B7 基础上新增 B8（设置面板进程内刷新），并补充对应不变量与限制。

### 不新建

- 不新增依赖、第三方库或构建步骤；不改 Makefile、控制文件、适配器注册表 `TLAdapters.h`。
- 不修改第三方插件文件，不新增注入进程。

# 关键决定

- “实时生效”按用户描述定义为：选择语言后返回，再重新进入目标插件设置页即显示新语言，无需结束设置.app；不要求目标页正在显示时被后台变更强制刷新（用户切换语言时目标页必然不在前台）。
- 刷新对资源型与适配器型面板使用同一机制；适配器面板无实机样本，验收以代码路径审查与资源型真机实测为准。
- 系统默认（删除覆盖）也视为一次语言变化，重新进入时触发一次恢复系统语言的重建。

# 非目标

- 不处理插件自身把语言判定缓存进静态变量/单例的情况（既有已知限制，仍需插件自身重新查询）。
- 不改 TweakLang 列表、语言选项、偏好键或通知协议。
- 不改 B4/B5 的匹配条件、适配器注册表内容或注入进程。
- 不实现目标页正在前台时由外部偏好变更触发的即时刷新。
- 不为 iOS 18 以下系统做专门适配或额外验收；hook 对旧系统应保持无害，但本 change 只在 iOS 18.4 真机验收。

# 验收示例

- A1：设置.app 进程不重启，NiceBarx 从 zh-Hans 切到 en 后重新进入其设置页，页面文案为英文；反向切回 zh-Hans 后重新进入，文案为简体中文。
- A2：NiceBarx 选择“System Default”后重新进入设置页，页面恢复系统语言。
- A3：安装修复版本并重启设置.app 后，首次进入已配置语言的 NiceBarx 设置页直接显示配置语言，无旧语言闪现、无重复构建。
- A4：首次进入目标面板不会额外触发 `reloadSpecifiers`；仅当语言相对上次出现发生变化时重建一次（运行日志验证）。
- A5：未配置语言覆盖的系统设置页与插件面板不受影响：不崩溃、不被反复重建；现有资源型覆盖在重启设置.app 后仍正常。
- A6：适配器路径未被改动：B5 hook、注册表与 `bundleName` 不变量保持原样，刷新逻辑对适配器 bundle 使用其声明语言（代码审查）。
