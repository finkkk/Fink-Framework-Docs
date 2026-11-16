# 音频系统基础使用

使用前先完成[音频系统配置](/audio-system/configuration/)，确认模块已启用，Mixer 和音效播放器资源可用。以下示例中的音频路径是业务资源示例，需要替换为项目中的实际地址。

## 1. 准备资源与入口

业务脚本使用：

```csharp
using Cysharp.Threading.Tasks;
using FinkFramework.Runtime.Audio;
using UnityEngine;
```

以 Resources 资源为例：

```text
Assets/Game/Resources/Audio/
├── Music/BGM_Main.ogg
└── SFX/UI_Click.wav
```

对应地址为 `res://Audio/Music/BGM_Main` 和 `res://Audio/SFX/UI_Click`，不包含扩展名。音频目录可以自行组织；其他来源使用[资源加载系统](/resload/basic-usage/)支持的完整地址，并确保对应 Provider 已注册。

音频是可选模块时，先检查开关：

```csharp
if (!AudioManager.IsEnabled)
    return;

AudioManager audio = AudioManager.Instance;
```

`IsEnabled` 只读取配置，不创建音频服务。关闭模块时直接访问 `Instance` 会抛出未启用异常；输出配置无效也会阻止初始化，应先修正配置。

## 2. 播放背景音乐

推荐在异步流程中等待音乐加载：

```csharp
private async UniTask PlayMainMusicAsync()
{
    if (!AudioManager.IsEnabled)
        return;

    AudioSource source = await AudioManager.Instance.PlayMusicAsync(
        "res://Audio/Music/BGM_Main");

    if (!source)
        Debug.LogWarning("背景音乐加载失败或请求已失效");
}
```

音乐使用全局唯一播放器，默认循环并跨场景保留。再次播放音乐时，框架会在新 Clip 就绪后替换当前音乐并释放旧资源。

同步播放适合已缓存或较小的资源：

```csharp
AudioManager.Instance.PlayMusic("res://Audio/Music/BGM_Main");
```

同步方法在当前调用中加载资源，不返回播放器。较大的音乐文件应优先使用异步入口。

## 3. 播放音效

### 单次音效

```csharp
AudioSource source = AudioManager.Instance.PlaySound(
    "res://Audio/SFX/UI_Click");
```

普通非循环音效结束后会自动回收，一般不需要手动停止。同步方法还支持可选 `callback`，在加载及播放请求结束时返回播放器，失败时传入 `null`。

### 异步与跟随音效

```csharp
private async UniTask PlayFootstepAsync(GameObject player)
{
    if (!AudioManager.IsEnabled)
        return;

    AudioSource source = await AudioManager.Instance.PlaySoundAsync(
        "res://Audio/SFX/Footstep",
        isLoop: false,
        fatherObj: player);

    if (!source)
        Debug.LogWarning("脚步音效未能播放");
}
```

传入 `fatherObj` 会将播放器挂到目标对象下；需要空间音效时，还应在 `SoundPlayer` 预制体上配置 3D 混合和距离衰减。

### 循环音效

```csharp
AudioSource engine = AudioManager.Instance.PlaySound(
    "res://Audio/SFX/Engine",
    isLoop: true,
    fatherObj: vehicle);

// 循环播放结束时，主动停止并回收。
AudioManager.Instance.StopSound(engine);
engine = null;
```

循环音效不会自然结束。停止指定音效应使用 `StopSound(source)`，让框架同时释放 Clip 引用并归还池对象；不要直接销毁框架持有的播放器。

## 4. 使用回调与句柄

### 回调方式

```csharp
AudioManager.Instance.PlaySoundAsyncCallback(
    "res://Audio/SFX/Explosion",
    source =>
    {
        if (!source)
        {
            Debug.LogWarning("爆炸音效加载失败或请求已失效");
            return;
        }

        Debug.Log("爆炸音效请求成功");
    });
```

背景音乐也提供 `PlayMusicAsyncCallback(path, callback)`。这些回调表示加载及播放请求结束，不是音频自然播放结束事件。

### 句柄与进度

```csharp
private async UniTask PlayExplosionWithProgressAsync()
{
    if (!AudioManager.IsEnabled)
        return;

    AudioOperation operation = AudioManager.Instance.PlaySoundHandle(
        "res://Audio/SFX/Explosion");

    while (!operation.IsDone)
    {
        Debug.Log($"音效加载进度：{operation.Progress:P0}");
        await UniTask.Yield();
    }

    if (operation.IsFailed)
    {
        Debug.LogWarning("音效请求失败或已失效");
        return;
    }

    Debug.Log($"音效已加载：{operation.Clip.name}");
}
```

无需逐帧读取进度时，可直接 `await operation.WaitUntilDone()`，然后检查 `IsFailed`。等待结束本身不会将失败转换为异常。

音乐句柄入口为 `PlayMusicAsyncHandle(path)`。两类句柄也都支持 `Completed` 事件，详细状态见[运行时 API 使用](/audio-system/api/#_6-audiooperation)。

## 5. 调整全局与分类音量

```csharp
AudioManager audio = AudioManager.Instance;

audio.ChangeGlobalValue(0.8f);
audio.ChangeMusicValue(0.5f);
audio.ChangeSoundValue(0.6f);

Debug.Log($"全局：{audio.GlobalVolume}");
Debug.Log($"音乐：{audio.MusicVolume}");
Debug.Log($"音效：{audio.SoundVolume}");
```

此时框架音乐播放器的 `volume` 为 `0.8 × 0.5 = 0.4`，音效播放器为 `0.8 × 0.6 = 0.48`。读取到的 `MusicVolume` 和 `SoundVolume` 是分类目标值，不包含全局倍率。

传入 `0` 可静音，`1` 为完整目标音量；有限越界值会限制到 `0～1`，`NaN` 或无穷大会抛出 `ArgumentOutOfRangeException`。调整全局音量不会覆盖音乐和音效的分类目标值，新创建或复用的播放器也会沿用当前音量。

这些方法直接控制框架播放器，不会修改 Mixer 参数。音量偏好需要跨启动保存时，可通过[存档系统](/save-system/basic-usage/)保存三个目标值，再在启动流程中应用。

## 6. 暂停、恢复与停止

### 背景音乐

保存本次异步播放成功返回的音乐源，可暂停并从原位置恢复：

```csharp
AudioSource music = await AudioManager.Instance.PlayMusicAsync(
    "res://Audio/Music/BGM_Main");

if (music)
{
    AudioManager.Instance.PauseMusic(string.Empty);
    // 在后续恢复逻辑中调用。
    music.UnPause();
}
```

`PauseMusic(name)` 当前只操作全局音乐播放器，`name` 不参与查找。框架没有单独的 `ResumeMusic` API，重新调用播放接口会重新开始播放。`PauseMusic` 不会取消仍在加载的音乐请求。

彻底停止时调用：

```csharp
AudioManager.Instance.StopMusic();
```

该方法释放当前音乐 Clip，并使尚未完成的音乐请求失效，避免停止后旧请求又开始播放。

### 全部音效

```csharp
AudioManager.Instance.ToggleAllSounds(false); // 暂停并保留播放位置
AudioManager.Instance.ToggleAllSounds(true);  // 从原位置继续
```

暂停期间新发起或加载成功的音效也会保持暂停，恢复时统一继续。该开关只影响音效，音乐仍需单独控制。

```csharp
AudioManager.Instance.ClearSound(); // 停止、释放并回收全部音效
```

`ClearSound` 包括加载中的音效请求，不会停止背景音乐，也不会影响项目自己的外部 `AudioSource`。清空音效不会重置全局音效暂停开关；若此前暂停过，需要按业务流程调用 `ToggleAllSounds(true)`。

## 7. 请求失效与资源生命周期

| 场景 | 当前行为 |
| --- | --- |
| 连续请求音乐 A、B，A 更晚加载完成 | 后发 B 优先，A 不会覆盖 B |
| 加载音乐时调用 `StopMusic()` | 旧请求失效，加载完成后不会恢复播放 |
| 音效加载中调用 `StopSound(operation.Source)` | 取消该播放器本次请求的播放资格并回收 |
| 调用 `ClearSound()` | 当前播放及加载中的音效请求全部失效 |
| 音效源因池上限被复用 | 旧请求不能重新控制被复用的播放器 |

上述失效处理不等同于中断底层 Provider 的加载。句柄可能在底层加载结束后才完成为失败，已成功加载但未交给播放器的资源由框架释放。

返回的 `AudioSource` 和 Clip 都由框架管理。音效自然结束或主动回收后，应丢弃业务层保存的旧播放器引用，避免它被池复用后误操作另一段声音。

普通场景切换会自动清理音效并保留音乐；需要在业务对象销毁前提前停止循环音效时，可通过 `AudioManager.TryGetInstance()?.StopSound(source)` 查询已有服务，避免清理代码意外创建新服务。
