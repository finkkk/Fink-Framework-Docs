# 音频系统概述

Fink Framework 的音频系统以 `AudioManager` 为统一入口，管理背景音乐、音效、全局与分类音量，以及播放资源的加载和回收。系统支持内置或自定义 `AudioMixer`，并提供同步、`UniTask`、回调和操作句柄四种调用方式。

运行时命名空间为 `FinkFramework.Runtime.Audio`。`AudioManager` 是普通 C# 单例，不需要在场景中挂载组件；所有音频 API 都应在运行期间的 Unity 主线程调用。

配置入口：

```text
Edit → Project Settings → Fink Framework → Audio System
```

## 1. 系统组成

| 组件 | 职责 |
| --- | --- |
| `AudioManager` | 管理音乐播放器、池化音效播放器、音量状态与资源释放 |
| `AudioOperation` | 表示一次异步加载及开始播放请求，提供进度、结果和完成事件 |
| `AudioSettingsAsset` | 保存模块开关、自定义 Mixer 和输出分组引用 |
| `AudioSettingsRuntimeLoader` | 解析输出配置，校验 Mixer 和分组归属 |
| `ResManager` | 按完整资源地址加载与释放 `AudioClip` |
| `PoolManager` / `MonoManager` | 复用音效播放器，并定期回收播放结束的音效 |

## 2. 音乐与音效

| 类型 | 播放方式 | 生命周期 |
| --- | --- | --- |
| 背景音乐 | 全局唯一的 `MusicPlayer`，常用入口默认循环播放 | 首次播放时创建并跨场景保留；切换音乐或停止时释放旧 Clip |
| 音效 | 每次请求从对象池获取一个 `SoundPlayer` | 非循环音效结束后自动回收；循环音效需要主动停止 |

音乐采用后发请求优先的规则。发起新音乐请求或调用 `StopMusic()` 后，旧的未完成请求不会重新覆盖当前播放。

音效支持传入 `fatherObj`，将播放器挂到角色或场景对象下。空间混音、距离衰减等参数由 `SoundPlayer` 的 `AudioSource` 配置决定，详见[音频系统配置](/audio-system/configuration/#_6-音效播放器与空间音效)。

## 3. 输出与音量

未指定自定义 Mixer 时，系统使用内置 `MasterMixer` 的 `Master`、`Music` 和 `SFX` 分组。指定自定义 Mixer 后，通过配置资产明确选择全局、音乐和音效输出。

框架音量直接作用于自己持有的 `AudioSource.volume`：

```text
音乐播放器音量 = GlobalVolume × MusicVolume
音效播放器音量 = GlobalVolume × SoundVolume
```

三个目标音量默认均为 `1`，有效范围为 `0～1`。框架不写入 Mixer 的音量参数、效果或 Snapshot，无需暴露 `MusicVolume`、`SFXVolume` 等 Mixer 参数。自定义 Mixer 中的效果和衰减仍会继续影响最终听感。

音乐和音效即使使用同一个输出分组，也可以分别调整分类音量。项目中自行创建的外部 `AudioSource` 不受框架音量 API 控制。

## 4. 一次异步音效播放的流程

```text
获取池化 SoundPlayer
        ↓
ResManager 异步加载 AudioClip，更新 AudioOperation.Progress
        ↓
检查请求是否仍有效
        ├─ 失败或失效：释放已加载资源，回收本次音效源
        └─ 成功：设置输出、音量和循环状态，开始播放
                    ↓
              完成 AudioOperation
                    ↓
              非循环音效播放结束后自动回收
```

`AudioOperation` 完成表示加载及播放请求已经结束，成功和失败都会完成；它不表示声音已经自然播放完毕。全局音效暂停期间，新加载成功的音效也会保持暂停。

## 5. 启停与资源管理

模块开关位于独立的 `Audio System` 配置页。关闭时不会创建音频服务、加载 Mixer 或注册持续清理回调；访问 `AudioManager.Instance` 会抛出明确的未启用异常。可选音频逻辑应先检查 `AudioManager.IsEnabled`。

Clip 的资源引用由框架负责释放，业务代码不需要再对这些 Clip 调用 `ResManager.UnloadAsset`。返回的播放器仍归框架持有，音效回收后可能被对象池复用，不应长期保存旧引用控制后续播放。

框架普通场景切换会通过 `ClearSound()` 清理音效，背景音乐继续保留。叠加加载和按句柄卸载的清理规则参见[场景切换系统](/core-systems/scene/)。
