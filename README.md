# AI 视频制作工具与 Skill 全名单

[![在线检索版](https://img.shields.io/badge/主站版-soycodetrail.top%2Fai--video-6366f1?style=for-the-badge)](https://soycodetrail.top/ai-video)
[![GitHub Pages](https://img.shields.io/badge/独立在线站-GitHub%20Pages-0ea5e9?style=for-the-badge)](https://soycodetrail.github.io/ai-video-tools-and-skills/)
[![豆码涌现学习站](https://img.shields.io/badge/主站-豆码涌现学习站-16a34a?style=for-the-badge)](https://soycodetrail.top)
[![GitHub stars](https://img.shields.io/github/stars/soycodetrail/ai-video-tools-and-skills?style=social)](https://github.com/soycodetrail/ai-video-tools-and-skills)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)

> **在线交互检索版已上线主站：[豆码涌现学习站 · AI 视频工具与 Skill 精选指南](https://soycodetrail.top/ai-video)**
>
> - 支持 **13 个制作环节筛选** + **「先试 / 看条件 / 先别碰」三级过滤** + **关键词实时搜索** + **安装命令一键复制**
> - 配套主站 [**AI 技能工坊 · 视频创作**](https://soycodetrail.top/skills?tab=video)（按 GitHub Star 热度浏览海量视频类 Agent Skill）
> - 访问主站首页 [**https://soycodetrail.top**](https://soycodetrail.top) 探索更多 AI 学习资源：[Vibe Coding 作品展](https://soycodetrail.top/vibe-coding) · [DeepSeek Harness 插件库](https://soycodetrail.top/dsh-plugins) · [AI 技能工坊](https://soycodetrail.top/skills) · [开源书籍宝库](https://soycodetrail.top/books) · [加入交流群](#加入学习交流群)

> 我用 helium 总结了全网 AI 视频制作 Skill 和工具，按十三类整理，逐项核了官方地址和装法，并分了级：**先试 / 看条件 / 先别碰**。不用全装，先看你手里有什么素材、想做哪种视频，再照名单选一两个真用起来。

> **持续补充中**：这个仓库会一直持续补充、持续更新。新的 AI 视频制作工具和 Skill 会不断收进来，过时的、停维的、不好用的也会及时标注或移出；每一项的地址、装法和分级都会复核后更新。欢迎 Star 收藏，也欢迎提 Issue 推荐你实测好用的工具。

> 飞书文档版：https://zcn93dhcbthz.feishu.cn/docx/Go52drAhfo0QVixy3X5cmIG9nQc

## 怎么选

| 你想做 | 先看哪类 |
| --- | --- |
| 写动画、知识讲解视频 | 写动画 · 代码出片 |
| 剪口播、做自媒体小活 | 剪口播 · 粗剪交接 / 做小活 · 字幕修复 |
| AI 生成镜头、文生视频、图生视频 | 出镜头 · 视频模型 |
| AI 短剧、一键成剧 | 短剧平台 · 无限画布 / 编排 · 一键成片平台 |
| AI 配音、数字人口播 | 配音 · 音乐 · 旁白 / 口型 · 数字人 |

分级只看四件事：**装得上、跑得通、改得动、算得清**。

- **先试**：普通人可以先上手
- **看条件**：看设备、费用、许可证和是否还在维护
- **先别碰**：停维、版权或同质化风险高，看看就行

没有哪个工具能一句话生成让所有人都满意的视频。生成越容易，判断越值钱；演示可以不计成本，量产必须算账。

## 全名单两页图

![全名单第1页](assets/list-page-1.jpg)

![全名单第2页](assets/list-page-2.jpg)

## 装之前先看三件事

1. 地址认准属主。同名仓库不少，下面写了属主的，装的时候对一下，别装错。
2. 看最近更新。半年没动静的，先别往主力流程里放。
3. 商用看许可证。自己玩和拿去卖是两回事，许可证那一页花一分钟看完。

## 写动画 · 代码出片（12 个）

### HyperFrames · 网页写动画 · 先试

- 地址：https://github.com/heygen-com/hyperframes
- 怎么装/怎么用：命令：`npx skills add heygen-com/hyperframes`（前置 Node 22+、Chrome、ffmpeg）

### Remotion Skills · 代码合成片 · 先试

- 地址：https://github.com/remotion-dev/skills
- 怎么装/怎么用：命令：`npx remotion skills add`，无项目时 `npx skills add remotion-dev/skills`

### Explainer Video · 科普模板 · 先试

- 地址：https://github.com/doorlessai/explainer-video
- 怎么装/怎么用：命令：`npx skills add doorlessai/explainer-video`（装前先读说明书）

### GSAP Skills · 官方动效 · 先试

- 地址：https://github.com/greensock/gsap-skills
- 怎么装/怎么用：命令：`npx skills add greensock/gsap-skills`

### adu-motion-video · 模板给稿子 · 看条件

- 地址：https://github.com/adunext/adu-motion-video
- 怎么装/怎么用：命令：`git clone https://github.com/adunext/adu-motion-video.git ~/.claude/skills/adu-motion-video`

### video-talkcraft · 口播配画面 · 看条件

- 地址：https://github.com/Vincentwei1021/video-talkcraft
- 怎么装/怎么用：命令：`npx skills add Vincentwei1021/video-talkcraft`

### html-video · 网页转MP4 · 看条件

- 地址：https://github.com/nexu-io/html-video
- 怎么装/怎么用：命令：克隆仓库后 `pnpm install && pnpm -r build`，本地 Studio 渲染 MP4

### Motion Canvas · 科普动画 · 看条件

- 地址：https://github.com/motion-canvas/motion-canvas
- 怎么装/怎么用：命令：`npm init @motion-canvas@latest` 建项目写 TypeScript 动画

### douyin-science · 白板知识 · 看条件

- 地址：https://github.com/Bruce-7/douyin-science-video
- 怎么装/怎么用：命令：克隆仓库装为 agent skill，按仓库说明走六个确认点

### video-shotcraft · 产品演示 · 看条件

- 地址：https://github.com/Vincentwei1021/video-shotcraft
- 怎么装/怎么用：命令：`npx skills add Vincentwei1021/video-shotcraft`

### srt-whiteboard · 字幕白板 · 看条件

- 地址：https://github.com/geeklee/srt-whiteboard-animation
- 怎么装/怎么用：命令：克隆仓库装为 skill，喂 SRT 字幕渲染白板 MP4

### Papermorph · 课本翻书 · 看条件

- 地址：https://github.com/DozenTwelve/Papermorph
- 怎么装/怎么用：命令：`npx skills add DozenTwelve/Papermorph` 装为 agent skill

## 动效 · 3D · 视觉（12 个）

### Visualize · 3D剖面讲解 · 看条件

- 地址：https://github.com/Aaryan1524/Visualize
- 怎么装/怎么用：命令：`npx skills add Aaryan1524/Visualize`（需 Node ≥24）

### blender-skills · Blender全流程 · 看条件

- 地址：https://github.com/EL4CTEO/blender-skills
- 怎么装/怎么用：命令：agent 里 `/plugin marketplace add EL4CTEO/blender-skills` 后安装插件（另有 arjun988 版，装前认准属主）

### img2threejs · 图转3D模型 · 看条件

- 地址：https://github.com/img2threejs/img2threejs
- 怎么装/怎么用：命令：`npx img2threejs install`（需 Node 18+、Git、Python 3.10+）

### Modly · 照片转3D · 看条件

- 地址：https://github.com/lightningpixel/modly
- 怎么装/怎么用：桌面软件：从 GitHub Releases 下安装包，本地 GPU 跑图生 3D

### Hyper3D · 快速出模型 · 看条件

- 地址：https://hyper3d.ai
- 怎么装/怎么用：网页使用：官网注册用 Rodin 生成 3D 模型，也可走 API/MCP（需 API Key）

### huashu-art-motion · 艺术动效 · 看条件

- 地址：https://github.com/alchaincyf/huashu-art-motion
- 怎么装/怎么用：命令：`npx skills add alchaincyf/huashu-art-motion`

### anidoodle · 涂鸦自绘 · 看条件

- 地址：https://github.com/alexgreensh/anidoodle
- 怎么装/怎么用：命令：agent 里 `/plugin marketplace add alexgreensh/anidoodle` 后安装插件

### TinyCharts · 图表动画 · 看条件

- 地址：https://april-zhu.com/tinycharts
- 怎么装/怎么用：网页/skill：打开站点看 28 种图表样式，按站内说明装 skill

### anatomy · 机器剖面图 · 看条件

- 地址：https://github.com/wheresryan22/anatomy
- 怎么装/怎么用：命令：`npx skills add wheresryan22/anatomy -g`

### ManimGX · 数学动画 · 看条件

- 地址：https://github.com/academa-labs/manimgx
- 怎么装/怎么用：命令：克隆仓库按 README 装依赖，Manim 写法 GPU 渲染

### agent-sprite-forge · 2D精灵图 · 看条件

- 地址：https://github.com/0x0funky/agent-sprite-forge
- 怎么装/怎么用：命令：克隆仓库装为 agent skill，按 README 出精灵图

### scroll-world · 3D镜头运动 · 看条件

- 地址：https://github.com/oso95/scroll-world
- 怎么装/怎么用：命令：克隆仓库装为 agent skill，做滚动式 3D 镜头网页

## 剪口播 · 粗剪交接（12 个）

### video-use · 智能剪口播 · 看条件

- 地址：https://github.com/browser-use/video-use
- 怎么装/怎么用：命令：`git clone https://github.com/browser-use/video-use` 再按仓库说明装依赖注册 skill（需自备 ElevenLabs 钥匙）

### ChatCut · 在线剪辑 · 先试

- 地址：https://chatcut.io
- 怎么装/怎么用：网页使用：打开官网注册进网页版剪辑，也可下桌面版

### 剪映 · 人工微调 · 先试

- 地址：https://www.capcut.cn
- 怎么装/怎么用：桌面软件：官网下载剪映专业版安装

### Editroom · 剪映替代 · 看条件

- 地址：https://github.com/robbietilton/Editroom
- 怎么装/怎么用：桌面软件：GitHub Releases 下 DMG 拖进应用程序（仅 Apple 芯片 Mac）

### SeeCut · 口播管线 · 看条件

- 地址：https://github.com/YeJe-cpu/SeeCut
- 怎么装/怎么用：命令：克隆仓库按 README 装依赖跑口播剪辑管线

### pyJianYingDraft · 生成剪映草稿 · 先试

- 地址：https://github.com/GuanYixuan/pyJianYingDraft
- 怎么装/怎么用：命令：`pip install pyJianYingDraft`，Python 写脚本生成剪映草稿

### chengfeng-videocut · 中文口播剪 · 看条件

- 地址：https://github.com/Agentchengfeng/chengfeng-videocut-skills
- 怎么装/怎么用：命令：克隆仓库装为 Codex 插件，另需本地 Runtime 按 README 配置

### buttercut · 自动粗剪 · 看条件

- 地址：https://github.com/barefootford/buttercut
- 怎么装/怎么用：命令：克隆仓库装为 agent skill，粗剪后导出剪辑软件时间线

### cut-director · 镜头剪辑 · 看条件

- 地址：未核实线索，装前搜仓库名
- 怎么装/怎么用：未核实：本地仅清单帖提及，装前在 GitHub 搜 `cut-director` 核属主与更新

### claude-youtube-editor · 长视频剪辑 · 看条件

- 地址：https://github.com/hassancs91/claude-youtube-editor
- 怎么装/怎么用：命令：`git clone https://github.com/hassancs91/claude-youtube-editor`（需 Claude Code、Python 3.10+、Node 18+、ffmpeg）

### OpenScreen · 录屏美化 · 看条件

- 地址：https://github.com/getopenscreen/openscreen
- 怎么装/怎么用：桌面软件：GitHub Releases 下安装包（Win/Mac/Linux），官网 getopenscreen.com

### gbro-collage-broll · 拼贴B-roll · 看条件

- 地址：https://github.com/pyang5166/gbro-collage-broll
- 怎么装/怎么用：命令：克隆仓库装为 agent skill，按三道确认门出拼贴 B-roll

## 做小活 · 字幕修复（12 个）

### ffmpeg-skill · 转码拼接 · 先试

- 地址：https://github.com/kajisho5/ffmpeg-skill
- 怎么装/怎么用：命令：`npx ffmpeg-skill setup`，自检 `npx ffmpeg-skill doctor`（装前核仓库名防仿冒）

### fal Skills · 云端调用 · 看条件

- 地址：https://fal.ai
- 怎么装/怎么用：网页/API：官网注册拿 API Key，skill 按 fal 官方说明装（生成按量付费）

### auto-editor · 自动去静音 · 先试

- 地址：https://github.com/WyattBlue/auto-editor
- 怎么装/怎么用：命令：`pip install auto-editor` 后 `auto-editor 视频.mp4`

### WhisperX · 字幕对齐 · 先试

- 地址：https://github.com/m-bain/whisperX
- 怎么装/怎么用：命令：克隆仓库按 README 装（建议 GPU，说话人分离需额外 token）

### faster-whisper · 本地转写 · 先试

- 地址：https://github.com/SYSTRAN/faster-whisper
- 怎么装/怎么用：命令：`pip install faster-whisper` 本地转写

### pysubs2 · 批量字幕 · 看条件

- 地址：https://github.com/tkarabela/pysubs2
- 怎么装/怎么用：命令：`pip install pysubs2` 批量转/移字幕

### PySceneDetect · 切镜头 · 先试

- 地址：https://github.com/Breakthrough/PySceneDetect
- 怎么装/怎么用：命令：`pip install scenedetect` 自动切镜头

### Real-ESRGAN · 画质修复 · 看条件

- 地址：https://github.com/xinntao/Real-ESRGAN
- 怎么装/怎么用：命令：克隆仓库按 README 装依赖与模型做超分修复

### RIFE · 视频补帧 · 看条件

- 地址：https://github.com/hzwer/ECCV2022-RIFE
- 怎么装/怎么用：命令：克隆仓库按 README 装（实用版 Practical-RIFE 同作者）

### Demucs · 人声分离 · 看条件

- 地址：https://github.com/facebookresearch/demucs
- 怎么装/怎么用：命令：`pip install demucs` 分离人声伴奏

### MMAudio · 画面配音效 · 看条件

- 地址：https://github.com/hkchengrex/MMAudio
- 怎么装/怎么用：命令：克隆仓库按 README 装（Ubuntu、Python 3.9+、PyTorch）

### Captae · 下载素材库 · 看条件

- 地址：https://github.com/sol1560/Captae
- 怎么装/怎么用：桌面软件：从仓库 Releases 下安装包，本地下载建素材库

## 出镜头 · 视频模型（12 个）

### 可灵 · 图生视频 · 先试

- 地址：https://klingai.com
- 怎么装/怎么用：网页使用：官网注册登录生成视频

### 即梦 Seedance · 短剧镜头 · 先试

- 地址：https://jimeng.jianying.com
- 怎么装/怎么用：网页使用：官网用抖音账号登录生成

### 海螺 · 特效镜头 · 看条件

- 地址：https://hailuoai.com
- 怎么装/怎么用：网页使用：官网注册登录生成（海外站 hailuoai.video）

### 万相 · 国产镜头 · 看条件

- 地址：https://tongyi.aliyun.com/wan
- 怎么装/怎么用：网页使用：阿里账号登录生成，API 在阿里云百炼

### Vidu · 打斗首尾帧 · 看条件

- 地址：https://www.vidu.cn
- 怎么装/怎么用：网页使用：国内站注册生成（海外站 vidu.com）

### PixVerse · 快速镜头 · 看条件

- 地址：https://pixverse.ai
- 怎么装/怎么用：网页使用：官网注册登录生成

### Liblib · 画面生成 · 看条件

- 地址：https://www.liblib.art
- 怎么装/怎么用：网页使用：官网注册在线生图/跑模型

### Midjourney · 关键帧图 · 看条件

- 地址：https://www.midjourney.com
- 怎么装/怎么用：网页使用：官网订阅后在网页版出图（无官方 API，防第三方仿冒）

### Nano Banana · 2.5D视差 · 看条件

- 地址：https://github.com/maobao-ai/banana3-25d-parallax
- 怎么装/怎么用：命令：克隆该视差 skill 仓库装为 agent skill（Nano Banana 本身是 Google 图像模型，经 Gemini/Flow 使用）

### gflow-cli · 调Flow出片 · 看条件

- 地址：https://github.com/ffroliva/gflow-cli
- 怎么装/怎么用：命令：`uv tool install gflow-cli`，登录自己的 Google Flow 账号出片（非 Google 官方）

### ai-anime-series · 3D动物短剧 · 看条件

- 地址：https://github.com/10291124jcjc-dotcom/ai-anime-series
- 怎么装/怎么用：命令：克隆到 `~/.claude/skills/ai-anime-series`（出片另需即梦会员）

### seedance-prompt · 镜头提示词 · 看条件

- 地址：https://github.com/songguoxs/seedance-prompt-skill
- 怎么装/怎么用：命令：克隆仓库装为 agent skill，写 Seedance 镜头提示词

## 短剧平台 · 无限画布（12 个）

### TapNow · 短剧平台 · 看条件

- 地址：https://app.tapnow.media
- 怎么装/怎么用：网页使用：打开画布注册登录创作

### LibTV · 短剧平台 · 看条件

- 地址：https://www.liblib.tv
- 怎么装/怎么用：网页使用：官网注册进无限画布创作

### Flova · 短剧平台 · 看条件

- 地址：https://flova.tv
- 怎么装/怎么用：网页使用：官网注册登录，Agent 推进分镜成片（另有 flova.ai 入口，认准官网）

### 融光 · 漫剧画布 · 看条件

- 地址：https://github.com/Stonewuu/ai-fusion-video
- 怎么装/怎么用：命令：克隆仓库 `docker compose up -d` 自托管部署

### Drama Studio · 自托管短剧 · 看条件

- 地址：未核实线索，装前搜仓库名
- 怎么装/怎么用：未核实：同名仓库多个，本地描述（改一句台词只动受影响镜头）与搜索到的仓库对不上，装前搜 `Drama Studio 短剧` 核对

### 连镜 · 小说拆分镜 · 看条件

- 地址：未核实线索，装前搜仓库名
- 怎么装/怎么用：未核实：本地仅清单提及，装前搜 `连镜 小说拆分镜` 核官网/仓库

### Toonflow · 漫剧成片 · 看条件

- 地址：https://github.com/HBAI-Ltd/Toonflow-app
- 怎么装/怎么用：桌面软件：从仓库 Releases 下桌面版，或克隆源码本地部署

### huobao-drama · 短剧成片 · 看条件

- 地址：https://github.com/chatfire-AI/huobao-drama
- 怎么装/怎么用：命令：克隆仓库按 README 装依赖启动，或下桌面版

### Jellyfish · 短剧成片 · 看条件

- 地址：https://github.com/Forget-C/Jellyfish
- 怎么装/怎么用：命令：克隆仓库用 Docker Compose 一键部署

### ArcReel · 短剧成片 · 看条件

- 地址：https://github.com/ArcReel/ArcReel
- 怎么装/怎么用：命令：克隆仓库进 deploy 目录 `docker compose up -d` 自托管

### dramaclaw · 短剧成片 · 看条件

- 地址：https://github.com/dramaclaw/dramaclaw
- 怎么装/怎么用：命令：克隆仓库用 Docker Compose 部署（需自备模型渠道）

### LocalMiniDrama · 本地短剧 · 看条件

- 地址：https://github.com/xuanyustudio/LocalMiniDrama
- 怎么装/怎么用：桌面软件：从仓库 Releases 下 exe 双击运行，填自己的 API Key

## 配音 · 音乐 · 旁白（12 个）

### CosyVoice · 中文配音 · 先试

- 地址：https://github.com/QwenAudio/CosyVoice
- 怎么装/怎么用：克隆仓库（--recursive）按 README 装依赖并下载模型权重，本地推理

### Kokoro · 轻量配音 · 看条件

- 地址：https://github.com/hexgrad/kokoro
- 怎么装/怎么用：pip install kokoro（另装 soundfile、espeak-ng），权重自动下载

### IndexTTS2 · 声音复刻 · 看条件

- 地址：https://github.com/index-tts/index-tts
- 怎么装/怎么用：克隆仓库按 README 用 uv 装环境并下载权重，本地推理

### VOXCPM2 · 声音复刻 · 看条件

- 地址：https://github.com/OpenBMB/VoxCPM
- 怎么装/怎么用：pip 装 voxcpm 包或克隆仓库，权重 openbmb/VoxCPM2 自动下载

### MiniMax配音 · 低价配音 · 看条件

- 地址：https://docs.bailian.console.aliyun.com/en/model-studio/minimax-synchronous-speech-synthesis-api
- 怎么装/怎么用：阿里云百炼开通后用 DASHSCOPE_API_KEY 调 API（克隆 9.9 元与 04A 价格锚吻合），无本地安装

### Qwen3-TTS · 本地配音 · 看条件

- 地址：https://github.com/QwenLM/Qwen3-TTS
- 怎么装/怎么用：克隆仓库按 README 装依赖并下载 0.6B/1.7B 权重，本地推理

### edge-tts · 免费旁白 · 先试

- 地址：https://github.com/rany2/edge-tts
- 怎么装/怎么用：pip install edge-tts，命令行直接合成（走微软在线服务，需联网）

### ACE-Step · AI音乐 · 看条件

- 地址：https://github.com/ACE-Music/ACE-Step
- 怎么装/怎么用：克隆仓库 pip install -e . 后 acestep 启动本地服务（1.5 版另有 ACE-Step/ACE-Step-1.5）

### Suno · 配乐生成 · 看条件

- 地址：https://suno.com/
- 怎么装/怎么用：官网注册在线使用，无官方公开 API、不用本地安装

### ElevenLabs · 英文配音 · 看条件

- 地址：https://elevenlabs.io/
- 怎么装/怎么用：官网注册在线使用或调 API（需付费 key），无本地安装

### mlx-speech · Mac本地语音 · 看条件

- 地址：https://github.com/appautomaton/mlx-speech
- 怎么装/怎么用：Apple Silicon Mac 上 pip install mlx-speech（Python 3.13+），权重首用自动下载

### 千问TTS · 自然语气 · 看条件

- 地址：https://help.aliyun.com/en/model-studio/non-realtime-tts-user-guide
- 怎么装/怎么用：阿里云百炼开通后用 DASHSCOPE_API_KEY 调 Qwen3-TTS/Qwen-Audio-TTS API，无本地安装

## 口型 · 数字人（6 个）

### LivePortrait · 照片动起来 · 看条件

- 地址：https://github.com/KlingAIResearch/LivePortrait
- 怎么装/怎么用：克隆仓库按 README 装 requirements 并下载预训练权重，本地推理（旧址 KwaiVGI 已迁移）

### MuseTalk · 口型同步 · 看条件

- 地址：https://github.com/TMElyralab/MuseTalk
- 怎么装/怎么用：克隆仓库按 README 装环境并下载权重，本地推理

### SadTalker · 数字人口播 · 看条件

- 地址：https://github.com/OpenTalker/SadTalker
- 怎么装/怎么用：克隆仓库按 README 装环境并下载权重，本地推理

### lanshu-presenter · 数字人讲解 · 看条件

- 地址：https://github.com/cclank/lanshu-create-ai-presenter-video
- 怎么装/怎么用：npx skills add 该仓库，或克隆到 ~/.codex/skills/ 下（需 ffmpeg）

### Motion2MixamoRig · 动作重定向 · 看条件

- 地址：https://github.com/MaxLiu22/Motion2MixamoRig
- 怎么装/怎么用：GitHub Releases 下 Blender 扩展 zip 在 Blender 内安装，或克隆仓库跑命令行（需自备 SMPL-X 与 Mixamo FBX）

### MOV2RIG · 动作绑定 · 看条件

- 地址：https://github.com/dextune/mov2rig
- 怎么装/怎么用：克隆仓库按 README/SKILL.md 装 Python 环境本地跑（无打包安装器）

## 编排 · 一键成片平台（14 个）

### OpenMontage · 全流程编排 · 看条件

- 地址：https://github.com/OpenMontageInc/OpenMontage
- 怎么装/怎么用：克隆仓库按 README 配置 agent 与各模型 key 后本地运行（原 calesthio/OpenMontage）

### OpenFilm · 全流程编辑 · 看条件

- 地址：https://github.com/openfilm/openfilm
- 怎么装/怎么用：npx skills add openfilm/openfilm（需 Node 22.2+、ffmpeg），或下桌面版安装包

### MoneyPrinterTurbo · 一键短视频 · 看条件

- 地址：https://github.com/harry0703/MoneyPrinterTurbo
- 怎么装/怎么用：克隆仓库按 README 用 Python/Docker 部署并配模型 key

### ViMax · 多智能体成片 · 看条件

- 地址：https://github.com/HKUDS/ViMax
- 怎么装/怎么用：克隆仓库按 README 装依赖并配模型 key 本地运行

### short-video-factory · 批量短视频 · 看条件

- 地址：https://github.com/YILS-LIN/short-video-factory
- 怎么装/怎么用：GitHub Releases 下对应系统桌面安装包（Win/Mac/Linux）直接装

### FireRed-Storyline · 故事成片 · 看条件

- 地址：https://github.com/FireRedTeam/FireRed-OpenStoryline
- 怎么装/怎么用：npx skills add FireRedTeam/FireRed-OpenStoryline 装 skill，或克隆仓库/Docker 部署

### BigBanana-Director · AI导演 · 看条件

- 地址：https://github.com/shuyu-labs/BigBanana-AI-Director
- 怎么装/怎么用：克隆仓库 docker-compose up -d 自托管，或用在线版/桌面客户端（仓库只剩文档与 compose、源码已停同步）

### ai-fusion-video · 融合生成 · 看条件

- 地址：https://github.com/Stonewuu/ai-fusion-video
- 怎么装/怎么用：克隆仓库按 README 用 Docker Compose 部署（MySQL/Redis/前后端）并配模型 key

### lumenx · 成片平台 · 看条件

- 地址：https://github.com/alibaba/lumenx
- 怎么装/怎么用：克隆仓库按 README 本地部署（桌面打包或 Docker），至少配一个模型 API key

### yumcut · 成片平台 · 看条件

- 地址：https://github.com/IgorShadurin/app.yumcut.com
- 怎么装/怎么用：克隆仓库按 docs/tech.md 自托管部署，或直接用托管版 YumCut.com（商用托管需商业许可）

### Maestro · 成片平台 · 看条件

- 地址：https://github.com/Blizaine/Maestro
- 怎么装/怎么用：装 Pinokio 后在其中一键安装（本地需 Win/Linux + NVIDIA GPU）

### splicr · 成片平台 · 看条件

- 地址：https://github.com/Agions/splicr
- 怎么装/怎么用：克隆仓库按其 README 部署（具体安装方式本次未核实到）

### Generative-Media-Skills · 生成媒体集 · 看条件

- 地址：https://github.com/SamurAIGPT/Generative-Media-Skills
- 怎么装/怎么用：npx skills add SamurAIGPT/Generative-Media-Skills 装到 agent（生成走 muapi.ai，需其 key）

### claude-code-video-toolkit · 视频工具包 · 看条件

- 地址：https://github.com/digitalsamba/claude-code-video-toolkit
- 怎么装/怎么用：git clone 后 uv sync，再在该目录启动 Claude Code 跑 /setup

## 剧本 · 分镜 · 角色（12 个）

### drama-skills · 剧本加分镜 · 看条件

- 地址：https://github.com/zenstory-ai/drama-skills
- 怎么装/怎么用：npx skills add zenstory-ai/drama-skills

### shuohao-skills · 短剧全流程 · 看条件

- 地址：https://github.com/eternityspring/shuohao-skills
- 怎么装/怎么用：npx skills add eternityspring/shuohao-skills

### screenwriting-skills · 编剧流程 · 看条件

- 地址：https://github.com/jtydhr88/screenwriting-skills
- 怎么装/怎么用：npx skills add jtydhr88/screenwriting-skills（或克隆到 skills 目录，以 README 为准）

### short-drama-factory · 短剧工厂 · 看条件

- 地址：https://github.com/lixiaoxiao9888-create/short-drama-factory
- 怎么装/怎么用：npx skills add lixiaoxiao9888-create/short-drama-factory（以 README 为准）

### Seedance分镜 · 分镜提示词 · 看条件

- 地址：未核实线索
- 怎么装/怎么用：未核实，勿装

### awesome-seedance · 案例库 · 看条件

- 地址：https://github.com/LearnPrompt/awesome-seedance
- 怎么装/怎么用：克隆仓库直接看案例库/模板（skill 部分按 README 装）；另有 ZeroLu/awesome-seedance 同名仓勿混

### make-prompt-seedance2 · 镜头提示词 · 看条件

- 地址：https://github.com/liangdabiao/make-prompt-seedance2
- 怎么装/怎么用：npx skills add liangdabiao/make-prompt-seedance2

### higgsfield-prompt · 一致性提示 · 看条件

- 地址：https://github.com/OSideMedia/higgsfield-ai-prompt-skill
- 怎么装/怎么用：git clone 到 ~/.claude/skills/higgsfield（该仓已归档停维、规格为 2026-09 快照）

### manju-laoli-skill · 漫剧流程 · 看条件

- 地址：https://github.com/lixiaoxiao9888-create/manju-laoli-skill
- 怎么装/怎么用：npx skills add lixiaoxiao9888-create/manju-laoli-skill

### OnlyShot · 单镜生成 · 看条件

- 地址：https://github.com/A-cat-with-carrots/OnlyShot-ai-short-drama-skill
- 怎么装/怎么用：git clone 到 ~/.claude/skills/ai-short-drama（另需即梦 Dreamina CLI）

### Micro-Drama-Skills · 微短剧集 · 看条件

- 地址：https://github.com/zhaihao118/Micro-Drama-Skills
- 怎么装/怎么用：克隆仓库把 skill 目录放进 agent 的 skills 目录（以 README 为准；2026-02 后未更新）

### infinite-creation · 本地短剧流 · 看条件

- 地址：https://github.com/SwotAtmk/infinite-creation
- 怎么装/怎么用：克隆仓库按 README 本地部署（需本地 ComfyUI + MiniMax H3 + agent）

## 拆解 · 学习 · 解说（9 个）

### 拉片报告 · 逐镜拆解 · 先试

- 地址：https://github.com/eternityspring/reelbench-skills
- 怎么装/怎么用：克隆仓库装其中 video-shots 子技能（需 Node 18+、ffmpeg，无需 key）

### video-sync · 拉片贴回原片 · 看条件

- 地址：https://github.com/eternityspring/reelbench-skills
- 怎么装/怎么用：克隆仓库装其中 video-sync 子技能（需 Node 18+、ffmpeg；先有 video-shots 的 shots.json）

### rea-video · 逆向拆制作 · 看条件

- 地址：https://github.com/JuneYaooo/rea-video
- 怎么装/怎么用：npx skills add JuneYaooo/rea-video，或克隆后 bash scripts/install_skill.sh（需 Python 3.10+、ffmpeg）

### video-recap-skills · 解说旁白稿 · 看条件

- 地址：https://github.com/zenstory-ai/video-recap-skills
- 怎么装/怎么用：npx skills add zenstory-ai/video-recap-skills -y -g

### NarratoAI · 解说成片 · 看条件

- 地址：https://github.com/linyqh/NarratoAI
- 怎么装/怎么用：克隆仓库按 README 用 Python/Docker 部署并配大模型 key

### teardown · 拆解分析 · 看条件

- 地址：https://github.com/elvarofficial/teardown
- 怎么装/怎么用：npx skills add elvarofficial/teardown -g -a claude-code（需 Node 20+、ffmpeg）

### factory-skill · 流程拆解 · 看条件

- 地址：https://github.com/AirsupHQ/factory-skill
- 怎么装/怎么用：npx skills add AirsupHQ/factory-skill -g -a claude-code（需 Node 20+）

### capsule-cinema · 复刻配方质检 · 看条件

- 地址：https://github.com/JuneYaooo/capsule-cinema
- 怎么装/怎么用：npx skills add JuneYaooo/capsule-cinema --skill capsule-cinema

### one-person-studio · 防抽卡流程 · 看条件

- 地址：未核实线索
- 怎么装/怎么用：未核实，勿装

## 发布 · 运营 · 素材（6 个）

### 麦田 Maitian · 多平台整理 · 看条件

- 地址：https://github.com/CzzzzzzJ/mdldm-maitian
- 怎么装/怎么用：克隆仓库 node src/init.mjs 跑安装向导（需 macOS、Node 22.5+、Chrome，另装其发布助手插件）

### GovinHub · 运营工作台 · 看条件

- 地址：未核实线索
- 怎么装/怎么用：未核实，勿装

### comfyui-mcp · 本地生成调用 · 看条件

- 地址：https://github.com/artokun/comfyui-mcp
- 怎么装/怎么用：npx skills add artokun/comfyui-mcp，并按 README 接本地 ComfyUI 的 MCP 服务

### Claude-video-vision · 视频理解 · 看条件

- 地址：https://github.com/jordanrendric/claude-video-vision
- 怎么装/怎么用：Claude Code 内 /plugin marketplace add 该仓库后 /plugin install claude-video-vision

### watch-skill · 看视频分析 · 看条件

- 地址：https://github.com/oxbshw/watch-skill
- 怎么装/怎么用：Claude Code 内 /plugin marketplace add oxbshw/watch-skill 后安装，或 pip install watch-skill 装 CLI

### ima2-gen · 图像生成 · 看条件

- 地址：https://github.com/lidge-jun/ima2-gen
- 怎么装/怎么用：npm install -g ima2-gen 后 ima2 setup 登录（仓库疑已改名 lidge-ai/ima2-gen，装前核）

## 先别碰 · 先核再装（12 个）

### OpenCut · 可用版停维 · 先别碰

- 地址：https://github.com/OpenCut-app/OpenCut
- 怎么装/怎么用：先别装：主仓重写中、可用 classic 版已归档停维，在线版 opencut.app 仍跑 classic

### Popost · 复刻搬运 · 先别碰

- 地址：https://github.com/PopostAI/popost
- 怎么装/怎么用：先别碰复刻搬运；其官方装法 npm install -g popost && popost install，仅登记不推荐

### CreatorHub搬运 · 版权判重 · 先别碰

- 地址：https://github.com/3441293738/creatorhub
- 怎么装/怎么用：先别碰搬运；克隆自托管的 Python+Playwright 面板，仅登记不推荐

### 一键复刻爆款 · 版权风险 · 先别碰

- 地址：未核实线索（非单一产品）
- 怎么装/怎么用：不装：这是玩法类别不是某个工具，无官方地址

### 图文成片直发 · 同质化 · 先别碰

- 地址：未核实线索（非单一产品）
- 怎么装/怎么用：不装：这是剪映等工具的图文成片直发玩法，无官方地址

### ShortGPT · 已停更 · 先别碰

- 地址：https://github.com/RayVentura/ShortGPT
- 怎么装/怎么用：先别装：已停维近两年，克隆也需自备各模型 key

### MAGI-2引流帖 · 无仓库证据 · 先别碰

- 地址：未核实线索
- 怎么装/怎么用：不装：无仓库证据

### 停更未核的 · 先别装 · 先别碰

- 地址：未核实线索（类别）
- 怎么装/怎么用：不装：泛指停更未核项目，无单一官方地址

### viral-topic-distill · 需付费key · 先别碰

- 地址：https://github.com/lonely-dance-lab/viral-topic-distill
- 怎么装/怎么用：先别碰（需付费 Monid key）；装法 npx skills add lonely-dance-lab/viral-topic-distill -g，仅登记

### Theatre.js · 未核先别装 · 先别碰

- 地址：https://github.com/theatre-js/theatre
- 怎么装/怎么用：先核再装：npm 装 @theatre/core（运行时）+ @theatre/studio（编辑器，AGPL-3.0）

### jianying-headless · 未核先别装 · 先别碰

- 地址：https://github.com/mcncarl/jianying-headless
- 怎么装/怎么用：先核再装：克隆后自编译桥接组件，需 Apple Silicon Mac + 匹配版本剪映，非开箱即用

### 星数榜单帖 · 热度非能用 · 先别碰

- 地址：未核实线索（类别）
- 怎么装/怎么用：不装：指靠星数榜单选工具的做法，无官方地址

---

## 主站与系列资源

- **主站在线检索版（推荐）**：[https://soycodetrail.top/ai-video](https://soycodetrail.top/ai-video)（免登录秒搜 / 13 环节筛选 / 命令一键复制）
- **独立在线站（GitHub Pages）**：[https://soycodetrail.github.io/ai-video-tools-and-skills/](https://soycodetrail.github.io/ai-video-tools-and-skills/)
- **AI 技能工坊 · 视频创作**：[https://soycodetrail.top/skills?tab=video](https://soycodetrail.top/skills?tab=video)（按 Star 热度浏览更多视频 Agent Skill）
- **豆码涌现学习站主站**：[https://soycodetrail.top](https://soycodetrail.top)（[Vibe Coding 作品展](https://soycodetrail.top/vibe-coding) · [DeepSeek Harness 插件库](https://soycodetrail.top/dsh-plugins) · [开源书籍宝库](https://soycodetrail.top/books)）

## 加入学习交流群

> **想一起折腾 AI 视频、少踩坑、第一时间拿最新工具？欢迎扫码进【豆码涌现】AI 创作 & AI 编程 & AI 办公交流群**
>
> - 群内同步更新 **AI 视频工具 / Agent Skill / 开源好书 / Vibe Coding 作品**
> - 安装报错、选型纠结、想法卡壳，群里直接问，大家一起帮你看
> - **群码 7 天内有效（12 月 28 日前）**；若提示过期或满员，加微信 `beancode2665` 备注「**入群**」拉你进来

<img src="assets/wechat-group-qr-light.png" alt="【豆码涌现】AI创作&AI编程&AI办公微信群二维码" width="220" />

## 关注豆奶与程序猫

- **小红书**：[豆奶与程序猫](https://www.xiaohongshu.com/search_result?keyword=%E8%B1%86%E5%A5%B6%E4%B8%8E%E7%A8%8B%E5%BA%8F%E7%8C%AB&source=web_search_result_notes)
- **抖音**：[豆奶与程序猫](https://www.douyin.com/search/%E8%B1%86%E5%A5%B6%E4%B8%8E%E7%A8%8B%E5%BA%8F%E7%8C%AB?type=user)
- **B站**：[豆奶与程序猫](https://search.bilibili.com/upuser?keyword=%E8%B1%86%E5%A5%B6%E4%B8%8E%E7%A8%8B%E5%BA%8F%E7%8C%AB)
- **微信 / 交流**：`beancode2665`（备注「AI视频」）
- **飞书导入优化版**：[feishu-export.md](feishu-export.md)（可直接导入飞书云文档）

---

名单核于 2026 年 12 月，工具变化快，地址失效或仓库搬家以官方页面为准。发现错误欢迎提 Issue / PR。

整理：豆奶与程序猫 · 内容采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans) 许可，转载请注明出处。各工具本身的许可证以其官方仓库为准。
