# Little Dot · 白龙娘

**A tiny dragon girl for your AI workspace — 一只会认真工作、也会摸鱼的 AI 白龙娘。**

Little Dot is a fan-made, AI-assisted animated companion inspired by a personal AI assistant. She searches with a laptop, dozes when idle, greets you, checks work, and occasionally gets completely stuck (with a tiny strand of drool).

小 Dot 是一个独立的、AI 辅助创作的 Q 版白龙娘智能伙伴。查资料时认真敲键盘，空闲时打瞌睡，工作失败时会白眼、露出小虎牙、流口水。她拥有两只龙角、紫色星瞳、白紫色服装和两个发夹。

![Little Dot: nine animation states](previews/all-states.gif)

[MP4 showcase](previews/all-states.mp4) · [All sprite frames](previews/contact-sheet.png) · [16 gaze directions](previews/look-directions.gif)

## 特性 / Features

- 9 independent animation states / 九种独立动作状态
- 16 clockwise gaze directions with a separate front-facing neutral pose / 十六个视线方向及独立正脸静态帧
- Native transparent RGBA PNG sprite sheet / 原生透明精灵图
- Compatible with the v2 ChatGPT Work companion sprite-sheet layout; successfully validated and created as a custom pet in the author’s account / 已通过 v2 伴侣精灵图验证，并在创作者账号中成功创建自定义伙伴
- No audio, network calls, external assets needed to play the supplied sprites / 精灵图本身不需要音频、网络或外部资源

![Selected states](previews/four-states.png)

## Quick start / 使用方式

1. Download [`assets/spritesheet.png`](assets/spritesheet.png).
2. Use a compatible custom ChatGPT Work companion/pet creation workflow that accepts a v2 sprite sheet. If your client provides a custom pet selector after upload, select Little Dot. Availability and the exact interface may depend on your client/account.
3. For your own sprite renderer, split the image into 192×208 cells in an 8-column, 11-row grid and use [`assets/sprite-layout.json`](assets/sprite-layout.json) as the frame map. The file can also be used as an image asset in another compatible environment.

本项目提供的是精灵图资源，而非可执行客户端、插件、Live2D `.moc3` 模型或官方 OpenAI 产品。请不要将它当作任意网站的通用自动化安装包。

## Animation map / 动作表

| Row | State | Frames | Action |
|---:|---|---:|---|
| 0 | `idle` | 6 | Drowsy breathing / 打瞌睡 |
| 1 | `running-right` | 8 | Run right / 向右跑 |
| 2 | `running-left` | 8 | Run left / 向左跑 |
| 3 | `waving` | 4 | Greeting / 招手 |
| 4 | `jumping` | 5 | Jump and land / 开心跳跃 |
| 5 | `failed` | 8 | Blank eyes, tiny drool / 宕机流口水 |
| 6 | `waiting` | 6 | Wait for input / 等待反馈 |
| 7 | `running` | 6 | Work at laptop / 查询资料 |
| 8 | `review` | 6 | Inspect work / 检查工作 |
| 9 | gaze | 8 | Up → right → down-right |
| 10 | gaze | 8 | Down → left → up-left |

The seventh cell in row 0 (column 6, zero-based) is an optional awake neutral image. All other unused cells are fully transparent.

## Technical details / 技术规格

| Property | Value |
|---|---|
| Format | PNG, RGBA |
| Atlas dimensions | 1536 × 2288 px |
| Cell dimensions | 192 × 208 px |
| Grid | 8 × 11 |
| Frames | 57 state frames + 16 gaze frames + 1 neutral = 74 |
| Version | v2 |

See [制作与质检 / Build & QA](docs/QUALITY.md). The actual encoded file passed platform sprite-sheet preflight and local structure/quality checks. Minor visual differences between some adjacent gaze poses remain documented; the 192×208 cell size is a platform constraint, not a high-definition Live2D renderer.

## About / 声明

This is an independent fan-made character and AI-assisted art project; it is not an official OpenAI or ChatGPT mascot. Product names and recognizable marks remain associated with their respective owners. Nothing here implies endorsement. The project's maintainer will specify any reuse license separately; no third-party marks are licensed by this repository.

欢迎在 Issues 分享实机效果、动作建议或改进想法。Thanks for meeting Little Dot! 🐉
