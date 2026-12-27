# 资源后端配置

资源后端用于接入需要预先构建和初始化的资源系统。只有项目使用 AssetBundle、Addressables 或自定义构建型资源方案时才需要配置。

打开方式：`Edit` → `Project Settings` → `Fink Framework` → `Resource Backend`。

## 1. 选择资源后端

| 类型 | 说明 | 建议 |
| --- | --- | --- |
| **None** | 不启用构建型资源后端，仅使用 Resources、File、Http 等即时加载方式。 | 小型项目、原型或无热更新需求的项目。 |
| **AssetBundle** | 使用 Unity 传统 AssetBundle 方案。 | 适合已有 AB 流程的旧项目，新项目通常不优先选择。 |
| **Addressables** | 使用 Unity Addressables，支持依赖、远程资源和版本管理。 | 中大型项目和长期维护项目的推荐选择。 |
| **Custom** | 接入 YooAsset 或自研资源系统。 | 已有独立资源方案，且愿意实现框架接入层的项目。 |

如果项目只使用 `ResourcesProvider`、`FileProvider` 或 `WebProvider`，保持 `None` 即可。

## 2. AssetBundle 详细设置

选择 `AssetBundle` 后，需要配置：

- **内置 AB 根路径**：通常指向 `StreamingAssets` 下的资源包目录；
- **热更 AB 根路径**：通常指向 `PersistentDataPath` 下的更新目录；
- **平台目录名**：例如 `StandaloneWindows64`、`Android` 或 `iOS`；
- **启用 Hotfix AB**：决定是否优先考虑热更资源包。

框架负责运行时加载与引用管理，不提供完整的 AssetBundle 构建、下载、版本校验或差分更新工具。项目需要自行准备对应的构建与发布流程。

> `v1.2.0` 起统一了后端配置资产命名：若旧工程仍存在 `AssetBundleBackendSettings.asset` 或 `AddressablesBackendSettings.asset`，请连同 `.meta` 补齐 `Asset` 后缀（改为 `AssetBundleBackendSettingsAsset.asset` / `AddressablesBackendSettingsAsset.asset`）。

## 3. Addressables 详细设置

选择 `Addressables` 后，可设置是否允许同步加载。该选项默认关闭。

同步加载可能通过等待完成的方式阻塞主线程，只建议在明确可控的初始化阶段使用；常规运行流程优先使用异步加载。

使用前请先在 Unity 项目中正确安装并配置 Addressables 包、分组、构建路径和远程服务。

v1.1.4 起，选择 Addressables 后端但未安装 `com.unity.addressables` 时，框架会输出包缺失提示；已安装包但 `FinkFramework.Addressables` 扩展程序集不可用时，会提示检查导入和编译错误。核心程序集不直接依赖可选包，未安装时仍可编译并使用 Resources / AssetBundle。

UI 面板默认仍从 Resources 加载。要跟随 Addressables，在 [UI Settings](/ui-system/configuration/#面板加载来源) 中选择“跟随资源后端”。UI 的 `Preload<T>()` 会读取这里的 `Allow Sync Load`；非 Resources 的 `Open<T>()` 仍要求先预加载成功。

## 4. 自定义后端

选择 `Custom` 后，需要提供自定义的配置 `ScriptableObject`，并实现对应的资源加载 Provider、初始化逻辑和构建流程。当前核心 `ResManager` 不会根据 `CustomBackendSettings` 自动创建 Provider，项目需要在自己的初始化代码中调用 `AddProvider` 完成注册。框架提供接入点，但不会假设第三方系统的具体实现。

## 5. 使用建议

- 在项目早期确定唯一的主要构建型资源后端，避免同时维护多套发布流程；
- 切换后端后，重新验证初始化、同步与异步加载、引用释放以及异常处理；
- 后端配置完成后，继续阅读[基础使用](/resload/basic-usage/)；需要扩展资源来源时再阅读[资源插件系统](/resload/provider/)；
- 自 `v1.2.0` 起，`ResManager` 支持常驻资源锁定（`SetPinned<T>` / `IsPinned<T>`），`ClearDic` / `ClearDicAsync` 默认 `includePinned = false` 以保留常驻资源（内置音频 Mixer 与活跃 BGM 不会在切场景时被误卸载）。
