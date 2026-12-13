---
title: "SkyKit 使用文档：把全景图做成 OptiFine 自定义天空"
published: 2026-12-14
description: "SkyKit 是 Windows 上一体化的 OptiFine 自定义天空工作台：拖入全景图自动识别、球面反投影成六面、3D 实时预览、一键导出资源包。本文覆盖安装、界面、图片类型、六面布局与 CTS 导出、pack_format、命令行、二次开发与常见问题。"
image: ""
tags:
  - Minecraft
  - OptiFine
  - 材质包
  - Tauri
  - 桌面工具
category: 软件工具
draft: false
lang: zh_CN
slug: skykit-guide
---

SkyKit 是作者 GrushTom 开源的 Windows 桌面工具，把「一张全景图」和「一份能进游戏的自定义天空资源包」之间的所有步骤收进同一条流水线：拖入图片 → 自动识别 → 六面转换 → 3D 实时预览 → 一键生成可用的资源包 ZIP。

本文是它的使用文档兼基本介绍：先讲清它解决什么问题、怎么装、界面怎么用，再交代六面布局、`pack_format`、命令行与二次开发的细节。全部图片处理都在本机完成，不上传、不联网、不依赖任何在线服务。

## SkyKit 是什么

OptiFine 的自定义天空（Custom Sky）要求一张 **3 列 × 2 行**的六面贴图 `sky0.png`，外加一份 `sky0.properties`。手工拼这张图很折磨：全景图要按球面反投影、六个面各自朝向不同、接缝错一点进游戏就是一条明显的缝。

SkyKit 把这件事拆成一条固定流水线，每一步都有对应的界面反馈：

1. **导入**：拖进 PNG / JPG / WebP，按宽高比自动识别是 2:1 全景图、3:2 立方体贴图还是普通图片。
2. **调整**：比例不对时弹出「图片调整」，框选或缩放，结果另存不改原图。
3. **转换**：等距柱状全景按球面正确反投影到六面 Cubemap，单面分辨率可选 256 / 512 / 1024 / 2048。
4. **预览**：Three.js 用**转换后的真实六面贴图**渲染 3D 天空，能转视角、能自转；另有 2D 总图与接缝诊断。
5. **导出**：写入 `pack.mcmeta`、`sky0.png`、`sky0.properties`，按目标版本写 `pack_format`，打成 ZIP。

技术栈是四层：

| 层 | 技术 | 职责 |
| --- | --- | --- |
| 外壳 | Tauri 2（Rust） | 无边框窗口、进程管理、文件对话框、打包 |
| 界面 | React + TypeScript + Vite + Tailwind CSS | 卡片式工作台、拖拽编排、主题与强调色 |
| 图像核心 | Python（Pillow / NumPy）Sidecar | 类型识别、球面投影、布局转换、资源包构建 |
| 预览 | Three.js | 六面贴图实时渲染 |

> [!NOTE] 名字的来历
> 0.5.1 及更早版本叫 `mcSky Overlay Maker`，是 PySide6 写的。0.5.2 起产品名统一为 **SkyKit**，0.5.3 起安装标识为 `com.grushtom.skykit`。旧版 PySide6 入口仍保留在仓库 `src/` 里，但不再作为发布形态。

## 演示与获取

下面这段视频演示了从拖入图片到生成资源包的完整流程。如果嵌入播放器无法加载，可以直接访问 [B 站原视频](https://www.bilibili.com/video/BV1i3CizXEEq/)。

<iframe width="100%" height="520" src="https://player.bilibili.com/player.html?bvid=BV1i3CizXEEq&p=1&autoplay=0" title="SkyKit 演示视频" frameborder="0" allowfullscreen loading="lazy"></iframe>

仓库里另附一段 72 秒、1600×900 的演示片（`docs/demo/skykit-demo.mp4`），画面全部截取自真实运行的 SkyKit，没有手绘 UI。

::github{repo="GrushTom/mcSkyOverlayMaker"}

## 安装与系统要求

从 [Releases](https://github.com/GrushTom/mcSkyOverlayMaker/releases) 下载 `SkyKit_<版本>_x64-setup.exe`，双击安装（按用户安装，无需管理员权限），默认目录 `%LOCALAPPDATA%\SkyKit`，然后从开始菜单启动「SkyKit」。

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Windows 10 / 11 64 位 |
| 运行时 | Microsoft Edge WebView2 Runtime（Windows 10/11 通常自带） |
| 显卡 | 支持 WebGL 的显卡与较新驱动；不可用时 3D 预览降级为 2D 视图 |
| 磁盘 | 安装后约 70 MB（主程序约 3.8 MB + Python 图像核心约 60.5 MB） |

**卸载**：设置 → 应用 → 「SkyKit」→ 卸载。用户数据目录 `%LOCALAPPDATA%\com.grushtom.skykit` 不会被删除。

> [!WARNING] 从旧版升级要先卸载
> 0.5.3 的安装标识是 `com.grushtom.skykit`，与旧版 `mcSky Overlay Maker`（`com.grushtom.mcskyoverlaymaker`）是两个不同的应用。系统不会覆盖升级，也不会迁移旧版设置，请先手动卸载旧版。

## 界面一览

![SkyKit 主界面：浅色主题下的卡片式工作台](https://img.grushtom.com/file/firefly/skykit-guide/1797183762704_skykit-workspace.png)

界面不是传统的「左边表单、右边预览」，而是一个**卡片式工作台**：

- **无边框外壳**：自绘标题栏承担拖动、品牌、项目链接与最小化 / 最大化 / 关闭三键，不依赖系统标题栏。
- **卡片可编排**：导入与图片、图片设置、天空参数、接缝诊断、资源包配置、导出共六张卡片，都能折叠、在栏内换位、跨栏迁移，也能 `↗` 浮出为可拖动、可缩放的独立浮窗。
- **双主题 + 自定义强调色**：深色 / 浅色 / 跟随系统，强调色支持色板与 Hex 直输，按钮、开关、聚焦描边、拖拽落点同步换色。
- **新手引导**：首次打开会逐块高亮讲解标题栏、工具栏、各卡片、预览区与状态栏，`Esc` 可立即结束；之后点工具栏 `?` 随时重播。

[grid]
![卡片可浮出为独立面板](https://img.grushtom.com/file/firefly/skykit-guide/1797183816050_skykit-cards.png)
![卡片可在栏内拖拽换位](https://img.grushtom.com/file/firefly/skykit-guide/1797183825049_skykit-drag.png)
[/grid]

![深色与浅色主题、以及自定义强调色](https://img.grushtom.com/file/firefly/skykit-guide/1797183820622_skykit-theme.png)

## 快速上手

1. **导入图片**：把图片拖进窗口任意位置，或点工具栏「导入图片」；也可以点「随机出图」先随机取一张，满意后再点「就这张」。
2. **确认类型**：识别结果写入「图片设置」卡片的「图片类型」；比例不符时会自动打开「图片调整」让你框选或缩放。
3. **调参数**：「图片设置」选单面分辨率；「天空参数」按需调整混合模式与昼夜淡入淡出——保持默认也能出可用的包。
4. **看效果**：中间预览切到「3D 实时预览」拖动查看；用「2D 贴图」和「接缝诊断」核对六面朝向。
5. **填元数据**：「资源包配置」填包名、目标 MC 版本、输出目录，勾选是否仅保留 ZIP。
6. **生成**：点工具栏「生成材质包」，等待阶段进度结束；成功后会给出产物路径，可直接打开所在文件夹。
7. **进游戏**：把 ZIP 放进 `.minecraft/resourcepacks`，在「选项 → 资源包」启用并置顶，并确认「视频设置 → 质量 → 自定义天空」已开启。

导出前想省事，可以先只用「导出天空 PNG」看一眼总图效果，确认朝向正确再打 ZIP。

## 图片类型说明

### 2:1 等距柱状全景图

- 宽高比约 2:1，水平覆盖 360°、垂直覆盖 180°；图像顶部一行对应天顶，底部一行对应天底。
- 转换时按球面经纬度反投影到六面 Cubemap，而不是简单裁剪成六格。这是 SkyKit 与「用画图软件硬切」最本质的区别。

### 3:2 立方体贴图

- 宽高比约 3:2，按 3 列 × 2 行排布，每格一个正方形面。
- 这里的「立方体贴图」指**通用天空盒拼图**，六格默认解读为：

```text
+----------+----------+----------+
|  bottom  |   top    |  south   |
+----------+----------+----------+
|   west   |  north   |   east   |
+----------+----------+----------+
```

- 各格朝向不一定相同，工具会逐格旋转成 OptiFine 需要的方向后再拼成 `sky0.png`。

### 普通图片（3×2 六等分）

- 非 2:1、非 3:2 的图片按 3 列 × 2 行六等分，六格按 **1-6（左上→右下）** 对应 OptiFine 的 底面 / 顶面 / 东面 / 南面 / 西面 / 北面。
- 如果图片本身就是做好的 OptiFine `sky0.png`，请选「普通图片（3×2 六等分）」，工具按格序直接使用、不再旋转。

> [!CAUTION] 普通图片不等于完整天空
> 普通图片**不会**被假定为 360° 全景。如果它并不是六面拼接图，转换结果会明显异常——那种情况下请换真正的全景图或立方体贴图，而不是继续调参数。

## 图片调整

工具栏「调整图片」打开对话框（也可从「导入与图片」卡片进入）：

- **原尺寸查看 / 适应窗口**：1 图像像素 = 1 屏幕逻辑像素，可滚动看细节，也能一键适应窗口。
- **锁定比例框选**：按当前图片类型的比例锁定（2:1 或 3:2）；框内拖动移动，拖四角缩放，空白处拉出新框。
- **最大居中框选 / 一键裁剪**：按类型建议尺寸输出（2:1 → `4×单面` 宽 × `2×单面` 高；3:2 → `3×单面` × `2×单面`），选区小于目标尺寸时不强行放大。
- **一键缩放**：整图非等比拉伸到正确比例，适合本来就该被拉伸的贴图。
- **应用 / 恢复原图**：结果写入应用工作目录的 `adjusted/` 子目录后重新导入，**不会覆盖原始文件**。

## 六面布局与 CTS 导出

OptiFine 的 `sky0.png` 是 3 列 × 2 行大图，每格为总图宽度的 1/3、高度的 1/2，顺序固定：

```text
+----------+----------+----------+
|  bottom  |   top    |   east   |
+----------+----------+----------+
|  south   |   west   |  north   |
+----------+----------+----------+
```

| 位置 | 面 | 说明 |
| --- | --- | --- |
| 第一行第一格 | bottom | 底面（向下看） |
| 第一行第二格 | top | 顶面（正上方） |
| 第一行第三格 | east | 东面 |
| 第二行第一格 | south | 南面 |
| 第二行第二格 | west | 西面 |
| 第二行第三格 | north | 北面 |

这个顺序由 OptiFine 实际渲染布局推导，布局转换、接缝检查与导出共用同一份定义，并有测试校验。

### 按 CubeTheSphere（CTS）方位导出

CTS 用 bottom / top / back / left / front / right 命名，拼接位置与 `sky0.png` 完全一致：

```text
+----------+----------+----------+
|  bottom  |   top    |   back   |
+----------+----------+----------+
|   left   |  front   |  right   |
+----------+----------+----------+
```

| CTS 方位名 | 中文 | 工具内部面 | 世界方向 |
| --- | --- | --- | --- |
| bottom | 底面 | bottom | 向下（-Y） |
| top | 顶面 | top | 向上（+Y） |
| back | 后面 | east | 东（+X） |
| left | 左面 | south | 南（+Z） |
| front | 前面 | west | 西（-X） |
| right | 右面 | north | 北（-Z） |

同名面无需旋转或镜像即可直接放入对应格子。在「导出」卡片点击「CTS 六面图」区块的导出按钮，六面图写入 `输出目录\cts\{源文件名}_{方位名}.png`（例如 `cloud1_bottom.png` … `cloud1_right.png`），可在结果列表中逐个定位。该操作只额外产出六张图，不改动资源包结构。

### 坐标系与方向

Minecraft 使用右手坐标系：**+X 向东、+Z 向南、+Y 向上**，OptiFine 自定义天空的「正面」对应**南面**。全景图宽度映射 360° 经度、高度映射 180° 纬度。

于是常见的两类朝向错误很好定位：预览整体转了 90° / 180°，通常是全景图中心经线没有对准南方，或图片被水平翻转；上下颠倒则说明天顶 / 天底弄反了，垂直翻转后重新导入即可。

## 天空参数与 pack_format

「天空参数」卡片可折叠，折叠只隐藏控件、不影响已填写的值。导出的 `sky0.properties` 字段：

| 字段 | 含义 |
| --- | --- |
| `source` | 天空贴图相对路径，例如 `./sky0.png` |
| `blend` | 与相邻天空层 / 原版天空的混合方式（`add` 为叠加，推荐） |
| `rotate` | 是否随太阳旋转 |
| `speed` | 旋转速度（0 表示静止） |
| `startFadeIn` / `endFadeIn` | 淡入起止时间（四段时间合计必须为 24 小时，否则天空不显示） |
| `startFadeOut` / `endFadeOut` | 淡出起止时间 |

`pack.mcmeta` 的 `pack_format` 由目标版本决定，工具自动写入：

| Minecraft 版本 | pack_format |
| --- | --- |
| 1.8.9（旧版布局） | 1 |
| 1.14 – 1.14.4 | 4 |
| 1.16.2 – 1.16.5 | 6 |
| 1.18 – 1.18.2 | 8 |
| 1.19 – 1.19.2 | 9 |
| 1.20 – 1.20.1 | 15 |
| 1.20.5 – 1.20.6 | 32 |
| 1.21 – 1.21.1 | 34 |
| 1.21.4 | 46 |
| 1.21.5 | 55 |
| 1.21.6 | 63 |
| 1.21.7 – 1.21.8 | 64 |
| 1.21.9 – 1.21.10 | 69 |
| 1.21.11 | 75 |
| 26.1 – 26.1.2 | 84 |
| 26.2 | 88 |
| 26.3 | 97.1 |

> [!IMPORTANT] 两处格式变化
> **1.21.9 起**（25w31a）资源包格式升级为「主版本.次版本」，`pack.mcmeta` 改用 `min_format` / `max_format`，例如 26.3 写 `"min_format": [97, 1]`，不再写 `pack_format`。**1.8.9** 则相反：OptiFine 只读 `assets/minecraft/mcpatcher/sky/world0/sky1.png` / `sky1.properties`（编号从 1 开始），因此选择 1.8.9 时工具自动切换目录、文件名与 `pack_format=1`。两种写法都由 SkyKit 按版本自动选择，不需要手动改。

更高版本还会继续上调，部分新版本暂时没有可用的 OptiFine，请以游戏提示为准。

## 资源包安装

1. 用 SkyKit 生成并导出资源包 ZIP。
2. 确认安装了 **OptiFine**——Custom Sky 是 OptiFine 的功能，原版 Minecraft 不读取 `assets/minecraft/optifine/sky/`。
3. 把 ZIP 放进 `%appdata%\.minecraft\resourcepacks`，或在游戏内「资源包 → 打开资源包文件夹」。
4. 在「选项 → 资源包」启用并置顶，避免被其他天空包覆盖。
5. 确认「选项 → 视频设置 → 质量 → 自定义天空」是开启状态。
6. `pack_format` 与游戏版本需对应，不一致时游戏会提示资源包过旧或过新。

现代版本（OptiFine 1.9+）的产物结构：

```text
MySkyPack/
├─ pack.mcmeta
└─ assets/minecraft/optifine/sky/world0/
   ├─ sky0.png
   └─ sky0.properties
```

选择 Minecraft 1.8.9 时结构变为：

```text
MySkyPack/
├─ pack.mcmeta                 # pack_format = 1
└─ assets/minecraft/mcpatcher/sky/world0/
   ├─ sky1.png
   └─ sky1.properties          # source=./sky1.png
```

## 命令行与 Python Core

图像算法住在无 Qt 依赖的 `python-backend/`，桌面端只是它的一个界面。所以完全可以用命令行脚本化调用、或在排查问题时绕开界面：

```powershell
$env:PYTHONPATH = "python-backend/src"

python -m sky_backend health
python -m sky_backend inspect     -i "D:\some\pano.png"
python -m sky_backend convert     -i "D:\some\pano.png" -o out\convert --face-size 1024
python -m sky_backend plan        -i "D:\some\pano.png" -o out\packs --face-size 1024
python -m sky_backend build       -i "D:\some\pano.png" -o out\packs --pack-name MySkyPack
python -m sky_backend build       -i "D:\some\pano.png" -o out\packs --mc-version 1.8.9
python -m sky_backend export-cts  -i "D:\some\pano.png" -o out\cts --source-stem cloud1
python -m sky_backend adjust      -i "D:\some\pano.png" -o out\crop.png --mode crop --box 0,0,1024,512
```

约定很固定，适合被别的脚本调用：**stdout 只输出单行 JSON**（`{"ok":true,"result":...}` 或 `{"ok":false,"error":{"code":...}}`），进度与日志写 stderr，业务错误退出码 2。`python -m sky_backend --help` 可查全部参数。

## 项目结构与技术架构

```text
mcSkyPack/
├─ apps/desktop/          # SkyKit 桌面端（React + src-tauri 的 Tauri 2 外壳）
├─ python-backend/        # 无 Qt 的 Python Core（算法 + JSON Lines 协议 + CLI）
├─ src/                   # 旧版 PySide6 入口（保留，不发布）
├─ tests/                 # pytest
├─ docs/                  # UI 规范与开发说明
├─ reports/refactor/      # 迁移与发布报告
└─ tasks/refactor/        # 迁移任务清单与验收记录
```

几条值得先知道的架构约定：

- **进程模型**：首次请求时才懒启动一个长驻 Sidecar（开发模式 `python -u -m sky_backend serve`，打包后是安装目录里的 `resources/backend/sky-backend.exe`），握手成功才显示「转换引擎 已连接」。查找顺序为 `MCSKY_BACKEND_EXE` → 安装目录 `resources/backend/` → 开发仓库 `.venv`；`MCSKY_*` 前缀是历史兼容名，改名会静默打断降级路径，所以保留。
- **前端只走 Tauri 命令与事件**：`health`、`backend_status`、`backend_start`、`backend_restart`、`backend_stop`、`backend_request(method, params?, timeoutMs?)`、`cancel_task(taskId)`；事件通道是 `backend://status`、`backend://event`、`backend://log`、`backend://malformed`。
- **关闭语义**：关窗先发协议 `shutdown` 并等待退出，超时才强制结束，不留孤儿进程；后端异常退出会进入 `crashed` 状态，可「重启后端」恢复。
- **安全配置**：`capabilities/default.json` 只授予 `core:default` 与 `dialog:default`；`asset:` 协议仅允许应用数据目录，导入的本地图片逐个授权；`tauri.conf.json` 里 CSP 的 `img-src` 必须保留 `http://asset.localhost`，否则安装版图片会全部不显示。
- **3D 渲染契约**：六面顺序 `bottom / top / east / south / west / north`、纹理不翻转（`flipY=false`）、sRGB 输出。这几项影响游戏内朝向，不是可自由调整的视觉细节。
- **持久化**：卡片布局在 `localStorage["skykit-dock-layout-v1"]`，强调色 `skykit-accent`，主题 `mcsky-theme`，工作区设置 `mcsky-workspace`。后两个是历史键名，改名会丢用户设置。

界面还有一份**硬性规范**，动 UI 之前必须先读：`docs/SKYKIT_UI_SPEC.md.md` 是红线（品牌、无边框三键、卡片规范、密度、四态反馈、验收自检），`docs/ALL_UI_SPEC.md.md` 是实现细则（Token 表、组件尺寸、可访问性阈值、拖拽细节）。冲突时以红线文件为准。

## 开发与打包发布

前置工具链：Node.js ≥ 20.19 与 pnpm 10（仓库是 pnpm workspace，`packageManager` 已锁版本）、Rust stable（MSVC toolchain）+ Visual Studio Build Tools、Python 3.11+（开发环境为 3.12）、WebView2 Runtime。

```powershell
pnpm install                                    # 安装前端依赖
pnpm dev                                        # 只启动 Vite（浏览器预览，无 Tauri 命令）
pnpm --filter @skykit/desktop tauri dev         # 启动桌面开发窗口
pnpm --filter @skykit/desktop typecheck         # tsc --noEmit
pnpm --filter @skykit/desktop lint              # ESLint
pnpm --filter @skykit/desktop test:unit         # Vitest（8 个文件 / 55 用例）
pnpm --filter @skykit/desktop test:e2e          # Playwright（系统 Edge，6 用例）
cargo test --manifest-path apps/desktop/src-tauri/Cargo.toml
.venv\Scripts\python.exe -m pytest -q           # 全部 Python 测试（149 用例）
.venv\Scripts\python.exe -m pytest python-backend/tests -q
```

测试用程序自动生成的图片（纯色、唯一像素色块），不依赖用户素材，覆盖类型识别、球面投影、六面方向、OptiFine 布局、`pack.mcmeta` / `sky0.properties`、ZIP 路径、1.8.9 旧布局、图片调整、黄金输出哈希、Unicode 与含空格路径、超大图拒绝、后端崩溃检测、WebGL 上下文丢失等。

打包是两步，**顺序不能反**：

```powershell
# 1. 打包 Python Sidecar（onedir）
.venv\Scripts\python.exe -m PyInstaller --noconfirm --distpath python-backend\dist `
  --workpath python-backend\build python-backend\sky-backend.spec
# 2. 构建安装包（beforeBuildCommand 会自动 sync-sidecar，把产物整目录复制进 src-tauri\resources\backend）
pnpm --filter @skykit/desktop build:installer
```

最终用户不需要装 Python / Node / Qt。产物在 `apps/desktop/src-tauri/target/release/bundle/nsis/SkyKit_<版本>_x64-setup.exe`，主程序为 `skykit-desktop.exe`。sidecar 缺失时 `sync:sidecar` 会直接报错退出，避免打出「前端新、sidecar 旧」的安装包——0.5.5 首版就踩过这个坑（`random_image_fetch` 变成「未知方法」）。

发布流程：改版本号（`tauri.conf.json`、`apps/desktop/package.json`、根 `package.json`、`src-tauri/Cargo.toml`）→ 构建 → 跑测试 → 写 `reports/refactor/release-notes-<版本>.md` → 打 tag → GitHub Release 附安装包。

## 已知限制

- 安装包**未签名**，首次运行可能出现 SmartScreen 提示；也没有自动更新，升级要重新装新版。
- 3D 预览依赖可用的 WebGL，远程桌面和部分虚拟机只能用 2D 视图。
- 0.5.3 的 Playwright E2E 未实跑，「真实安装 → 启动 → 卸载」的回归未覆盖（详见 `reports/refactor/task-09-report.md`）。
- 旧版 PySide6 入口（`src/`）保留但不再维护，不随发布更新。

## 常见问题

**3D 预览黑屏 / 白屏？** 先更新显卡驱动；远程桌面、部分虚拟机和无 GPU 环境可能没有可用 WebGL。确认 WebView2 Runtime 正常后，若仍无法解决就用「2D 贴图」与「导出天空 PNG」核对结果——3D 预览与转换逻辑相互独立，预览挂了不代表产物有问题。

**图片方向不对、上下颠倒或整体转了 90°？** 回忆一下坐标系：+X 东、+Z 南、+Y 上，正面是南面。全景图宽度对应 360° 经度、顶部对应天顶，中心经线不是南方就会偏转；上下颠倒通常是天顶 / 天底相反，垂直翻转后重新导入。六面图则请核对「六面布局」里的格子顺序。

**导入后被识别成「普通图片」？** 识别依据是宽高比，只有接近 2:1 或 3:2 才会自动判定；裁切过、带黑边、比例异常的图片都按普通图片处理。这是刻意设计——普通图片不能假定为完整 360° 天空。请在「图片设置」里手动选类型后再转换。

**生成的 ZIP 进游戏不生效？** 依次确认：装了 OptiFine，「视频设置 → 质量 → 自定义天空」已开启，资源包已启用并置顶，游戏版本与 `pack_format` 对应，以及 ZIP 顶层直接是 `pack.mcmeta` 与 `assets/`（没有多套一层同名文件夹）。

**生成时卡顿或提示内存不足？** 2048 单面会生成 6144×4096 的天空总图，内存与耗时都会明显上升。建议先用 1024 调效果，确认后再高分辨率导出。

**构建时报 `SyntaxError: Unexpected token '﻿'`？** 某个 JSON 配置被写入了 UTF-8 BOM（常见于用 PowerShell 回写 `package.json` / `tauri.conf.json`）。用无 BOM 的 UTF-8 重写该文件即可，Node 侧工具链不接受 BOM。

## 许可与致谢

SkyKit 以 **MIT License** 开源，源码与 Releases 都在 [GrushTom/mcSkyOverlayMaker](https://github.com/GrushTom/mcSkyOverlayMaker)。Minecraft 是 Mojang Studios 的商标，本项目与 Mojang / OptiFine 官方无隶属关系。

技术上的致谢：Tauri、React、Vite、Tailwind CSS 提供外壳与界面基础；Three.js 负责 3D 预览；OptiFine 是 Custom Sky 规范与实现的参考来源；Pillow 与 NumPy 承担图像解码、重采样与投影计算。演示片中的天空全景照片来自 Thennicke（Wikimedia Commons，CC BY-SA 4.0），用作测试输入图。
