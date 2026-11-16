# 音频系统运行时 API 使用

本页列出音频系统对业务开放的运行时入口。播放流程示例见[基础使用](/audio-system/basic-usage/)，输出资产与模块开关见[音频系统配置](/audio-system/configuration/)。

```csharp
using Cysharp.Threading.Tasks;
using FinkFramework.Runtime.Audio;
using UnityEngine;
using UnityEngine.Events;
```

所有调用和句柄访问都应在运行期间的 Unity 主线程完成。返回的播放器与 Clip 归框架持有，调用方不应销毁播放器、归还池对象或额外卸载 Clip。

## 1. 服务入口与状态

| API | 类型 | 行为 |
| --- | --- | --- |
| `AudioManager.IsEnabled` | 静态 `bool` | 读取模块开关，不创建服务、不加载 Mixer |
| `AudioManager.Instance` | 静态 `AudioManager` | 获取或初始化单例；模块关闭或输出配置无效时抛出 `InvalidOperationException` |
| `AudioManager.HasInstance` | 静态 `bool` | 当前是否存在已启用且已初始化的服务，不触发创建 |
| `AudioManager.TryGetInstance()` | 静态方法，返回 `AudioManager` | 仅返回已启用的现有服务，否则为 `null` |
| `GlobalVolume` | 实例只读 `float` | 全局目标音量，默认 `1` |
| `MusicVolume` | 实例只读 `float` | 音乐分类目标音量，默认 `1`，不包含全局倍率 |
| `SoundVolume` | 实例只读 `float` | 音效分类目标音量，默认 `1`，不包含全局倍率 |

可选模块调用示例：

```csharp
if (AudioManager.IsEnabled)
    await AudioManager.Instance.PlayMusicAsync("res://Audio/Music/BGM_Main");

// 清理阶段只查询已有服务。
AudioManager.TryGetInstance()?.ClearSound();
```

音量属性读取不会触发播放。音乐切换、停止与池复用不会重置目标音量；同一实例关闭后重新启用也保留目标值，但不会自动持久化到存档。

## 2. 音乐播放 API

以下均为 `AudioManager` 实例方法：

```csharp
void PlayMusic(string fullPath);

UniTask<AudioSource> PlayMusicAsync(string fullPath);

void PlayMusicAsyncCallback(
    string path,
    UnityAction<AudioSource> callback = null);

AudioOperation PlayMusicAsyncHandle(string fullPath);

void PauseMusic(string name);
void StopMusic();
```

| 方法 | 说明 |
| --- | --- |
| `PlayMusic` | 同步加载并循环播放，不返回播放结果 |
| `PlayMusicAsync` | 等待加载及播放请求，成功返回全局音乐源，失败或失效返回 `null` |
| `PlayMusicAsyncCallback` | 异步请求结束后回调；失败或失效时参数为 `null` |
| `PlayMusicAsyncHandle` | 返回操作句柄，支持进度、完成事件和等待 |
| `PauseMusic` | 暂停当前全局音乐源；`name` 参数保留但不参与查找 |
| `StopMusic` | 停止当前音乐、清空 Clip、释放引用，并使待完成音乐请求失效 |

常用播放入口默认循环。需要非循环音乐时使用下方 `PlayAudioHandle` 并指定 `isLoop: false`。恢复已暂停音乐可对成功返回的音乐源调用 `UnPause()`。

音乐只有一个播放器，后发请求优先。新 Clip 成功就绪后才替换旧音乐；新资源加载失败不会主动停止当前已播放的音乐。`PauseMusic` 仅暂停当前源，不使待完成请求失效。

## 3. 音效播放 API

```csharp
AudioSource PlaySound(
    string fullPath,
    bool isLoop = false,
    GameObject fatherObj = null,
    UnityAction<AudioSource> callback = null);

UniTask<AudioSource> PlaySoundAsync(
    string path,
    bool isLoop = false,
    GameObject fatherObj = null);

void PlaySoundAsyncCallback(
    string path,
    UnityAction<AudioSource> callback,
    bool isLoop = false,
    GameObject fatherObj = null);

AudioOperation PlaySoundHandle(
    string path,
    bool isLoop = false,
    GameObject fatherObj = null);

void StopSound(AudioSource source);
void ToggleAllSounds(bool isPlay);
void ClearSound();
```

| 参数 / 方法 | 说明 |
| --- | --- |
| `fullPath` / `path` | `ResManager` 支持的完整资源地址，须与相应 Provider 的规则一致 |
| `isLoop` | 是否循环，默认不循环；循环音效需要主动停止 |
| `fatherObj` | 跟随父对象；为空时使用框架默认挂载方式 |
| `callback` | 加载及播放请求结束回调，不是自然播放结束回调；失败或失效时收到 `null` |
| `StopSound` | 停止指定框架音效，取消待完成请求并回收资源与池对象；外部播放器不受影响 |
| `ToggleAllSounds(false)` | 暂停全部框架音效，保留位置；期间的新音效也保持暂停 |
| `ToggleAllSounds(true)` | 继续全部框架音效，使用 `UnPause()` 恢复 |
| `ClearSound` | 停止全部音效，包括加载中的请求；不停止音乐，不重置音效暂停状态 |

`PlaySound`、`PlaySoundAsync` 成功返回框架音效源，加载失败或请求失效时返回 `null`。句柄方式通过 `IsFailed` 报告结果。全局音效暂停期间，请求可以成功完成，但声音会保持暂停。

非循环音效播放结束后，在 `FixedUpdate` 清理阶段自动回收。单独对音效源调用 `Pause()` 不会登记框架的全局暂停状态，可能在清理时被当作已结束音效回收；统一暂停应使用 `ToggleAllSounds`。

## 4. 通用句柄入口

```csharp
AudioOperation PlayAudioHandle(
    string fullPath,
    bool isLoop,
    bool isMusic,
    GameObject fatherObj = null);
```

`isMusic: true` 选择全局音乐播放器，`false` 选择池化音效播放器。它只在音乐与音效之间选择，不创建额外音轨；`fatherObj` 只用于音效。

例如播放一次非循环音乐：

```csharp
AudioOperation operation = AudioManager.Instance.PlayAudioHandle(
    "res://Audio/Music/Result",
    isLoop: false,
    isMusic: true);

await operation.WaitUntilDone();
if (operation.IsFailed)
    Debug.LogWarning("结算音乐请求失败");
```

## 5. 音量 API

```csharp
void ChangeGlobalValue(float v);
void ChangeMusicValue(float v);
void ChangeSoundValue(float v);
```

| 方法 | 实际效果 |
| --- | --- |
| `ChangeGlobalValue` | 更新全局目标值，并重新应用全部框架播放器音量 |
| `ChangeMusicValue` | 更新音乐分类目标值，音乐源的 `volume = GlobalVolume × MusicVolume` |
| `ChangeSoundValue` | 更新音效分类目标值，音效源的 `volume = GlobalVolume × SoundVolume` |

有限数值会限制到 `0～1`；`NaN`、正负无穷大会抛出 `ArgumentOutOfRangeException`。`0` 为播放器静音，不会停止播放、释放资源或重置分类目标值。

新建与池复用播放器沿用当前音量。API 不写 Mixer 参数或 Snapshot，不调整框架之外的播放器；即使音乐和音效使用相同输出分组，分类音量仍独立。

## 6. AudioOperation

`AudioOperation` 表示一次异步加载及播放请求，不额外持有资源引用。

| 成员 | 类型 | 说明 |
| --- | --- | --- |
| `IsDone` | `bool` | 请求是否结束，成功与失败都会变为 `true` |
| `IsFailed` | `bool` | 加载失败、播放器失效或请求被后续操作取消时为 `true` |
| `Progress` | `float` | `0～1` 加载进度；请求结束后固定为 `1`，不能据此判断成功 |
| `Source` | `AudioSource` | 框架播放器；加载期间可用于 `StopSound`，失败时为 `null` |
| `Clip` | `AudioClip` | 成功加载的音频，失败时为 `null` |
| `Completed` | `event UnityAction<AudioOperation>` | 成功和失败均触发；完成后再订阅会立即收到当前结果 |
| `WaitUntilDone()` | `UniTask` | 等待请求结束；失败不会在此处转为异常，需继续检查 `IsFailed` |

```csharp
AudioOperation operation = AudioManager.Instance.PlaySoundHandle(
    "res://Audio/SFX/Explosion");

operation.Completed += completed =>
{
    if (completed.IsFailed)
    {
        Debug.LogWarning("音效请求失败或已失效");
        return;
    }

    Debug.Log($"音效请求成功：{completed.Clip.name}");
};
```

每个 `Completed` 监听器的异常独立记录，不会阻断其他监听器。异步回调入口也通过该事件分发；同步 `PlaySound` 的可选回调直接调用，不经过这层异常隔离。

完成事件不是播放结束事件。成功后的源可能被停止或回收，句柄不会因此重新变为失败；不要把旧句柄中的 `Source` 当作永久有效的播放身份。

## 7. 模块关闭与失败处理

```csharp
// 静态方法；配置关闭时立即清理已有服务，不创建服务。
AudioManager.ShutdownIfDisabled();
```

运行中由业务代码关闭配置开关时，可调用此方法立即撤销帧回调、播放器及资源引用。配置面板关闭模块时已调用该入口。重新启用后，下次访问 `Instance` 会重新初始化，音效暂停状态重置为可播放。

| 情况 | 处理方式 |
| --- | --- |
| 模块未启用 | `Instance` 及已有实例的播放、停止、音量等操作入口抛出 `InvalidOperationException`；使用前可检查 `IsEnabled` |
| Mixer 或输出配置无效 | 初始化抛出 `InvalidOperationException`；修正配置后可重新获取 `Instance` |
| 已发起的异步请求加载失败或失效 | `IsFailed = true`，`Source` / `Clip` 为空；任务或回调返回 `null` |
| 进度达到 `1` 或完成回调触发 | 仍须检查 `IsFailed`，失败同样完成 |
| 停止、清空或新请求覆盖旧请求 | 旧请求失去播放资格，底层资源加载不保证立即中断 |

音频 API 不提供 `CancellationToken` 参数。音乐通过 `StopMusic` 失效，音效可用 `StopSound(operation.Source)`，全部音效可用 `ClearSound`。失效请求可能等待底层加载结束后才报告失败，框架会释放其未提交的资源引用。
