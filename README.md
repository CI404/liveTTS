# liveTTS · 端侧 AI 角色伴侣

> 一个完全跑在手机上的角色伴侣：Live2D 立绘、本地语音合成、端侧语言模型，
> 默认不联网、不上传、不需要账号。鸿蒙版与安卓版都已跑通「对话 → 语音 → 口型」全链路。
>
> 本仓库是**总览**，只放跨项目说明与索引。可执行代码、构建产物分别在各子仓库。

## 仓库之间的关系

```text
                      ┌──────────────────────────────────────────┐
                      │  liveTTS          ← 你在这里              │
                      │  总览：项目说明 / 仓库索引 / 路线         │
                      └───────────────┬──────────────────────────┘
                                      │
            ┌─────────────────────────┼──────────────────────────┐
            ▼                         ▼                          ▼
 ┌──────────────────────┐  ┌──────────────────────┐  ┌──────────────────────┐
 │ liveTTS-harmony      │  │ liveTTS-android      │  │ liveTTS-cardstudio   │
 │ 鸿蒙版（已开源）     │  │ 安卓版（已发布）     │  │ 角色卡打包工具       │
 │                      │  │                      │  │ ✅ 已发布 v2.3.0     │
 │ ArkTS + NAPI(C++)    │  │ Kotlin + Compose     │  │ Windows 桌面程序     │
 │ MindSpore Lite 语音  │  │ ONNX Runtime 语音    │  │ 把素材打成 .lcard    │
 │ llama.cpp 端侧 LLM   │  │ llama.cpp 端侧 LLM   │  │ 101 条校验           │
 └──────────────────────┘  └──────────────────────┘  └──────────────────────┘
            │                         │                          │
            └─────────────┬───────────┘                          │
                          ▼                                      ▼
         ┌──────────────────────────────────┐      ┌──────────────────────────────────┐
         │ 角色卡 .lcard（zip + manifest）  │◄─────│ 素材：Live2D 模型 / VITS 语音包  │
         │ 外观、语音、人格、台词           │      │ 人格文本 / 台词表                │
         └──────────────────────────────────┘      └──────────────────────────────────┘
```

三个子仓库（点击进入）：

| 仓库 | 状态 | 说明 |
|---|---|---|
| [**liveTTS-android**](https://github.com/CI404/liveTTS-android) | 已发布 3.0.0（与鸿蒙 V3.0.0 对齐：空间/专注/相册/小组件、云端配置加密、多引擎渲染、卡内语音、记忆/日期容错） | 安卓端，Kotlin + Compose。鸿蒙风格新 UI（角色页顶栏/分页设置/角色库/模型馆）、多引擎渲染（Live2D / PMX / glTF / GLB / Spine，鸿蒙自研引擎）、卡内 MindSpore `.ms` 语音 + 回退内置 ONNX、端侧 LLM、本地语音、角色卡 v3、每角色本地长期记忆与主动问候、可选云端对话。[下载 APK](https://github.com/CI404/liveTTS-android/releases/tag/v3.0.0) |
| [**liveTTS-cardstudio**](https://github.com/CI404/liveTTS-cardstudio) | 已发布 v2.3.0 | 角色卡打包工具（Windows）：五步向导（v3 + 语言校验 + 界面简化美化）+ `.pth`→`.ms` 转换 + v3 卡（PMX 烘焙 / Live2D 匹配）。[下载](https://github.com/CI404/liveTTS-cardstudio/releases/tag/v2.3.0) |
| [**liveTTS-harmony**](https://github.com/CI404/liveTTS-harmony) | 已开源 3.1.0 源码并发布 unsigned HAP Release（RC3） | 鸿蒙端（ArkTS + NAPI/C++）：本地 LLM + VITS 语音 + 自研 Live2D/PMX 引擎 + `.lcard` v3 角色卡；3.1.0 统一角色智能与联网、气泡拖动、工具直出与 PMX 默认姿态。上架版（纯本地）与 GitHub 版（可选联网）同包名。[源码](https://github.com/CI404/liveTTS-harmony) · [Releases v3.1.0](https://github.com/CI404/liveTTS-harmony/releases/tag/v3.1.0)（unsigned HAP 自签后侧载） |

> 鸿蒙版 GitHub Release 的 unsigned HAP 为 `cloud` 形态（可联网），构建产物内置了 Live2D Cubism Core；[liveTTS-harmony](https://github.com/CI404/liveTTS-harmony) 源码仓库不含 Core、证书、密码、模型权重或角色卡。
>
> 鸿蒙端当前源码为 **3.1.0 / 3010000（RC3）**，已发布 GitHub Release（[v3.1.0](https://github.com/CI404/liveTTS-harmony/releases/tag/v3.1.0)）：cloud 形态 unsigned HAP（调试构建，需自签后侧载）及校验/许可文件，下载时以 Release 页面版本与校验值为准；安卓端当前发布 **3.0.0**，对齐的是鸿蒙 V3.0.0 基线，3.1.0 的统一角色智能/联网等增量尚未合入 Android，后续单独更新。

角色卡是这条线上的公共格式：手机端负责读，打包工具负责写。
所以打包工具单独成一个仓库 —— 它跟两套端上实现都不共享代码，只共享 `.lcard` 这一个约定。

### 打包工具为什么单独成仓库

社区里的 VITS 模型都是 PyTorch 的 `.pth`，而卡里要用 MindSpore Lite 的 `.ms`，中间这道转换原来没有工具。
现在 `converter/` 一条命令就能转完 —— 151 MB 的模型约 37 秒，产出的模型文件与端上正在用的逐字节一致。

2.0.0 起也支持 v3 卡：外观可以用 PMX 等 3D 模型，Live2D 模型由用户单独导入，卡片只记匹配线索，两边用 `bindings.json` 绑定。

## 设计上想清楚的几件事

**为什么要端侧。** 角色陪伴类应用如果依赖云端，就没法上架（要备案）、也没法离线、
延迟还高。把语音和语言模型都放到手机上，代价是模型小、速度慢，换来的是随时可用和隐私。

**为什么是「角色卡」而不是内置角色。** 角色素材的版权归属各不相同，内置进包里不合适。
做成外部文件，用户自己导入自己有的素材，程序本身不带任何角色。

**为什么打包工具要先做。** 手写 `manifest.json` 再压 zip 几乎一定会错，而且错法都很隐蔽 ——
最常见的一个是台词表放错位置，压缩包能通过校验，导进手机也显示成功，但台词永远是空的。
与其在手机上调这个，不如先在电脑上把检查做足。

## 不在仓库里的东西

- **模型权重**：端侧语言模型有 1~2.4 GB，语音模型近百 MB，都不进仓库
- **角色素材**：Live2D 模型、立绘贴图、音色模型分别有自己的许可，**各仓库源码里一份都不放**。
  仅安卓端的「完整版 APK」为了让人装完就能看到效果，打包了随包体验用的角色素材 —— 那部分版权归原作者，不适用代码许可
- **构建产物**：不进仓库。安卓端、鸿蒙端与打包工具的成品都走各自的 Releases

## 许可

安卓端与鸿蒙端均已采用 **Apache-2.0**（[liveTTS-android/LICENSE](https://github.com/CI404/liveTTS-android/blob/main/LICENSE)、[liveTTS-harmony/LICENSE](https://github.com/CI404/liveTTS-harmony/blob/main/LICENSE)）；角色卡打包工具 CardStudio 采用 GPL-3.0（见 [liveTTS-cardstudio](https://github.com/CI404/liveTTS-cardstudio)）。
