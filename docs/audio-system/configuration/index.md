# 音频系统配置

音频系统配置位于 `Edit` → `Project Settings` → `Fink Framework` → `Audio System`。本页设置模块开关、Mixer 和输出分组；业务中的音量调整使用[运行时 API](/audio-system/api/)。

![音频系统配置面板](/images/audio-system/set.webp)

## 1. 配置资产

音频设置保存在独立的 `AudioSettingsAsset` 中，由 `GlobalSettingsAsset.AudioSettings` 引用。默认资产平铺在以下目录：

```text
Assets/FinkFramework_Assets/Resources/FinkFramework/Settings/
├── GlobalSettingsAsset.asset
└── AudioSettingsAsset.asset
```

配置页顶部的“音频配置资产”用于指定当前模块配置。“定位配置资产”可在 Project 窗口选中它，“定位 Mixer”可选中当前自定义 Mixer 或内置 Mixer。

已有配置与引用会被复用；缺失时，编辑器加载器会补建配置资产并绑定引用。Player 会先查找默认 Resources 路径，仍缺失时使用缓存的内存默认值。默认值只用于配置兜底，不能替代缺失的 Mixer、输出分组或播放器预制体。

v1.1.6 起不再从旧 `GlobalSettingsAsset` 模块字段迁移音频设置，升级项目应检查新的音频配置资产。

## 2. 配置项总览

| 面板配置 | 字段 | 默认值 | 作用 |
| --- | --- | --- | --- |
| 启用音频模块 | `EnableAudioModule` | `true` | 控制框架音乐和音效播放服务 |
| 自定义 Mixer | `CustomMixer` | 空 | 空时使用内置 Mixer，指定后使用项目自己的 Mixer |
| 全局输出分组 | `MasterGroup` | 空 | 自定义 Mixer 中音乐和音效共同经过的上级分组 |
| 音乐输出分组 | `MusicGroup` | 空 | 框架音乐播放器的输出 |
| 音效输出分组 | `SoundGroup` | 空 | 框架音效播放器的输出 |

三个输出字段仅在指定自定义 Mixer 后显示和使用。内置模式会自动解析 `Master`、`Music`、`SFX` 分组。

关闭模块时，不初始化服务、不创建播放器，也不加载播放资源。运行中通过配置面板关闭模块，还会清理已存在的播放器、资源引用与帧回调。再次启用后，下次访问 `AudioManager.Instance` 会重新初始化；原有播放不会自动恢复。

## 3. 使用内置 Mixer

保持“自定义 Mixer”为空即可。框架通过以下地址加载内置资源：

```text
res://FinkFramework/Audio/MasterMixer
```

内置 Mixer 使用以下分组：

```text
Master
├── Music
└── SFX
```

请保留这三个分组的名称与唯一性。缺少 Mixer、缺少分组或出现同名匹配分组时，初始化会报告配置错误。

框架音量由播放器控制，不要求暴露 Mixer 参数；项目可以自行配置 Mixer 效果与 Snapshot。

## 4. 使用自定义 Mixer

1. 准备项目自己的 `AudioMixer` 及输出分组。
2. 将 Mixer 拖入“自定义 Mixer”。
3. 选择音乐和音效共同经过的“全局输出分组”。
4. 分别选择“音乐输出分组”和“音效输出分组”。
5. 确认面板没有配置错误，再进入运行模式。

::: info 自定义 Mixer 截图占位
此处预留自定义 Mixer 配置截图，展示 Mixer 引用、三个输出下拉框及对应分组层级。
:::

<!-- 截图补充后替换上方占位：![自定义 Mixer 与输出分组](/images/audio-system/custom-mixer.webp) -->

分组名称可自行定义，例如：

```text
Master
└── GameAudio              ← 全局输出分组
    ├── BackgroundMusic    ← 音乐输出分组
    └── Effects            ← 音效输出分组
```

下拉列表只显示当前 Mixer 的分组；音乐和音效输出进一步限定在全局分组本身及其子分组中。三者可以选择同一个分组，音乐与音效仍能独立调节播放器音量。

切换 Mixer 后应重新确认三个输出引用；在 Mixer 窗口修改层级后，可点击“刷新分组列表”。框架不会自动重建 Mixer 层级，也不会为无效的自定义配置静默切回内置输出。

## 5. 音量与生效时机

`AudioSettingsAsset` 负责模块与输出配置，三个运行时目标音量由 `AudioManager` 维护，默认均为 `1`：

| 调整入口 | 影响范围 |
| --- | --- |
| `ChangeGlobalValue(v)` | 全部框架音乐与音效播放器 |
| `ChangeMusicValue(v)` | 当前及后续框架音乐 |
| `ChangeSoundValue(v)` | 当前、加载中及后续框架音效 |

实际播放器音量为“全局音量 × 分类音量”。全局输出分组用于输出层级约束，`ChangeGlobalValue` 不会修改它的 Mixer 参数；外部播放器也不受影响。

Mixer 与输出分组在音频服务初始化时解析。调整输出配置后，建议重新进入运行模式验证。音量目标值不会自动写回配置资产或存档，需要持久化时由业务层保存，并在启动时重新应用。

## 6. 音效播放器与空间音效

音效使用框架内置池化预制体：

```text
res://FinkFramework/Audio/Base/SoundPlayer
```

预制体根节点需要保留 `AudioSource` 和 `PoolablePrefab`。当前内置池上限 `maxNum` 为 `50`；该值表示缓存与使用中对象的总上限。达到上限后，对象池可能复用仍在使用的音效源，使旧音效被替换。并发较高时应按项目需求调整上限。

需要角色跟随音效时，在播放接口中传入 `fatherObj`。框架会将播放器挂到该对象下并归零局部位置与旋转；3D 混合、衰减曲线和距离参数仍取决于预制体上的 `AudioSource`。内置预制体默认为 2D，单独传入父对象不会自动启用 3D 音效。

## 7. 构建前检查

`Edit` → `Project Settings` → `Fink Framework` → `Framework` 中提供独立的“启用音频配置打包检测”（`EnableAudioBuildCheck`），默认开启。

::: info 打包检测截图占位
此处预留 Framework 构建设置截图，展示“启用音频配置打包检测”选项。
:::

<!-- 截图补充后替换上方占位：![音频配置打包检测](/images/audio-system/build-check.webp) -->

启用后，构建前检查 Mixer 是否可用、输出分组是否属于当前 Mixer、音乐和音效是否位于全局分组内，以及输出资产是否错误地放在 `Editor` 目录。音频模块关闭时自动跳过此项检查。

该开关与 `editor://` 路径打包检查分别控制。关闭音频打包检测只影响构建阶段，配置面板提示与运行时必要校验仍然保留。
