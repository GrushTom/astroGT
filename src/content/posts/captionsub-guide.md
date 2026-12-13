---
title: "CaptionSub 使用文档：给 OBS 直播加实时双语字幕"
published: 2026-12-14
description: "CaptionSub 是 Windows 上的实时双语字幕工具：采集麦克风或系统声音，本地或云端语音识别、语言筛选、翻译，再以透明叠加层输出到 OBS 浏览器源。本文覆盖安装、五步接入 OBS、识别与翻译后端选型、字幕样式预设、配置目录与常见问题。"
image: ""
tags:
  - OBS
  - 直播
  - 语音识别
  - 字幕
  - 翻译
  - Electron
category: 软件工具
draft: false
lang: zh_CN
slug: captionsub-guide
---

CaptionSub 是作者 GrushTom 的桌面端实时字幕工具：把「麦克风或系统声音」变成「OBS 里一行干净的双语字幕」。它基于 livesub 桌面端，并把 CaptionDuo 的字幕样式与透明 OBS 输出移植了过来——既能实时识别，也能翻译，还能把字体、描边、气泡、插画面板全部调成你想要的样子。

和「录完再上字幕」的工具不同，CaptionSub 面向的是**边播边出字幕**：说完一句话，字幕几乎同时出现在直播画面上，且不需要窗口捕获、不需要色度抠像。

## CaptionSub 是什么

一条实时字幕流水线，每一环都可以换：

1. **采集**：麦克风，或系统声音（桌面内录）。
2. **识别**：本地 Qwen3-ASR（0.6B / 1.7B）、本地 Voxtral，或云端的 Qwen ASR / OpenAI Realtime / Gemini Live。
3. **语言筛选**：只让勾选的语言通过，滤掉音乐、旁白与无关语种，避免误翻译。
4. **翻译**：本地 Bergamot（Firefox 的翻译引擎）离线翻译，或 Gemini / Claude / DeepSeek 云翻译，也可以直接关闭翻译只看原文。
5. **输出**：主窗口、置顶弹窗，以及一个给 OBS 浏览器源用的透明叠加层。

技术上是 Electron 外壳 + TypeScript 服务端（Node） + 静态前端。服务端始终只监听 `127.0.0.1`，API 与 `/ws` 需要一个每次启动重新生成的令牌，该令牌只交给应用自己的窗口；OBS 叠加层用的是另一套**只读**令牌，只能读字幕，不能控制识别、下载模型或读取 API 设置。

![CaptionSub 主界面](https://img.grushtom.com/file/firefly/captionsub-guide/1797183830946_captionsub-main.png)

它最适合这几类场景：

- 直播/录屏时同时给中文观众和外语观众看字幕；
- 语音内容里混着多种语言，希望只字幕其中一种；
- 需要把字幕直接进 OBS 画面，却又不想多开一个捕获窗口。

## 安装与首次启动

Windows x64 安装包：`release/CaptionSub-Setup-0.5.6.exe`。也可以保留整个 `release/win-unpacked` 文件夹直接运行 `CaptionSub.exe`（免安装，但文件夹不能拆散）。当前版本 `0.5.6`。

启动后先做一件事：在「设置 → 后端」把语音识别后端选成 **Qwen（小，本地）**，也就是 **Qwen3-ASR 0.6B**。它复用 livesub 的共享模型缓存，不需要重复下载；Windows 上默认模型目录是：

```text
%LOCALAPPDATA%\livesub\models\qwen3-asr-0.6b-q8
```

桌面端的设置存放在 `%APPDATA%/captionsub-desktop`。其中 `desktop.json` 记录端口，`captionsub-overlay.json` 保存字幕样式与只读输出令牌。

> [!NOTE] 想用别的模型目录
> 在桌面「设置 → 打开设置文件夹」里的 `.env` 加一行 `QWEN_ASR_MODEL_DIR_SMALL=完整模型目录`，然后重启服务。本机默认缓存已经能直接识别，通常不必复制模型。

## 五步接入 OBS

这是最短的可用路径，照做即可出画面：

1. **选声音源**：选择麦克风或系统声音，点「开始」。系统声音走的是 loopback 采集，不需要额外装虚拟声卡。
2. **选语言**：在「设置 → 会话」勾选希望生成字幕的语言。监看区和弹出窗口会实时显示识别草稿，**只有通过语言检查的片段**才会被翻译并进入字幕历史。全部不勾选时沿用「源语言」设置（默认自动检测）。只想看原文，把翻译后端设为「无翻译」。
3. **调样式**：「设置 → 字幕样式 / OBS」里选经典模式或气泡模式，挑一个预设，再按需改字体、字号、颜色、描边、背景、行序、位置、宽度、行数、历史句数和隐藏延迟，也可以写自定义 CSS。改完自动保存，同时应用于主窗口、置顶弹窗和 OBS。
4. **复制地址**：点「复制 OBS 地址」，在 OBS 添加「浏览器」来源，把地址粘到 URL，宽度设 1920、高度设 1080。背景是透明的，不需要窗口捕获或色度抠像。
5. **保持运行**：关闭再重新打开浏览器源会同步当前字幕，断线会自动重连。停止识别或清空会清除 OBS 字幕；多个识别会话同时运行时，OBS 跟随最后开始的那一个。

> [!TIP] 语言筛选的两种输出策略
> 「OBS 语言筛选输出」有两档：默认**仅显示通过语言筛选的字幕**，句子通过检查后才出现；另一档**在语言确认前就实时显示**，识别到文字立刻上屏，判定不通过再撤回。前者的画面更干净，后者更「跟嘴」，按直播风格选。

## 语音识别后端怎么选

「设置 → 后端」里的候选取决于你已经装了什么、配了哪些密钥：

| 后端 | 类型 | 需要准备 | 适合 |
| --- | --- | --- | --- |
| Qwen（小，本地） | qwen3-asr 0.6B | 模型缓存（默认已就绪） | 大多数人；低占用、零费用、不联网 |
| Qwen（大，本地） | qwen3-asr 1.7B | 下载大模型 + 有独立显卡更佳 | 安静环境里追求更准 |
| Voxtral（本地） | Mistral Voxtral Realtime 4B | `VOXTRAL_BIN` 与 `VOXTRAL_MODEL_DIR` | 已有 voxtral.c 环境的用户 |
| Qwen ASR（云） | DashScope 实时接口 | `DASHSCOPE_API_KEY` | 不想在本机跑模型 |
| OpenAI Realtime | `gpt-realtime-whisper` | `OPENAI_API_KEY` | 已有 OpenAI 额度 |
| Gemini Live | `gemini-3.5-transcribe-live` | `GEMINI_API_KEY` | 嘈杂环境的连续语音 |

几点实际经验：

- **模型下载是可校验的**：文件先落成 `.part`，尺寸（和已发布的 sha256）校验通过后才改名到位。Qwen3-ASR 下载的是 int8 量化版（`quickasr quantize`），之前的 bf16 完整目录会继续可用，直到 int8 版就位；「删除」会同时清掉两份。
- **设备默认是 CPU**，有显卡可以在设置里手动选，工具不会替你自动挑。
- **本地模型离线可用**，但首次使用某种语言仍可能需要下载对应模型；云端后端则要求网络与有效密钥。

## 翻译后端怎么选

| 后端 | 走哪 | 需要准备 |
| --- | --- | --- |
| 无翻译（仅转写） | 不翻译 | 无 |
| 本地翻译 | Firefox Bergamot（WASM，worker 线程） | 对应语言对模型 |
| Gemini | `gemini-3.1-flash-lite`（默认） | `GEMINI_API_KEY` |
| Claude Haiku / Sonnet | Anthropic SDK | `ANTHROPIC_API_KEY` |
| DeepSeek Flash | Anthropic 兼容端点 | `DEEPSEEK_API_KEY` |
| 自定义 | `livesub.toml` 里的 `[[translate]]` | 见下文 |

- **本地翻译**在 worker 线程里跑，因为引擎是同步的（一句 20–170 ms）。优点是免费、离线；代价是速率与语言对有限，源语言和目标语言相同的时候直接显示转写。
- **云翻译**质量与语种覆盖更好，延迟取决于网络。想完全离线又要多语种，本地方案更合适；追求译感，云方案更省心。
- **自定义后端**写在 `livesub.toml`（与 `.env` 同目录），每条 `[[translate]]` 声明 `id` / `label` / `sdk`（`anthropic` 或 `openai`）/ `model`，`api_key_env` 与 `base_url` 可选。这样能接 Ollama、LM Studio 这类本地 OpenAI 兼容服务，也能接 OpenRouter 之类的路由服务：

```toml
[[translate]]
id = "local-qwen"
label = "Local Qwen 14B (Ollama)"
sdk = "openai"
model = "qwen2.5:14b"
base_url = "http://localhost:11434/v1"
```

密钥统一放 `.env`，`livesub.toml` 只引用环境变量名，不要把 key 写进去。改完需要重启服务。

## 语言筛选与术语提示

语言筛选是 CaptionSub 区别于「直接翻译」的关键设计：识别结果先过语言检查，通过的句子才进入翻译与字幕历史。这样音乐、路人声、其他语种不会污染字幕，也不会把一次误识别翻译成莫名其妙的句子。

- 勾选多个识别语言，等于告诉工具「这些语种都要出字幕」。
- 一个都不勾，就按「源语言」走（默认自动检测）。自动检测按文字判断每句语言，拉丁字母一律当作英语，并且只翻译已下载模型的语言；选定源语言后就能下载对应模型。
- 术语提示（hints）给的是「源语言的人名和术语，用逗号分隔」。它解决的是专有名词被音译成奇怪结果的问题——先把术语研究清楚，再喂给翻译器。

## 字幕样式与预设

「设置 → 字幕样式 / OBS」分两种模式：

- **经典模式**：只调文字样式，五套预设——经典描边、简洁、直播演播室、影院、命令提示行。
- **气泡模式**：带对话气泡与插画面板，九套预设——漫画对话框、群聊气泡、初雪来信、蜂蜜布丁、薄荷汽水、月夜来信、樱雨物语、星轨协议、草莓奶油。
- 两种模式之外还有「自定义」，配合下面的参数与 CSS 可以做完全个性化的效果。

[grid]
![漫画对话框](https://img.grushtom.com/file/firefly/captionsub-guide/1797183829659_captionsub-skin-comic-bubble.png)
![群聊气泡](https://img.grushtom.com/file/firefly/captionsub-guide/1797183835678_captionsub-skin-group-chat.png)
![初雪来信](https://img.grushtom.com/file/firefly/captionsub-guide/1797183838934_captionsub-skin-first-snow.webp)
![月夜来信](https://img.grushtom.com/file/firefly/captionsub-guide/1797183842054_captionsub-skin-moon-letter.webp)
![樱雨物语](https://img.grushtom.com/file/firefly/captionsub-guide/1797183840790_captionsub-skin-sakura-story.webp)
![星轨协议](https://img.grushtom.com/file/firefly/captionsub-guide/1797183844746_captionsub-skin-starrail.webp)
[/grid]

可调的参数（括号内是取值范围）：

| 分组 | 参数 |
| --- | --- |
| 字体与字号 | 主字体、译文字体（可搜索本机字体）、字重（100–900）、主字号 / 译文字号（12–160） |
| 颜色与形状 | 主文字色、译文色、描边宽度（0–8）与描边色、背景色、背景不透明度（0–1）、圆角（0–64） |
| 位置与排版 | 最大行数（1–10）、最大宽度百分比（10–100）、底部偏移（0–1000）、垂直位置（底部 / 顶部）、对齐（左 / 中 / 右）、行序（原文在上 / 译文在上） |
| 显示与时长 | 原文 / 译文分别显隐、历史句数（0–5）、隐藏延迟（0–120 秒，0 表示不隐藏） |
| 高级 | 自定义 CSS（≤ 8000 字符） |

> [!IMPORTANT] 自定义 CSS 的选择器
> CSS 选择器同时作用于主界面、预览、弹出字幕窗和 OBS，可用的有 `.caption-card`、`.caption-card .caption-source` 和 `.caption-card .caption-translation`。改之前先在一个能预览的窗口里比对，避免主界面好看、OBS 里溢出。

设置自动保存，不需要点「应用」——这一点对流媒体场景挺重要，调整样式不必中断识别。

## OBS 接入原理

「复制 OBS 地址」给出的是一条指向本机服务的网址，形如：

```text
http://127.0.0.1:<端口>/static/overlay.html?v=<资源版本>#<只读令牌>
```

几个细节决定了它为什么好用：

- **令牌在 `#` 片段里**，不会随请求发给服务端，也不会出现在 OBS 的日志里；页面再用它去连 `/overlay/events` 的 SSE 流。
- **只读**：这个令牌能读字幕，不能控制识别、下载模型或读取 API 设置。即使把地址分享出去，别人也无法操作你的识别会话。
- **重连与快照**：OBS 的浏览器源断开后会自动重连；重新打开源会先拿到当前字幕快照，不会空屏等你说话。
- **端口会变**：端口保存在 `desktop.json` 并尽量复用；被别的程序占用时会换端口，这时需要重新复制一次地址。

配套的还有桌面侧的安全约束值得知道：服务端永远绑 `127.0.0.1`，API 与 `/ws` 要求每次启动生成的会话令牌（放在 HttpOnly cookie 里），页面受 CSP 限制只能连自己的服务，Electron 的 fuses 关掉了 run-as-node 与 inspect。

## 配置速查

| 位置 | 内容 |
| --- | --- |
| `%APPDATA%/captionsub-desktop/desktop.json` | 桌面端端口 |
| `%APPDATA%/captionsub-desktop/captionsub-overlay.json` | 字幕样式 + 只读输出令牌 |
| `%APPDATA%/captionsub-desktop/.env` | API 密钥、模型目录等环境变量 |
| `%APPDATA%/captionsub-desktop/livesub.toml` | 自定义翻译后端 |

常用的环境变量：

| 变量 | 作用 |
| --- | --- |
| `LIVESUB_HOST` / `LIVESUB_PORT` | 监听地址与端口（默认 `127.0.0.1` / `1222`） |
| `GEMINI_API_KEY` | Gemini 识别、翻译、术语提示 |
| `ANTHROPIC_API_KEY` | Claude 翻译与术语提示 |
| `DEEPSEEK_API_KEY` | DeepSeek 翻译与术语提示 |
| `DASHSCOPE_API_KEY` | Qwen ASR 云端识别 |
| `OPENAI_API_KEY` | OpenAI Realtime 识别；也可用于自定义翻译后端 |
| `QWEN_ASR_MODEL_DIR_SMALL` / `_LARGE` | 指定本地 Qwen 模型目录 |
| `HF_ENDPOINT` / `MT_ENDPOINT` | 模型下载源（可换镜像） |
| `LOG_LEVEL` | 日志级别 |

原 livesub 的 `LIVESUB_*` 环境变量与配置文件格式都保持兼容，模型缓存不迁移，字幕样式使用独立文件。

## 开发与自建

要求 Node.js ≥ 22.15：

```bash
npm install
npm start                        # 浏览器版（服务端 + 静态前端）
npm run desktop                  # Electron 桌面端
npm run desktop:dist -- --win --x64   # 构建 Windows 安装包
```

提交前建议跑一遍项目自带的检查：

```bash
npm run typecheck
node scripts/check-i18n.mjs
npm run build
node scripts/check-overlay.mjs
```

`scripts/` 里还有几个手动验证脚本，排障时很有用：`test-e2e-ws.mjs`（WebSocket 链路）、`test-transcribe-live.mjs`（实时转写）、`check-asr-smoke.mjs`（识别冒烟）、`check-recognition-language.mjs`（语言识别）、`bench-models.ts`（模型基准）。想换默认模型前，按文档建议跑 `npx tsx scripts/bench-models.ts translate [sdk:model]`，至少 12 轮，小样本波动能到两倍。

源码里有几处是**生成或 vendored 的，别手改**：`src/mt-models.ts` 由 `scripts/gen-mt-models.mjs` 生成，`vendor/bergamot/` 由 `scripts/vendor-bergamot.mjs` 拉取（Firefox 的翻译引擎，MPL-2.0）。改 UI 文案要同时包 `t()`、往 `static/i18n.js` 补中文、再跑 `check-i18n.mjs`，两者一起过。

## 常见问题

**OBS 里没有字幕？** 依次确认：CaptionSub 正在识别（不是只打开了界面）、浏览器源 URL 是最新复制的（换过端口就失效）、源尺寸是 1920×1080、没有点到「停止」或「清空」。叠加层是透明的，先确认场景里没有被别的源盖住。

**识别没有反应？** 麦克风场景先看系统权限；系统声音场景确认系统正在播放声音，且没有被独占设备占满。后端没配置好时状态栏会提示「没有可用的语音识别后端」。

**本地翻译不出字幕？** 本地翻译需要对应的语言模型，没下载时只会显示原文；源语言与目标语言相同时按设计直接显示转写，不是故障。

**字幕语言不对或出现奇怪语种？** 检查「设置 → 会话」里勾选的识别语言；留空则走「源语言」，自动检测会把拉丁字母一律当英语。专有名词翻译离谱时，补术语提示比调翻译后端更有效。

**想让字幕「更跟嘴」？** 把「OBS 语言筛选输出」切到「语言确认前实时显示」，代价是被判不通过的句子会短暂出现再撤回。

**关掉再开 OBS 源会丢字幕吗？** 不会，重新打开会同步当前快照；只有停止识别或清空才会真正清除 OBS 字幕。

## 许可与致谢

CaptionSub 以 **MIT License** 发布，安装包与源码见 [GrushTom/CaptionSub](https://github.com/GrushTom/CaptionSub)。它基于 livesub 桌面端，字幕样式与透明 OBS 输出移植自 CaptionDuo；原始项目的许可与第三方声明保留在 `THIRD_PARTY_NOTICES.md`。

本机识别依赖 quickasr 与 Qwen3-ASR，本机翻译依赖 Firefox 的 Bergamot 引擎（MPL-2.0），界面下的实时通道用 WebSocket，桌面外壳是 Electron。
