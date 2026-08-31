# Actor Chroma Outline for Unreal Engine 5 (UE5)

![Actor Chroma Outline](Image/ActorOutlinePlugin_Logo.png)

[English](README.md)

Actor Chroma Outline 是一个面向 Blueprint 的 Unreal Engine Runtime 插件，用于给游戏中的 Actor 添加彩色轮廓。把插件组件添加到业务 Actor，在关卡中放置一个 Setup Actor，即可通过 Blueprint 或 C++ 控制轮廓效果。

插件使用 Unreal Engine 的 Custom Depth、Custom Stencil 和 Unbound 后处理材质。当前提供 5 种可见颜色、定时颜色切换、锁定、事件和 Gameplay Group。

## 兼容性

| 项目 | 值 |
| --- | --- |
| 插件版本 | `0.4.3` |
| 原生 Unreal Engine 版本 | `5.4-5.8` |
| 声明平台 | Windows 64-bit（`Win64`） |
| Module | `ActorChromaOutline` |
| Module Type | Runtime |
| Loading Phase | Default |
| Blueprint 资产数量 | 0 |
| 面向使用者的 C++ 类数量 | 2 |

本次文档仅对仓库文件进行了静态检查。构建和运行验证需要在目标 Unreal Engine 安装中执行。

## 主要功能

- 5 种内置轮廓颜色：Blue、Green、Red、White 和 Yellow。
- 可以通过 Blueprint 设置、显示、隐藏、锁定和解锁轮廓。
- 可以从初始颜色定时切换到最终颜色。
- 可以取消尚未完成的定时切换。
- 提供轮廓变化和定时切换完成事件。
- 提供可选 Gameplay Group，用于对带轮廓的 Actor 分类。
- 提供关卡 Setup Actor，用于应用内置轮廓后处理材质。
- 可以按需自动启用 Custom Depth with Stencil。
- Outline Component 和 Setup Actor 都不需要逐帧 Tick。

## 包含内容

插件包含：

- `UActorChromaOutlineComponent`：可添加到 Blueprint 的 Runtime Component。
- `AActorChromaOutlineSetupActor`：负责关卡全局后处理环境的 Setup Actor。
- `M_OutlineColored`：轮廓后处理材质。
- `MI_OutlineColored`：默认轮廓材质实例。
- `T_Setup_Icon256X256`：Setup Actor 在编辑器中的图标。

插件不包含 Blueprint 资产。Blueprint 节点由 C++ Component 暴露。

## 从 Fab 安装

1. 使用 Epic Games 账号登录 [Fab](https://www.fab.com/)，打开 Actor Chroma Outline 商品页面。
2. 购买插件；如果商品免费，则将其添加到 **My Library**。
3. 打开 **Epic Games Launcher > Unreal Engine > Library**。
4. 在 **Fab Library** 中找到插件，点击 **Install to Engine**。
5. 选择一个本机已经安装且受插件支持的 Unreal Engine 版本并完成安装。
6. 打开项目；如果需要，请在 **Edit > Plugins** 中启用 **Actor Chroma Outline**。
7. 如果编辑器提示重启，请重启 Unreal Editor。

如果安装过程中出现 `403` 或其他连接错误，请检查网络连接，并确认 Fab 和 Epic Games Launcher 能够正常访问在线服务。

## 快速开始

### 1. 添加 Setup Actor

打开需要使用轮廓的关卡。在 **Place Actors** 面板中搜索：

```text
Actor Chroma Outline Setup
```

在关卡中放置一个实例。其位置不会影响结果，因为内部 Post Process Component 设置为 Unbound。

### 2. 添加 Outline Component

打开需要轮廓功能的 Actor Blueprint。在 **Components** 面板中添加：

```text
Actor Chroma Outline Component
```

编译并保存 Blueprint。

### 3. 设置轮廓颜色

在 Blueprint Event Graph 中获取该组件并调用：

```text
Set Outline Color
```

选择 `Blue`、`Green`、`Red`、`White` 或 `Yellow`。

### 预期结果

Blueprint 运行后，该 Actor 直接拥有的全部有效 Primitive Component 会显示所选轮廓颜色。调用 `Set Outline Color` 并选择 `None`，或者调用 `Hide Outline`，都会关闭轮廓。

## Blueprint API

所有可调用节点都位于 **Chroma Outline** 分类中。

| 节点 | 作用 |
| --- | --- |
| `Get Outline Color` | 返回当前保存的 `EChromaColor`。 |
| `Set Outline Color` | 立即应用新颜色；`None` 表示关闭轮廓。 |
| `Show Outline` | 恢复最近一次可见颜色。 |
| `Hide Outline` | 关闭轮廓，同时保留最近一次可见颜色。 |
| `Start Outline Timer` | 应用 `Initial Color`，等待 `Seconds`，然后应用 `Final Color`。 |
| `Cancel Outline Timer` | 取消 `Start Outline Timer` 创建的计时器，但不改变当前颜色。 |
| `Lock Outline` | 阻止后续颜色变化和定时切换。 |
| `Unlock Outline` | 重新允许轮廓变化。 |

如果 `Start Outline Timer` 的 `Seconds` 为 `0` 或负数，插件会立即应用最终颜色。

### Blueprint 事件

| 事件 | 触发时机 |
| --- | --- |
| `On Outline Changed` | 成功改变轮廓颜色后触发。 |
| `On Outline Duration Finished` | 定时切换成功到达最终颜色后触发。 |
| `Receive Outline Color Updated` | 每次重新应用已保存颜色时调用的 Blueprint Override。 |

## 颜色与 Stencil 值

| `EChromaColor` | 默认 Stencil 值 |
| --- | ---: |
| `None` | 0 |
| `Blue` | 251 |
| `Green` | 252 |
| `Red` | 253 |
| `White` | 254 |
| `Yellow` | 255 |

Component 会把映射值写入所属 Actor 的 Primitive Component。内置后处理材质读取 Custom Stencil 值并绘制对应颜色。

## Gameplay Group

`EChromaGroup` 提供以下可选分类：

```text
None, Team, Enemy, Loot, Interaction, Neutral, Friendly,
Objective, Quest, Boss, NPC
```

`Outline Group` 只是供项目逻辑使用的分类数据。当前插件不会根据 Group 自动改变颜色或行为。

## 定时轮廓示例

使用 `Start Outline Timer` 显示临时颜色：

```text
Initial Color: Yellow
Final Color: None
Seconds: 1.5
```

这会显示黄色轮廓 1.5 秒，然后关闭轮廓。再次启动定时切换会替换上一个尚未完成的计时器。`Cancel Outline Timer` 会停止等待中的最终颜色变化。

## 锁定

调用 `Lock Outline` 后，`Set Outline Color`、`Show Outline`、`Hide Outline` 和 `Start Outline Timer` 都不能改变组件状态。需要先调用 `Unlock Outline`，然后再请求新的变化。

如果定时器运行期间组件被锁定，组件保持锁定时，计时器无法应用最终颜色。

## Setup Actor

每个需要轮廓效果的关卡放置一个 `Actor Chroma Outline Setup` Actor。

它会按以下方式工作：

1. 创建 Unbound Post Process Component。
2. 加载 `MI_OutlineColored` 作为默认轮廓材质。
3. 启用 **Force Custom Depth With Stencil** 时检查 `r.CustomDepth`。
4. 只有当前值不是 `3` 时，才把 `r.CustomDepth` 设置为 `3`。
5. 把所选轮廓材质加入自身 Post Process Component。

Setup 会在 Actor Construction 阶段和 `BeginPlay` 重新应用。Setup Actor 不会给业务 Actor 写入颜色；各业务 Actor 的 Outline Component 负责写入自身 Custom Depth 和 Custom Stencil 状态。

### Force Custom Depth With Stencil

默认启用。

- 启用：Setup Actor 检查 `r.CustomDepth`，并在需要时请求模式 `3`。
- 禁用：插件不会修改该 Console Variable。你需要自行配置 **Custom Depth-Stencil Pass**，确保 Stencil 值可用。

`r.CustomDepth` 是当前 Unreal Editor 或游戏进程使用的引擎 Console Variable，并不是插件保存的关卡级配置。

## C++ 用法

包含 Component Header，然后调用与 Blueprint 相同的 Runtime API：

```cpp
#include "ActorChromaOutlineComponent.h"

if (UActorChromaOutlineComponent* Outline =
        Actor->FindComponentByClass<UActorChromaOutlineComponent>())
{
    Outline->SetOutlineColor(EChromaColor::Yellow);
}
```

定时切换示例：

```cpp
Outline->StartOutlineTimer(
    EChromaColor::Red,
    EChromaColor::None,
    1.0f);
```

## 重要限制

- Component 只更新所属 Actor 直接拥有的有效 Primitive Component，不会递归管理独立的 Child Actor 实例。
- 当前版本提供 5 种固定可见颜色及其默认 Stencil 映射。
- Gameplay Group 只是标签，不会自动选择颜色。
- 当前版本不提供内置网络同步功能。Multiplayer 项目需要通过自己的 Gameplay 代码同步轮廓状态。
- 每个需要后处理效果的关卡都应该存在 Setup Actor。
- 如果项目已经使用 Custom Stencil 值 `251–255`，需要与本插件协调这些数值。
- 其他后处理效果、透明材质、渲染路径或项目自己的 Custom Depth 设置可能影响最终效果。

## 故障排查

### 没有显示轮廓

- 确认当前关卡中存在一个 `Actor Chroma Outline Setup` Actor。
- 确认目标 Actor 包含 `Actor Chroma Outline Component`。
- 确认所选颜色不是 `None`。
- 确认 Actor 至少直接拥有一个有效 Primitive Component。
- 确认 Custom Depth with Stencil 已启用。保持 **Force Custom Depth With Stencil** 启用，或手动配置项目。
- 检查其他系统是否占用了相同 Custom Stencil 值。

### `Show Outline` 没有效果

至少先调用一次 `Set Outline Color` 并设置可见颜色。`Show Outline` 只会恢复最近一次可见颜色；如果从未记录过可见颜色，就没有内容可以恢复。

### 轮廓变化被忽略

- 检查组件是否已经锁定。
- 确认所选颜色存在有效 Stencil 映射。

### 定时切换没有到达最终颜色

- 检查是否调用了 `Cancel Outline Timer`。
- 检查计时结束前组件是否被锁定。

### Fab 安装出现 `403`

检查网络连接，并确认 Fab 和 Epic Games Launcher 能够正常访问在线服务。

## 文档与支持

- 文档与仓库：<https://github.com/givecode/ActorChromaOutline>
- 问题反馈：<https://github.com/givecode/ActorChromaOutline/issues>

提交问题时，请附带 Unreal Engine 版本、操作系统、复现步骤以及对应的 Output Log 信息。

## 版权

Copyright (c) 2026 haozena. All Rights Reserved.
