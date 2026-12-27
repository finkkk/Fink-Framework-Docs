# 安装与初始化（Install & Setup）

本页将带你安装 Fink Framework（支持 **Git UPM**、**离线 UPM `.tgz`** 与 **传统 `.unitypackage`** 三种方式），并完成初始化设置。

> 框架开发工程使用 **Unity 2022.3.62f2**，Git UPM 安装已在 **Unity 2022.3** 和 **Unity 6.7** 验证。**同一项目只能保留一套 Fink Framework。**

## 1. 选择安装方式

| 安装方式 | 适用场景 | 获取渠道 |
| --- | --- | --- |
| **Git UPM**（推荐） | 希望通过 Package Manager 管理依赖、升级或锁定版本 | Git URL（`#upm-<版本>`） |
| **离线 UPM（`.tgz`）** | 无法直接访问 GitHub、内网或需要离线归档安装 | [GitHub Releases](https://github.com/finkkk/Fink-Framework/releases) |
| **传统安装（`.unitypackage`）** | 习惯直接放在 `Assets/` 下管理，或沿用旧项目流程 | [GitHub Releases](https://github.com/finkkk/Fink-Framework/releases) · [百度网盘（提取码：2333）](https://pan.baidu.com/s/1obZYHwBI4ZVnavCiCPE8BA?pwd=2333) |

### 1.1 Git UPM 安装（推荐）

1. 打开 **Window → Package Manager**；
2. 点击左上角 **`+`** → **Add package from git URL...**；
3. 输入带对应版本标签的 Git URL（以 `v1.2.1` 为例）：

```text
https://github.com/finkkk/Fink-Framework.git#upm-1.2.1
```

也可以直接编辑工程根目录的 `Packages/manifest.json`，在 `dependencies` 中添加：

```json
"com.finkkk.finkframework": "https://github.com/finkkk/Fink-Framework.git#upm-1.2.1"
```

::: warning 注意：必须携带 `#upm-<版本>` 标签
仓库 `main` 分支的根目录是完整的 Unity 开发工程（没有 `package.json`），只有每个发布版本的 `upm-<版本>` 标签根目录才是标准 UPM 包结构。去掉 `#upm-<版本>` 直接填写仓库地址会报错找不到 `package.json`。

另外，Git URL 需等对应版本的 `upm-<版本>` 标签发布到远端后才可安装。
:::

### 1.2 离线 UPM 安装（`.tgz`）

1. 从 [GitHub Releases](https://github.com/finkkk/Fink-Framework/releases) 下载对应版本的 `FinkFramework-<版本>.tgz`（例如 `FinkFramework-1.2.1.tgz`）；
2. 打开 **Window → Package Manager**；
3. 点击左上角 **`+`** → **Add package from tarball...**，选中下载好的 `.tgz` 文件导入。

### 1.3 传统安装（`.unitypackage`）

1. 从 [GitHub Releases](https://github.com/finkkk/Fink-Framework/releases) 或百度网盘镜像下载 `FinkFramework-<版本>.unitypackage`；
2. 双击或拖入 Unity 的 Project 窗口，等待导入并编译完成。

![Unity 导入完成示意图](/images/getting-started/import.webp)

无论采用哪种安装方式，导入并编译完成后都会弹出欢迎使用窗口，看到该窗口即表示安装成功。

![Fink Framework 欢迎窗口](/images/getting-started/welcome_panel.webp)

## 2. 框架依赖说明

两种发行渠道的依赖管理方式略有差异，安装前请先确认项目内没有重复程序集：

| 依赖库 | 用途 | `.unitypackage` 渠道 | UPM 渠道（Git / `.tgz`） |
| --- | --- | --- | --- |
| **UniTask** | 异步加载、任务系统支持 | 内置源码（`Plugins/UniTask`） | 内置源码（请勿重复安装） |
| **Odin Serializer** | 数据序列化与反射支持 | 内置源码（`Plugins/Odin`） | 内置源码 |
| **ExcelDataReader** | Excel 配表读取 | 内置 DLL | 内置 DLL |
| **Newtonsoft.Json** | JSON 解析与序列化 | 内置 DLL | 通过 Unity 官方包 `com.unity.nuget.newtonsoft-json` (`3.2.1`) 自动引入 |

此外，UPM 包还会自动声明以下 Unity 官方包依赖：`com.unity.ugui` (`1.0.0`) 和 `com.unity.textmeshpro` (`3.0.9`)。

::: tip 排重提示
- 若项目已经单独安装了 **UniTask**（例如通过 OpenUPM 或 `Assets/` 源码），请先确认其他插件对它的依赖关系，再保留一套，避免类型重复报错；
- 使用 UPM 渠道时，如果项目里曾手工导入过 `Newtonsoft.Json` DLL，也需要排重。
:::

## 3. 从传统安装切换到 UPM

如果你已经在用 `.unitypackage`，建议按以下顺序迁移，确保配置和业务数据无损：

1. **先备份整个工程并退出 Unity**；
2. 删除 `Assets/FinkFramework` 及其对应的 `Assets/FinkFramework.meta`；
3. 如果业务脚本已经依赖框架，请在**重新打开 Unity 之前**直接打开 `Packages/manifest.json`，在 `dependencies` 中加入：
   ```json
   "com.finkkk.finkframework": "https://github.com/finkkk/Fink-Framework.git#upm-1.2.1"
   ```
   这样可避免 Unity 在重新打开工程时因暂时缺少框架而出现大面积编译错误；
4. 重新打开 Unity，等待 Package Manager 拉取包并完成编译；
5. 原有的项目配置资产、本地化语言表、Excel 源数据、生成代码与 `FinkFramework_Data/` 均沿用原路径，无需迁移。

## 4. 检查与更新框架

欢迎窗口中的“立即检查更新”以及 `Project Settings → Fink Framework` 中的更新按钮均支持两种安装渠道。

![Fink Framework 项目配置与检查更新入口](/images/getting-started/set.webp)

点击后，框架会访问 [GitHub Releases](https://github.com/finkkk/Fink-Framework/releases) 比较当前版本与最新 Release：

- **传统 `.unitypackage` 安装**：发现新版本并确认后，自动下载对应的 `.unitypackage`，完成校验、备份 `Assets/FinkFramework` 并导入新版本；如果更新失败或被中断，更新器会尝试恢复更新前的文件。自动更新只替换 `Assets/FinkFramework`，不会修改配置、数据文件或已生成的业务脚本。
- **Git UPM 安装**：发现新版本后，可确认由 Package Manager 直接一键升级到新版 `upm-<版本>` 标签，也可复制目标版本的 Git URL 手动更新。UPM 安装会跳过传统包的恢复日志。
- **离线 `.tgz` 安装**：从 Releases 下载新版 `.tgz`，在 Package Manager 中选择 **Add package from tarball...** 覆盖安装。

> 欢迎窗口中的手动检查不受自动检查开关和检查间隔限制，随时都可以使用。

### 4.1 手动升级

- **Git UPM**：在 `Packages/manifest.json` 中将 `#upm-<旧版本>` 改为 `#upm-<新版本>`，回到 Unity 即可自动刷新；
- **离线 `.tgz` / `.unitypackage`**：进入 [GitHub Releases](https://github.com/finkkk/Fink-Framework/releases) 下载对应版本的安装包重新导入。

## 5. Framework 全局设置

通过以下任一方式可以打开框架配置：

- 点击欢迎窗口中的“打开框架设置”；
- 点击 `Edit` → `Project Settings` → `Fink Framework` 下的对应页面。

![Framework 全局设置](/images/getting-started/set_framework.webp)

### 5.1 设置脚本根目录

“全局脚本根目录”决定框架各类代码生成工具默认将脚本放在 `Assets` 下的哪个目录。输入框只需要填写 `Assets/` 后面的相对路径。

例如填写 `Scripts`，最终根目录就是：

```text
Assets/Scripts
```

建议在首次生成数据类、UI 脚本等内容前完成设置，并尽量保持路径稳定。这里不能填写绝对路径，也不要使用跳出 `Assets` 的路径。

### 5.2 设置更新检查

“启用版本更新检查”控制 Unity 编辑器是否自动从 GitHub 检查框架新版本；“检查间隔（天）”可设置自动检查的频率，默认每 1 天检查一次。

关闭自动检查后，欢迎窗口中的“立即检查更新”仍然可用，需要时可以手动检查。

### 5.3 其他全局选项

其余选项通常保持默认即可：

- **强制关闭 XR / 新输入系统 / URP**：默认关闭，让框架自动检测项目环境。只有项目明确不使用已安装的功能时才开启；
- **启用编辑器加载打包检测**：建议保持开启。构建前会检查 `editor://` 路径引用，避免编辑器专用资源被错误带入运行时；
- **启用音频配置打包检测**：默认开启，构建前检查 Mixer 和输出分组；音频模块关闭时跳过检查，详见[音频系统配置](/audio-system/configuration/)。

音频与本地化模块的启停开关分别位于各自的 `Audio System` / `Localization` 配置页，不使用对应模块时可在该页关闭。

## 6. 各系统的初始化配置

安装页只负责完成框架级别的基础设置。各模块的初始化与详细选项已分别放到对应系统中，使用某个模块前再阅读即可：

| 配置内容 | 对应文档 |
| --- | --- |
| 数据源、代码生成路径与数据加密 | [数据管线配置](/data-pipeline/configuration/) |
| 存档格式、槽位、历史备份与独立 AES 配置 | [存档系统配置](/save-system/configuration/) |
| UI 渲染、面板生成、输入导航与面板资源路径 | [UI 系统配置](/ui-system/configuration/) |
| 输入设备检测与设备切换策略 | [输入系统配置](/input-system/configuration/) |
| AssetBundle、Addressables 与自定义资源后端 | [资源后端配置](/resload/configuration/) |
| 音频模块开关、Mixer 与音乐/音效输出分组 | [音频系统配置](/audio-system/configuration/) |
| 本地化初始化 | [本地化配置](/localization/configuration/) |

完成全局脚本根目录设置后，就可以按项目实际需要进入相应模块继续配置和使用。
