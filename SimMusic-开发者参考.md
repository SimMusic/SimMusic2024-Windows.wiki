# 开发者模式

SimMusic 为开发者提供了开发者模式，以便您更快速地调试扩展、定位问题。

您可以打开「搜索」分页，在搜索框内输入 `OPENDEVTOOLS` 以打开 Electron 的 Web 开发者工具（DevTools）并启用 SimMusic 开发者模式。在您下次启动此应用时，左上方导航栏将显示「开发者工具」图标以便您快速打开调试工具。

如需退出开发者模式，请在控制台中输入 `config.setItem("devMode", false)`，按下回车后重启此应用即可。

> [!CAUTION]
> 如果您是普通用户，请不要打开「开发者模式」。此外，**请务必不要在控制台中粘贴任何您无法理解的代码。**


# 第一个扩展

SimMusic 扩展允许您自由地在 SimMusic 主窗口执行代码以个性化您的体验。扩展代码拥有与 SimMusic 本体相同的权限，因此您也可以制作扩展来对 SimMusic 的功能进行修改或增强。

当然，扩展最常见的用途是为 SimMusic 添加新的歌曲播放源。SimMusic 为扩展提供了一套完善的接口，覆盖了歌单、搜索、曲目播放、曲目下载等各方面，因此您可以利用扩展将您自己的在线音乐服务无缝地集成进 SimMusic 中并拥有与本地播放相同的优秀体验。

我们默认您开发的扩展仅用于接入您自己的音乐服务。如果您的扩展对第三方主体的著作权或其他权利造成了侵犯，相关责任需要由您进行承担。

## 清单文件

要开发一个扩展，您首先需要一个清单文件以向 SimMusic 的扩展加载器提供扩展的基本信息。清单文件名固定为 `manifest.json`。

以下是一个完整的清单文件实例及相关字段说明：
```javascript
{
	"extName": "扩展名称，用于在 SimMusic 扩展管理中显示，必填",
	"uiName":"扩展缩写名，用于在 SimMusic 界面其他场景（例如搜索源名称、左侧导航栏小标题等）中显示，非必填，若此字段留空但上述场景中有引用，将使用 extName 字段替换",
	"entries":[
		"一个数组",
		"其中包含所有扩展运行所需的 JavaScript 文件",
		"均填写相对于根目录的路径，无需前置斜杠",
		"例如: index.js"
	],
	"packageId":"扩展包名，应具有唯一性，必填",
	"version":"版本号，格式自定，必填"
}
```

## 扩展开发

对于一个基础的播放扩展，您可以参考 SimMusic 代码库中的 `/src/frontend/assets/components/LocalFolderExtension.js` 文件进行开发。这是 SimMusic 内置的「本地文件播放支持」扩展，演示了如何接入完整的 SimMusic 播放体验。

以下文档将详细说明扩展各模块的接入方法。

### `config`
**介绍**
`config` 是 SimMusic 内置的轻量高效配置存储库，拥有 `getItem`、`setItem` 与 `listenChange` 方法，通常用于记录用户偏好配置。
- **`defaultConfig`**<br>
`defaultConfig` 是 SimMusic 主窗口中的全局变量，用于记录各配置项的默认值。如果在没有调用过 `setItem` 时调用了 `getItem` 方法，则会返回 `defaultConfig` 中对应键的值。`defaultConfig` 不会被存储，您需要在扩展每次载入时设置对应的值。使用示例：
```javascript
defaultConfig.extensionSettings = true;
```

- **`config.setItem(key, value)`**<br>
在 `config` 库中写入项目。其中 `key` 只能是字符串类型，需在 SimMusic 整体具有唯一性，推荐在键名添加扩展包名前缀以避免冲突。

- **`config.getItem(key)`**<br>
从 `config` 库中读取项目。其中 `key` 只能是字符串类型。

- **`config.listenChange(key, callback)`**<br>
当**在主窗口**使用 `config.setItem(key)` 方法后，将会调用 `callback(newValue)` 函数进行回调。同一 `key` 只能注册一次 `listenChange`，多次注册以最后一次的回调为准。


### `SettingsPage`
**介绍**
`SettingsPage` 是 SimMusic 设置页相关方法。您可以快速在设置页中增加配置项，以便用户进行设置。

- **`SettingsPage.data`**<br>
`SettingsPage.data` 是一个数组，存储了在设置页中渲染的所有条目。每个条目均为一个 Object，其具有如下属性：

|参数名|功能|可选值|
|--|--|--|
|`type`|指定设置项的类型|必填，可选以下值<br/>`title` ：设置类标题<br/>`boolean` ：开关类设置，存储为 `true` / `false`<br/>`select` ：选项框设置<br/>`range` ：滑块设置<br/>`input` ：输入框设置<br/>`color` ：颜色选择设置<br/>`button` ：复杂设置项，可点击按钮自行处理逻辑|
|`text`|标题栏文本 (`type:title`) 或 设置项标题|必填，任何字符串|
|`description`|`type` 非 `title` 可用|选填，任何字符串|
|`configItem`|`type` 非 `title / button` 可用，设置条目绑定的 `config` 中的 `key`|`type` 非 `title / button` 则必填<br/>任何字符串，与 `config` 中的键名对应|
|`badges`|`type` 非 `title` 可用，设置项旁小标记|选填，可选以下值<br/>`experimental` ：实验性<br/>`pending` ：尚未支持<br/>此外的任何值将直接作为 HTML 内容渲染|
|`inputType`|`type:input` 可用，指定 `<input type="(value)">`|选填，详见 MDN Web Docs|
|`min` & `max`|`type:range` 可用，指定滑块最小值与最大值|选填，数字（支持小数点），且 `min` < `max`|
|`options`|`type:select` 可用，指定选项内容|`type:select` 则必填，为 Array 形式<br/>格式为 `[[val1, txt1], [val2, txt2], ...]`<br/>`valN` 即为写入 `config` 的内容，`txtN` 即为显示给用户的选项|
|`attachTo`|当附着的目标配置项被用户开启（`true`）时<br/>此配置条目才会显示，否则会被收折<br/>参考官方设置项中 `歌词多语言支持` 后 `歌词翻译字号` 的效果|选填，设置页出现过且 `type:boolean` 的设置项键名|
|`onclick`|`type:button` 可用，用户点击设置条目后的处理逻辑|`type:button` 则必填|

您可以使用 `SettingsPage.data.push(item)` 或者 `SettingsPage.data = SettingsPage.data.concat([...items])` 来添加配置项，**只有在用户首次打开设置页前添加的配置项会被渲染**，请不要修改或删除主程序内置的、其他扩展添加的配置项。

> 其他内容仍待补充  请参阅本地文件支持扩展 

## 扩展打包

请将扩展运行所需的所有文件打包为一个 `zip` 格式的文件，务必在压缩包根目录包含 `manifest.json`。随后，将此压缩包拖入「扩展管理」分页即可完成安装。


# 提交扩展

请提交一个 [Issue](https://github.com/Simsv-Software/SimMusic2024/issues) 并附上扩展的 GitHub 开源库地址和扩展包下载地址（如果不包含在仓库的 Releases 中）。请确保扩展源代码清晰可读，若源代码经过混淆或闭源，您的请求将会被直接拒绝。