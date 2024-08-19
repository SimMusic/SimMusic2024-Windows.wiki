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
		"例如 index.js"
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
从 `config` 库中读取项目。其中 `key` 只能是字符串类型。如果



> 尚待补充。

## 扩展打包

请将扩展运行所需的所有文件打包为一个 `zip` 格式的文件，务必在压缩包根目录包含 `manifest.json`。随后，将此压缩包拖入「扩展管理」分页即可完成安装。


# 提交扩展

请提交一个 [Issue](https://github.com/Simsv-Software/SimMusic2024/issues) 并附上扩展的 Github 开源库地址和扩展包下载地址（如果不包含在开源库的 Releases 中）。请确保扩展源代码清晰可读，源代码经过混淆的扩展或闭源扩展将被直接关闭 Issue。