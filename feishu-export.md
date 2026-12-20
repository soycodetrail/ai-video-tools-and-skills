# AI 视频制作工具与 Skill 精选指南（持续更新 · 附装法与避坑）

> **免登录秒搜 + 一键复制装法（推荐，不用担心文档太长 Ctrl+F 搜不到）**
> - **主站专属检索版**：https://soycodetrail.top/ai-video （支持制作环节筛选 +「先试 / 看条件 / 先别碰」过滤 + 一键复制安装命令）
> - **AI 技能工坊 · 视频创作**：https://soycodetrail.top/skills?tab=video （按 GitHub Star 热度浏览海量视频类 Agent Skill）
> - **豆码涌现学习站主站**：https://soycodetrail.top （Vibe Coding / DeepSeek Harness 插件 / 开源书籍等系列资源）
> - **独立在线站（GitHub Pages）**：https://soycodetrail.github.io/ai-video-tools-and-skills/
> - **GitHub 开源仓库**：https://github.com/soycodetrail/ai-video-tools-and-skills （欢迎 Star 追更新、提 Issue 推荐好工具）

这份名单是做 AI 视频工具总结时一条一条核出来的：能查到的官方地址和装法都写在下面，查不到的也老实标出来，不糊弄。

- **先试**：普通人可以先上手
- **看条件**：看设备、费用、许可证和是否还在维护
- **先别碰**：停维、版权或同质化风险高，看看就行

没有哪个工具能一句话生成让所有人都满意的视频。生成越容易，判断越值钱；装一两个真用起来，比收藏一百个强。

## 怎么选（3 秒找到入口）

| 你想做 | 先看哪类 |
| --- | --- |
| 写动画、知识讲解视频 | 写动画 · 代码出片 |
| 剪口播、做自媒体小活 | 剪口播 · 粗剪交接 / 做小活 · 字幕修复 |
| AI 生成镜头、文生视频、图生视频 | 出镜头 · 视频模型 |
| AI 短剧、一键成剧 | 短剧平台 · 无限画布 / 编排 · 一键成片平台 |
| AI 配音、数字人口播 | 配音 · 音乐 · 旁白 / 口型 · 数字人 |

## 装之前先看三件事

1. 地址认准属主。同名仓库不少，下面写了属主的，装的时候对一下，别装错。
2. 看最近更新。半年没动静的，先别往主力流程里放。
3. 商用看许可证。自己玩和拿去卖是两回事，许可证那一页花一分钟看完。

## 写动画 · 代码出片

> 用网页、Remotion、TypeScript 或字幕脚本写出知识讲解与动效视频

**HyperFrames · 网页写动画** · `先试`
- 地址：https://github.com/heygen-com/hyperframes
- 装法：npx skills add heygen-com/hyperframes（前置 Node 22+、Chrome、ffmpeg）
- 一键复制：`npx skills add heygen-com/hyperframes`

**Remotion Skills · 代码合成片** · `先试`
- 地址：https://github.com/remotion-dev/skills
- 装法：npx remotion skills add，无项目时 npx skills add remotion-dev/skills
- 一键复制：`npx remotion skills add`

**Explainer Video · 科普模板** · `先试`
- 地址：https://github.com/doorlessai/explainer-video
- 装法：npx skills add doorlessai/explainer-video（装前先读说明书）
- 一键复制：`npx skills add doorlessai/explainer-video`

**GSAP Skills · 官方动效** · `先试`
- 地址：https://github.com/greensock/gsap-skills
- 装法：npx skills add greensock/gsap-skills
- 一键复制：`npx skills add greensock/gsap-skills`

**adu-motion-video · 模板给稿子** · `看条件`
- 地址：https://github.com/adunext/adu-motion-video
- 装法：git clone https://github.com/adunext/adu-motion-video.git ~/.claude/skills/adu-motion-video
- 一键复制：`git clone https://github.com/adunext/adu-motion-video.git ~/.claude/skills/adu-motion-video`

**video-talkcraft · 口播配画面** · `看条件`
- 地址：https://github.com/Vincentwei1021/video-talkcraft
- 装法：npx skills add Vincentwei1021/video-talkcraft
- 一键复制：`npx skills add Vincentwei1021/video-talkcraft`

**html-video · 网页转MP4** · `看条件`
- 地址：https://github.com/nexu-io/html-video
- 装法：克隆仓库后 pnpm install && pnpm -r build，本地 Studio 渲染 MP4
- 一键复制：`pnpm install && pnpm -r build`

**Motion Canvas · 科普动画** · `看条件`
- 地址：https://github.com/motion-canvas/motion-canvas
- 装法：npm init @motion-canvas@latest 建项目写 TypeScript 动画
- 一键复制：`npm init @motion-canvas@latest`

**douyin-science · 白板知识** · `看条件`
- 地址：https://github.com/Bruce-7/douyin-science-video
- 装法：克隆仓库装为 agent skill，按仓库说明走六个确认点
- 一键复制：`git clone https://github.com/Bruce-7/douyin-science-video.git`

**video-shotcraft · 产品演示** · `看条件`
- 地址：https://github.com/Vincentwei1021/video-shotcraft
- 装法：npx skills add Vincentwei1021/video-shotcraft
- 一键复制：`npx skills add Vincentwei1021/video-shotcraft`

**srt-whiteboard · 字幕白板** · `看条件`
- 地址：https://github.com/geeklee/srt-whiteboard-animation
- 装法：克隆仓库装为 skill，喂 SRT 字幕渲染白板 MP4
- 一键复制：`git clone https://github.com/geeklee/srt-whiteboard-animation.git`

**Papermorph · 课本翻书** · `看条件`
- 地址：https://github.com/DozenTwelve/Papermorph
- 装法：npx skills add DozenTwelve/Papermorph 装为 agent skill
- 一键复制：`npx skills add DozenTwelve/Papermorph`

## 动效 · 3D · 视觉

> 3D 剖面、Blender 流程、图表动画与艺术动效

**Visualize · 3D剖面讲解** · `看条件`
- 地址：https://github.com/Aaryan1524/Visualize
- 装法：npx skills add Aaryan1524/Visualize（需 Node ≥24）
- 一键复制：`npx skills add Aaryan1524/Visualize`

**blender-skills · Blender全流程** · `看条件`
- 地址：https://github.com/EL4CTEO/blender-skills
- 装法：agent 里 /plugin marketplace add EL4CTEO/blender-skills 后安装插件（另有 arjun988 版，装前认准属主）
- 一键复制：`/plugin marketplace add EL4CTEO/blender-skills`

**img2threejs · 图转3D模型** · `看条件`
- 地址：https://github.com/img2threejs/img2threejs
- 装法：npx img2threejs install（需 Node 18+、Git、Python 3.10+）
- 一键复制：`npx img2threejs install`

**Modly · 照片转3D** · `看条件`
- 地址：https://github.com/lightningpixel/modly
- 装法：桌面软件：从 GitHub Releases 下安装包，本地 GPU 跑图生 3D

**Hyper3D · 快速出模型** · `看条件`
- 地址：https://hyper3d.ai
- 装法：网页使用：官网注册用 Rodin 生成 3D 模型，也可走 API/MCP（需 API Key）

**huashu-art-motion · 艺术动效** · `看条件`
- 地址：https://github.com/alchaincyf/huashu-art-motion
- 装法：npx skills add alchaincyf/huashu-art-motion
- 一键复制：`npx skills add alchaincyf/huashu-art-motion`

**anidoodle · 涂鸦自绘** · `看条件`
- 地址：https://github.com/alexgreensh/anidoodle
- 装法：agent 里 /plugin marketplace add alexgreensh/anidoodle 后安装插件
- 一键复制：`/plugin marketplace add alexgreensh/anidoodle`

**TinyCharts · 图表动画** · `看条件`
- 地址：https://april-zhu.com/tinycharts
- 装法：网页/skill：打开站点看 28 种图表样式，按站内说明装 skill

**anatomy · 机器剖面图** · `看条件`
- 地址：https://github.com/wheresryan22/anatomy
- 装法：npx skills add wheresryan22/anatomy -g
- 一键复制：`npx skills add wheresryan22/anatomy -g`

**ManimGX · 数学动画** · `看条件`
- 地址：https://github.com/academa-labs/manimgx
- 装法：克隆仓库按 README 装依赖，Manim 写法 GPU 渲染
- 一键复制：`git clone https://github.com/academa-labs/manimgx.git`

**agent-sprite-forge · 2D精灵图** · `看条件`
- 地址：https://github.com/0x0funky/agent-sprite-forge
- 装法：克隆仓库装为 agent skill，按 README 出精灵图
- 一键复制：`git clone https://github.com/0x0funky/agent-sprite-forge.git`

**scroll-world · 3D镜头运动** · `看条件`
- 地址：https://github.com/oso95/scroll-world
- 装法：克隆仓库装为 agent skill，做滚动式 3D 镜头网页
- 一键复制：`git clone https://github.com/oso95/scroll-world.git`

## 剪口播 · 粗剪交接

> 智能剪口播、生成剪映草稿、时间线交接与录屏美化

**video-use · 智能剪口播** · `看条件`
- 地址：https://github.com/browser-use/video-use
- 装法：git clone https://github.com/browser-use/video-use 再按仓库说明装依赖注册 skill（需自备 ElevenLabs 钥匙）
- 一键复制：`git clone https://github.com/browser-use/video-use`

**ChatCut · 在线剪辑** · `先试`
- 地址：https://chatcut.io
- 装法：网页使用：打开官网注册进网页版剪辑，也可下桌面版

**剪映 · 人工微调** · `先试`
- 地址：https://www.capcut.cn
- 装法：桌面软件：官网下载剪映专业版安装

**Editroom · 剪映替代** · `看条件`
- 地址：https://github.com/robbietilton/Editroom
- 装法：桌面软件：GitHub Releases 下 DMG 拖进应用程序（仅 Apple 芯片 Mac）

**SeeCut · 口播管线** · `看条件`
- 地址：https://github.com/YeJe-cpu/SeeCut
- 装法：克隆仓库按 README 装依赖跑口播剪辑管线
- 一键复制：`git clone https://github.com/YeJe-cpu/SeeCut.git`

**pyJianYingDraft · 生成剪映草稿** · `先试`
- 地址：https://github.com/GuanYixuan/pyJianYingDraft
- 装法：pip install pyJianYingDraft，Python 写脚本生成剪映草稿
- 一键复制：`pip install pyJianYingDraft`

**chengfeng-videocut · 中文口播剪** · `看条件`
- 地址：https://github.com/Agentchengfeng/chengfeng-videocut-skills
- 装法：克隆仓库装为 Codex 插件，另需本地 Runtime 按 README 配置
- 一键复制：`git clone https://github.com/Agentchengfeng/chengfeng-videocut-skills.git`

**buttercut · 自动粗剪** · `看条件`
- 地址：https://github.com/barefootford/buttercut
- 装法：克隆仓库装为 agent skill，粗剪后导出剪辑软件时间线
- 一键复制：`git clone https://github.com/barefootford/buttercut.git`

**cut-director · 镜头剪辑** · `看条件`
- 地址：未核实线索，装前搜仓库名
- 装法：未核实：本地仅清单帖提及，装前在 GitHub 搜 cut-director 核属主与更新
- 一键复制：`cut-director`

**claude-youtube-editor · 长视频剪辑** · `看条件`
- 地址：https://github.com/hassancs91/claude-youtube-editor
- 装法：git clone https://github.com/hassancs91/claude-youtube-editor（需 Claude Code、Python 3.10+、Node 18+、ffmpeg）
- 一键复制：`git clone https://github.com/hassancs91/claude-youtube-editor`

**OpenScreen · 录屏美化** · `看条件`
- 地址：https://github.com/getopenscreen/openscreen
- 装法：桌面软件：GitHub Releases 下安装包（Win/Mac/Linux），官网 getopenscreen.com

**gbro-collage-broll · 拼贴B-roll** · `看条件`
- 地址：https://github.com/pyang5166/gbro-collage-broll
- 装法：克隆仓库装为 agent skill，按三道确认门出拼贴 B-roll
- 一键复制：`git clone https://github.com/pyang5166/gbro-collage-broll.git`

## 做小活 · 字幕修复

> 转码拼接、去静音、字幕对齐、画质修复与人声分离

**ffmpeg-skill · 转码拼接** · `先试`
- 地址：https://github.com/kajisho5/ffmpeg-skill
- 装法：npx ffmpeg-skill setup，自检 npx ffmpeg-skill doctor（装前核仓库名防仿冒）
- 一键复制：`npx ffmpeg-skill setup`

**fal Skills · 云端调用** · `看条件`
- 地址：https://fal.ai
- 装法：网页/API：官网注册拿 API Key，skill 按 fal 官方说明装（生成按量付费）

**auto-editor · 自动去静音** · `先试`
- 地址：https://github.com/WyattBlue/auto-editor
- 装法：pip install auto-editor 后 auto-editor 视频.mp4
- 一键复制：`pip install auto-editor`

**WhisperX · 字幕对齐** · `先试`
- 地址：https://github.com/m-bain/whisperX
- 装法：克隆仓库按 README 装（建议 GPU，说话人分离需额外 token）
- 一键复制：`git clone https://github.com/m-bain/whisperX.git`

**faster-whisper · 本地转写** · `先试`
- 地址：https://github.com/SYSTRAN/faster-whisper
- 装法：pip install faster-whisper 本地转写
- 一键复制：`pip install faster-whisper`

**pysubs2 · 批量字幕** · `看条件`
- 地址：https://github.com/tkarabela/pysubs2
- 装法：pip install pysubs2 批量转/移字幕
- 一键复制：`pip install pysubs2`

**PySceneDetect · 切镜头** · `先试`
- 地址：https://github.com/Breakthrough/PySceneDetect
- 装法：pip install scenedetect 自动切镜头
- 一键复制：`pip install scenedetect`

**Real-ESRGAN · 画质修复** · `看条件`
- 地址：https://github.com/xinntao/Real-ESRGAN
- 装法：克隆仓库按 README 装依赖与模型做超分修复
- 一键复制：`git clone https://github.com/xinntao/Real-ESRGAN.git`

**RIFE · 视频补帧** · `看条件`
- 地址：https://github.com/hzwer/ECCV2022-RIFE
- 装法：克隆仓库按 README 装（实用版 Practical-RIFE 同作者）
- 一键复制：`git clone https://github.com/hzwer/ECCV2022-RIFE.git`

**Demucs · 人声分离** · `看条件`
- 地址：https://github.com/facebookresearch/demucs
- 装法：pip install demucs 分离人声伴奏
- 一键复制：`pip install demucs`

**MMAudio · 画面配音效** · `看条件`
- 地址：https://github.com/hkchengrex/MMAudio
- 装法：克隆仓库按 README 装（Ubuntu、Python 3.9+、PyTorch）
- 一键复制：`git clone https://github.com/hkchengrex/MMAudio.git`

**Captae · 下载素材库** · `看条件`
- 地址：https://github.com/sol1560/Captae
- 装法：桌面软件：从仓库 Releases 下安装包，本地下载建素材库

## 出镜头 · 视频模型

> 文生视频、图生视频、关键帧与镜头提示词模型

**可灵 · 图生视频** · `先试`
- 地址：https://klingai.com
- 装法：网页使用：官网注册登录生成视频

**即梦 Seedance · 短剧镜头** · `先试`
- 地址：https://jimeng.jianying.com
- 装法：网页使用：官网用抖音账号登录生成

**海螺 · 特效镜头** · `看条件`
- 地址：https://hailuoai.com
- 装法：网页使用：官网注册登录生成（海外站 hailuoai.video）

**万相 · 国产镜头** · `看条件`
- 地址：https://tongyi.aliyun.com/wan
- 装法：网页使用：阿里账号登录生成，API 在阿里云百炼

**Vidu · 打斗首尾帧** · `看条件`
- 地址：https://www.vidu.cn
- 装法：网页使用：国内站注册生成（海外站 vidu.com）

**PixVerse · 快速镜头** · `看条件`
- 地址：https://pixverse.ai
- 装法：网页使用：官网注册登录生成

**Liblib · 画面生成** · `看条件`
- 地址：https://www.liblib.art
- 装法：网页使用：官网注册在线生图/跑模型

**Midjourney · 关键帧图** · `看条件`
- 地址：https://www.midjourney.com
- 装法：网页使用：官网订阅后在网页版出图（无官方 API，防第三方仿冒）

**Nano Banana · 2.5D视差** · `看条件`
- 地址：https://github.com/maobao-ai/banana3-25d-parallax
- 装法：克隆该视差 skill 仓库装为 agent skill（Nano Banana 本身是 Google 图像模型，经 Gemini/Flow 使用）
- 一键复制：`git clone https://github.com/maobao-ai/banana3-25d-parallax.git`

**gflow-cli · 调Flow出片** · `看条件`
- 地址：https://github.com/ffroliva/gflow-cli
- 装法：uv tool install gflow-cli，登录自己的 Google Flow 账号出片（非 Google 官方）
- 一键复制：`uv tool install gflow-cli`

**ai-anime-series · 3D动物短剧** · `看条件`
- 地址：https://github.com/10291124jcjc-dotcom/ai-anime-series
- 装法：克隆到 ~/.claude/skills/ai-anime-series（出片另需即梦会员）
- 一键复制：`~/.claude/skills/ai-anime-series`

**seedance-prompt · 镜头提示词** · `看条件`
- 地址：https://github.com/songguoxs/seedance-prompt-skill
- 装法：克隆仓库装为 agent skill，写 Seedance 镜头提示词
- 一键复制：`git clone https://github.com/songguoxs/seedance-prompt-skill.git`

## 短剧平台 · 无限画布

> AI 短剧、漫剧无限画布与自托管成片平台

**TapNow · 短剧平台** · `看条件`
- 地址：https://app.tapnow.media
- 装法：网页使用：打开画布注册登录创作

**LibTV · 短剧平台** · `看条件`
- 地址：https://www.liblib.tv
- 装法：网页使用：官网注册进无限画布创作

**Flova · 短剧平台** · `看条件`
- 地址：https://flova.tv
- 装法：网页使用：官网注册登录，Agent 推进分镜成片（另有 flova.ai 入口，认准官网）

**融光 · 漫剧画布** · `看条件`
- 地址：https://github.com/Stonewuu/ai-fusion-video
- 装法：克隆仓库 docker compose up -d 自托管部署
- 一键复制：`docker compose up -d`

**Drama Studio · 自托管短剧** · `看条件`
- 地址：未核实线索，装前搜仓库名
- 装法：未核实：同名仓库多个，本地描述（改一句台词只动受影响镜头）与搜索到的仓库对不上，装前搜 Drama Studio 短剧 核对
- 一键复制：`Drama Studio 短剧`

**连镜 · 小说拆分镜** · `看条件`
- 地址：未核实线索，装前搜仓库名
- 装法：未核实：本地仅清单提及，装前搜 连镜 小说拆分镜 核官网/仓库
- 一键复制：`连镜 小说拆分镜`

**Toonflow · 漫剧成片** · `看条件`
- 地址：https://github.com/HBAI-Ltd/Toonflow-app
- 装法：桌面软件：从仓库 Releases 下桌面版，或克隆源码本地部署
- 一键复制：`git clone https://github.com/HBAI-Ltd/Toonflow-app.git`

**huobao-drama · 短剧成片** · `看条件`
- 地址：https://github.com/chatfire-AI/huobao-drama
- 装法：克隆仓库按 README 装依赖启动，或下桌面版
- 一键复制：`git clone https://github.com/chatfire-AI/huobao-drama.git`

**Jellyfish · 短剧成片** · `看条件`
- 地址：https://github.com/Forget-C/Jellyfish
- 装法：克隆仓库用 Docker Compose 一键部署
- 一键复制：`Docker Compose 一键部署`

**ArcReel · 短剧成片** · `看条件`
- 地址：https://github.com/ArcReel/ArcReel
- 装法：克隆仓库进 deploy 目录 docker compose up -d 自托管
- 一键复制：`docker compose up -d`

**dramaclaw · 短剧成片** · `看条件`
- 地址：https://github.com/dramaclaw/dramaclaw
- 装法：克隆仓库用 Docker Compose 部署（需自备模型渠道）
- 一键复制：`Docker Compose 部署`

**LocalMiniDrama · 本地短剧** · `看条件`
- 地址：https://github.com/xuanyustudio/LocalMiniDrama
- 装法：桌面软件：从仓库 Releases 下 exe 双击运行，填自己的 API Key

## 配音 · 音乐 · 旁白

> 中文配音、声音复刻、免费旁白与 AI 配乐

**CosyVoice · 中文配音** · `先试`
- 地址：https://github.com/QwenAudio/CosyVoice
- 装法：克隆仓库（--recursive）按 README 装依赖并下载模型权重，本地推理
- 一键复制：`git clone https://github.com/QwenAudio/CosyVoice.git`

**Kokoro · 轻量配音** · `看条件`
- 地址：https://github.com/hexgrad/kokoro
- 装法：pip install kokoro（另装 soundfile、espeak-ng），权重自动下载
- 一键复制：`pip install kokoro`

**IndexTTS2 · 声音复刻** · `看条件`
- 地址：https://github.com/index-tts/index-tts
- 装法：克隆仓库按 README 用 uv 装环境并下载权重，本地推理
- 一键复制：`uv 装环境并下载权重`

**VOXCPM2 · 声音复刻** · `看条件`
- 地址：https://github.com/OpenBMB/VoxCPM
- 装法：pip 装 voxcpm 包或克隆仓库，权重 openbmb/VoxCPM2 自动下载
- 一键复制：`pip 装 voxcpm 包或克隆仓库`

**MiniMax配音 · 低价配音** · `看条件`
- 地址：https://docs.bailian.console.aliyun.com/en/model-studio/minimax-synchronous-speech-synthesis-api
- 装法：阿里云百炼开通后用 DASHSCOPE_API_KEY 调 API（克隆 9.9 元与 04A 价格锚吻合），无本地安装

**Qwen3-TTS · 本地配音** · `看条件`
- 地址：https://github.com/QwenLM/Qwen3-TTS
- 装法：克隆仓库按 README 装依赖并下载 0.6B/1.7B 权重，本地推理
- 一键复制：`git clone https://github.com/QwenLM/Qwen3-TTS.git`

**edge-tts · 免费旁白** · `先试`
- 地址：https://github.com/rany2/edge-tts
- 装法：pip install edge-tts，命令行直接合成（走微软在线服务，需联网）
- 一键复制：`pip install edge-tts`

**ACE-Step · AI音乐** · `看条件`
- 地址：https://github.com/ACE-Music/ACE-Step
- 装法：克隆仓库 pip install -e . 后 acestep 启动本地服务（1.5 版另有 ACE-Step/ACE-Step-1.5）
- 一键复制：`pip install -e . 后 acestep 启动本地服务`

**Suno · 配乐生成** · `看条件`
- 地址：https://suno.com/
- 装法：官网注册在线使用，无官方公开 API、不用本地安装

**ElevenLabs · 英文配音** · `看条件`
- 地址：https://elevenlabs.io/
- 装法：官网注册在线使用或调 API（需付费 key），无本地安装

**mlx-speech · Mac本地语音** · `看条件`
- 地址：https://github.com/appautomaton/mlx-speech
- 装法：Apple Silicon Mac 上 pip install mlx-speech（Python 3.13+），权重首用自动下载
- 一键复制：`pip install mlx-speech`

**千问TTS · 自然语气** · `看条件`
- 地址：https://help.aliyun.com/en/model-studio/non-realtime-tts-user-guide
- 装法：阿里云百炼开通后用 DASHSCOPE_API_KEY 调 Qwen3-TTS/Qwen-Audio-TTS API，无本地安装

## 口型 · 数字人

> 照片驱动、口型同步、数字人口播与动作重定向

**LivePortrait · 照片动起来** · `看条件`
- 地址：https://github.com/KlingAIResearch/LivePortrait
- 装法：克隆仓库按 README 装 requirements 并下载预训练权重，本地推理（旧址 KwaiVGI 已迁移）
- 一键复制：`git clone https://github.com/KlingAIResearch/LivePortrait.git`

**MuseTalk · 口型同步** · `看条件`
- 地址：https://github.com/TMElyralab/MuseTalk
- 装法：克隆仓库按 README 装环境并下载权重，本地推理
- 一键复制：`git clone https://github.com/TMElyralab/MuseTalk.git`

**SadTalker · 数字人口播** · `看条件`
- 地址：https://github.com/OpenTalker/SadTalker
- 装法：克隆仓库按 README 装环境并下载权重，本地推理
- 一键复制：`git clone https://github.com/OpenTalker/SadTalker.git`

**lanshu-presenter · 数字人讲解** · `看条件`
- 地址：https://github.com/cclank/lanshu-create-ai-presenter-video
- 装法：npx skills add 该仓库，或克隆到 ~/.codex/skills/ 下（需 ffmpeg）
- 一键复制：`npx skills add 该仓库`

**Motion2MixamoRig · 动作重定向** · `看条件`
- 地址：https://github.com/MaxLiu22/Motion2MixamoRig
- 装法：GitHub Releases 下 Blender 扩展 zip 在 Blender 内安装，或克隆仓库跑命令行（需自备 SMPL-X 与 Mixamo FBX）
- 一键复制：`git clone https://github.com/MaxLiu22/Motion2MixamoRig.git`

**MOV2RIG · 动作绑定** · `看条件`
- 地址：https://github.com/dextune/mov2rig
- 装法：克隆仓库按 README/SKILL.md 装 Python 环境本地跑（无打包安装器）
- 一键复制：`git clone https://github.com/dextune/mov2rig.git`

## 编排 · 一键成片平台

> 多智能体与全流程一键成片、批量短视频编排工具

**OpenMontage · 全流程编排** · `看条件`
- 地址：https://github.com/OpenMontageInc/OpenMontage
- 装法：克隆仓库按 README 配置 agent 与各模型 key 后本地运行（原 calesthio/OpenMontage）
- 一键复制：`git clone https://github.com/OpenMontageInc/OpenMontage.git`

**OpenFilm · 全流程编辑** · `看条件`
- 地址：https://github.com/openfilm/openfilm
- 装法：npx skills add openfilm/openfilm（需 Node 22.2+、ffmpeg），或下桌面版安装包
- 一键复制：`npx skills add openfilm/openfilm`

**MoneyPrinterTurbo · 一键短视频** · `看条件`
- 地址：https://github.com/harry0703/MoneyPrinterTurbo
- 装法：克隆仓库按 README 用 Python/Docker 部署并配模型 key
- 一键复制：`git clone https://github.com/harry0703/MoneyPrinterTurbo.git`

**ViMax · 多智能体成片** · `看条件`
- 地址：https://github.com/HKUDS/ViMax
- 装法：克隆仓库按 README 装依赖并配模型 key 本地运行
- 一键复制：`git clone https://github.com/HKUDS/ViMax.git`

**short-video-factory · 批量短视频** · `看条件`
- 地址：https://github.com/YILS-LIN/short-video-factory
- 装法：GitHub Releases 下对应系统桌面安装包（Win/Mac/Linux）直接装
- 一键复制：`git clone https://github.com/YILS-LIN/short-video-factory.git`

**FireRed-Storyline · 故事成片** · `看条件`
- 地址：https://github.com/FireRedTeam/FireRed-OpenStoryline
- 装法：npx skills add FireRedTeam/FireRed-OpenStoryline 装 skill，或克隆仓库/Docker 部署
- 一键复制：`npx skills add FireRedTeam/FireRed-OpenStoryline 装 skill`

**BigBanana-Director · AI导演** · `看条件`
- 地址：https://github.com/shuyu-labs/BigBanana-AI-Director
- 装法：克隆仓库 docker-compose up -d 自托管，或用在线版/桌面客户端（仓库只剩文档与 compose、源码已停同步）
- 一键复制：`git clone https://github.com/shuyu-labs/BigBanana-AI-Director.git`

**ai-fusion-video · 融合生成** · `看条件`
- 地址：https://github.com/Stonewuu/ai-fusion-video
- 装法：克隆仓库按 README 用 Docker Compose 部署（MySQL/Redis/前后端）并配模型 key
- 一键复制：`Docker Compose 部署`

**lumenx · 成片平台** · `看条件`
- 地址：https://github.com/alibaba/lumenx
- 装法：克隆仓库按 README 本地部署（桌面打包或 Docker），至少配一个模型 API key
- 一键复制：`git clone https://github.com/alibaba/lumenx.git`

**yumcut · 成片平台** · `看条件`
- 地址：https://github.com/IgorShadurin/app.yumcut.com
- 装法：克隆仓库按 docs/tech.md 自托管部署，或直接用托管版 YumCut.com（商用托管需商业许可）
- 一键复制：`git clone https://github.com/IgorShadurin/app.yumcut.com.git`

**Maestro · 成片平台** · `看条件`
- 地址：https://github.com/Blizaine/Maestro
- 装法：装 Pinokio 后在其中一键安装（本地需 Win/Linux + NVIDIA GPU）
- 一键复制：`git clone https://github.com/Blizaine/Maestro.git`

**splicr · 成片平台** · `看条件`
- 地址：https://github.com/Agions/splicr
- 装法：克隆仓库按其 README 部署（具体安装方式本次未核实到）
- 一键复制：`git clone https://github.com/Agions/splicr.git`

**Generative-Media-Skills · 生成媒体集** · `看条件`
- 地址：https://github.com/SamurAIGPT/Generative-Media-Skills
- 装法：npx skills add SamurAIGPT/Generative-Media-Skills 装到 agent（生成走 muapi.ai，需其 key）
- 一键复制：`npx skills add SamurAIGPT/Generative-Media-Skills 装到 agent`

**claude-code-video-toolkit · 视频工具包** · `看条件`
- 地址：https://github.com/digitalsamba/claude-code-video-toolkit
- 装法：git clone 后 uv sync，再在该目录启动 Claude Code 跑 /setup
- 一键复制：`git clone 后 uv sync`

## 剧本 · 分镜 · 角色

> 编剧、分镜脚本、角色一致性提示词与案例库

**drama-skills · 剧本加分镜** · `看条件`
- 地址：https://github.com/zenstory-ai/drama-skills
- 装法：npx skills add zenstory-ai/drama-skills
- 一键复制：`npx skills add zenstory-ai/drama-skills`

**shuohao-skills · 短剧全流程** · `看条件`
- 地址：https://github.com/eternityspring/shuohao-skills
- 装法：npx skills add eternityspring/shuohao-skills
- 一键复制：`npx skills add eternityspring/shuohao-skills`

**screenwriting-skills · 编剧流程** · `看条件`
- 地址：https://github.com/jtydhr88/screenwriting-skills
- 装法：npx skills add jtydhr88/screenwriting-skills（或克隆到 skills 目录，以 README 为准）
- 一键复制：`npx skills add jtydhr88/screenwriting-skills`

**short-drama-factory · 短剧工厂** · `看条件`
- 地址：https://github.com/lixiaoxiao9888-create/short-drama-factory
- 装法：npx skills add lixiaoxiao9888-create/short-drama-factory（以 README 为准）
- 一键复制：`npx skills add lixiaoxiao9888-create/short-drama-factory`

**Seedance分镜 · 分镜提示词** · `看条件`
- 地址：未核实线索
- 装法：未核实，勿装

**awesome-seedance · 案例库** · `看条件`
- 地址：https://github.com/LearnPrompt/awesome-seedance
- 装法：克隆仓库直接看案例库/模板（skill 部分按 README 装）；另有 ZeroLu/awesome-seedance 同名仓勿混
- 一键复制：`git clone https://github.com/LearnPrompt/awesome-seedance.git`

**make-prompt-seedance2 · 镜头提示词** · `看条件`
- 地址：https://github.com/liangdabiao/make-prompt-seedance2
- 装法：npx skills add liangdabiao/make-prompt-seedance2
- 一键复制：`npx skills add liangdabiao/make-prompt-seedance2`

**higgsfield-prompt · 一致性提示** · `看条件`
- 地址：https://github.com/OSideMedia/higgsfield-ai-prompt-skill
- 装法：git clone 到 ~/.claude/skills/higgsfield（该仓已归档停维、规格为 2026-09 快照）
- 一键复制：`git clone 到 ~/.claude/skills/higgsfield`

**manju-laoli-skill · 漫剧流程** · `看条件`
- 地址：https://github.com/lixiaoxiao9888-create/manju-laoli-skill
- 装法：npx skills add lixiaoxiao9888-create/manju-laoli-skill
- 一键复制：`npx skills add lixiaoxiao9888-create/manju-laoli-skill`

**OnlyShot · 单镜生成** · `看条件`
- 地址：https://github.com/A-cat-with-carrots/OnlyShot-ai-short-drama-skill
- 装法：git clone 到 ~/.claude/skills/ai-short-drama（另需即梦 Dreamina CLI）
- 一键复制：`git clone 到 ~/.claude/skills/ai-short-drama`

**Micro-Drama-Skills · 微短剧集** · `看条件`
- 地址：https://github.com/zhaihao118/Micro-Drama-Skills
- 装法：克隆仓库把 skill 目录放进 agent 的 skills 目录（以 README 为准；2026-02 后未更新）
- 一键复制：`git clone https://github.com/zhaihao118/Micro-Drama-Skills.git`

**infinite-creation · 本地短剧流** · `看条件`
- 地址：https://github.com/SwotAtmk/infinite-creation
- 装法：克隆仓库按 README 本地部署（需本地 ComfyUI + MiniMax H3 + agent）
- 一键复制：`git clone https://github.com/SwotAtmk/infinite-creation.git`

## 拆解 · 学习 · 解说

> 拉片报告、逆向拆制作、解说旁白与复刻质检

**拉片报告 · 逐镜拆解** · `先试`
- 地址：https://github.com/eternityspring/reelbench-skills
- 装法：克隆仓库装其中 video-shots 子技能（需 Node 18+、ffmpeg，无需 key）
- 一键复制：`git clone https://github.com/eternityspring/reelbench-skills.git`

**video-sync · 拉片贴回原片** · `看条件`
- 地址：https://github.com/eternityspring/reelbench-skills
- 装法：克隆仓库装其中 video-sync 子技能（需 Node 18+、ffmpeg；先有 video-shots 的 shots.json）
- 一键复制：`git clone https://github.com/eternityspring/reelbench-skills.git`

**rea-video · 逆向拆制作** · `看条件`
- 地址：https://github.com/JuneYaooo/rea-video
- 装法：npx skills add JuneYaooo/rea-video，或克隆后 bash scripts/install_skill.sh（需 Python 3.10+、ffmpeg）
- 一键复制：`npx skills add JuneYaooo/rea-video`

**video-recap-skills · 解说旁白稿** · `看条件`
- 地址：https://github.com/zenstory-ai/video-recap-skills
- 装法：npx skills add zenstory-ai/video-recap-skills -y -g
- 一键复制：`npx skills add zenstory-ai/video-recap-skills -y -g`

**NarratoAI · 解说成片** · `看条件`
- 地址：https://github.com/linyqh/NarratoAI
- 装法：克隆仓库按 README 用 Python/Docker 部署并配大模型 key
- 一键复制：`git clone https://github.com/linyqh/NarratoAI.git`

**teardown · 拆解分析** · `看条件`
- 地址：https://github.com/elvarofficial/teardown
- 装法：npx skills add elvarofficial/teardown -g -a claude-code（需 Node 20+、ffmpeg）
- 一键复制：`npx skills add elvarofficial/teardown -g -a claude-code`

**factory-skill · 流程拆解** · `看条件`
- 地址：https://github.com/AirsupHQ/factory-skill
- 装法：npx skills add AirsupHQ/factory-skill -g -a claude-code（需 Node 20+）
- 一键复制：`npx skills add AirsupHQ/factory-skill -g -a claude-code`

**capsule-cinema · 复刻配方质检** · `看条件`
- 地址：https://github.com/JuneYaooo/capsule-cinema
- 装法：npx skills add JuneYaooo/capsule-cinema --skill capsule-cinema
- 一键复制：`npx skills add JuneYaooo/capsule-cinema --skill capsule-cinema`

**one-person-studio · 防抽卡流程** · `看条件`
- 地址：未核实线索
- 装法：未核实，勿装

## 发布 · 运营 · 素材

> 多平台整理发布、视频理解分析与本地生成调用

**麦田 Maitian · 多平台整理** · `看条件`
- 地址：https://github.com/CzzzzzzJ/mdldm-maitian
- 装法：克隆仓库 node src/init.mjs 跑安装向导（需 macOS、Node 22.5+、Chrome，另装其发布助手插件）
- 一键复制：`git clone https://github.com/CzzzzzzJ/mdldm-maitian.git`

**GovinHub · 运营工作台** · `看条件`
- 地址：未核实线索
- 装法：未核实，勿装

**comfyui-mcp · 本地生成调用** · `看条件`
- 地址：https://github.com/artokun/comfyui-mcp
- 装法：npx skills add artokun/comfyui-mcp，并按 README 接本地 ComfyUI 的 MCP 服务
- 一键复制：`npx skills add artokun/comfyui-mcp`

**Claude-video-vision · 视频理解** · `看条件`
- 地址：https://github.com/jordanrendric/claude-video-vision
- 装法：Claude Code 内 /plugin marketplace add 该仓库后 /plugin install claude-video-vision
- 一键复制：`git clone https://github.com/jordanrendric/claude-video-vision.git`

**watch-skill · 看视频分析** · `看条件`
- 地址：https://github.com/oxbshw/watch-skill
- 装法：Claude Code 内 /plugin marketplace add oxbshw/watch-skill 后安装，或 pip install watch-skill 装 CLI
- 一键复制：`pip install watch-skill 装 CLI`

**ima2-gen · 图像生成** · `看条件`
- 地址：https://github.com/lidge-jun/ima2-gen
- 装法：npm install -g ima2-gen 后 ima2 setup 登录（仓库疑已改名 lidge-ai/ima2-gen，装前核）
- 一键复制：`npm install -g ima2-gen 后 ima2 setup 登录`

## 先别碰 · 先核再装

> 已停维、版权风险、同质化或未核实线索，先看再决定

**OpenCut · 可用版停维** · `先别碰`
- 地址：https://github.com/OpenCut-app/OpenCut
- 装法：先别装：主仓重写中、可用 classic 版已归档停维，在线版 opencut.app 仍跑 classic

**Popost · 复刻搬运** · `先别碰`
- 地址：https://github.com/PopostAI/popost
- 装法：先别碰复刻搬运；其官方装法 npm install -g popost && popost install，仅登记不推荐
- 一键复制：`npm install -g popost && popost install`

**CreatorHub搬运 · 版权判重** · `先别碰`
- 地址：https://github.com/3441293738/creatorhub
- 装法：先别碰搬运；克隆自托管的 Python+Playwright 面板，仅登记不推荐

**一键复刻爆款 · 版权风险** · `先别碰`
- 地址：未核实线索（非单一产品）
- 装法：不装：这是玩法类别不是某个工具，无官方地址

**图文成片直发 · 同质化** · `先别碰`
- 地址：未核实线索（非单一产品）
- 装法：不装：这是剪映等工具的图文成片直发玩法，无官方地址

**ShortGPT · 已停更** · `先别碰`
- 地址：https://github.com/RayVentura/ShortGPT
- 装法：先别装：已停维近两年，克隆也需自备各模型 key

**MAGI-2引流帖 · 无仓库证据** · `先别碰`
- 地址：未核实线索
- 装法：不装：无仓库证据

**停更未核的 · 先别装** · `先别碰`
- 地址：未核实线索（类别）
- 装法：不装：泛指停更未核项目，无单一官方地址

**viral-topic-distill · 需付费key** · `先别碰`
- 地址：https://github.com/lonely-dance-lab/viral-topic-distill
- 装法：先别碰（需付费 Monid key）；装法 npx skills add lonely-dance-lab/viral-topic-distill -g，仅登记
- 一键复制：`npx skills add lonely-dance-lab/viral-topic-distill -g`

**Theatre.js · 未核先别装** · `先别碰`
- 地址：https://github.com/theatre-js/theatre
- 装法：先核再装：npm 装 @theatre/core（运行时）+ @theatre/studio（编辑器，AGPL-3.0）
- 一键复制：`npm 装 @theatre/core`

**jianying-headless · 未核先别装** · `先别碰`
- 地址：https://github.com/mcncarl/jianying-headless
- 装法：先核再装：克隆后自编译桥接组件，需 Apple Silicon Mac + 匹配版本剪映，非开箱即用

**星数榜单帖 · 热度非能用** · `先别碰`
- 地址：未核实线索（类别）
- 装法：不装：指靠星数榜单选工具的做法，无官方地址

## 持续更新与关注我们

名单核于 2026年12月，会一直持续补充更新；过时、停维、不好用的也会及时标出或移出。

**不想走丢 / 追最新更新：**
- **收藏在线检索版（免登录秒搜）**：https://soycodetrail.top/ai-video
- **豆码涌现学习站主站**：https://soycodetrail.top
- **GitHub Star 追更 / 提 Issue 推荐**：https://github.com/soycodetrail/ai-video-tools-and-skills
- **关注「豆奶与程序猫」**：[小红书](https://www.xiaohongshu.com/search_result?keyword=%E8%B1%86%E5%A5%B6%E4%B8%8E%E7%A8%8B%E5%BA%8F%E7%8C%AB&source=web_search_result_notes) · [抖音](https://www.douyin.com/search/%E8%B1%86%E5%A5%B6%E4%B8%8E%E7%A8%8B%E5%BA%8F%E7%8C%AB?type=user) · [B站](https://search.bilibili.com/upuser?keyword=%E8%B1%86%E5%A5%B6%E4%B8%8E%E7%A8%8B%E5%BA%8F%E7%8C%AB)
- **微信交流**：`beancode2665`（备注「AI视频」）

整理：豆奶与程序猫 · 内容采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans) 许可，转载请注明出处。各工具本身的许可证以其官方仓库为准。
