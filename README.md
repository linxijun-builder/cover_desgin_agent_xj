# Cover Agent

Cover Agent is an open Markdown agent framework for AI video cover design.

It is not a single prompt and not an image generator wrapper. It is a modular operating system for agents that need to create high-click, human-centered video covers from references, layout rules, design libraries, and review loops.

Target readers:

- ChatGPT
- Codex
- Claude
- Gemini
- Any agent that can read a GitHub repository

## What It Solves

Most AI cover workflows fail because the prompt mixes too many jobs:

- learning visual references
- choosing a layout
- writing title copy
- placing the person
- selecting background and stickers
- generating an image
- reviewing the design

Cover Agent separates those jobs into Markdown modules. The user forks the repository, adds reference images and assets, then asks an AI agent to run `./SKILL.md`.

## Project Structure

```text
cover-agent/
├── README.md
├── SKILL.md
├── layouts/
│   ├── layout01.md
│   ├── layout02.md
│   ├── layout03.md
│   ├── layout04.md
│   └── layout05.md
├── library/
│   ├── title.md
│   ├── pose.md
│   ├── clothing.md
│   ├── background.md
│   ├── color.md
│   ├── typography.md
│   ├── component.md
│   └── design_language.md
├── review/
│   └── design_review.md
└── assets/
    ├── reference/
    │   ├── layout01/
    │   ├── layout02/
    │   ├── layout03/
    │   ├── layout04/
    │   └── layout05/
    ├── stickers/
    │   ├── arrow/
    │   ├── badge/
    │   ├── bubble/
    │   ├── emoji/
    │   ├── tape/
    │   └── label/
    ├── background/
    │   ├── office/
    │   ├── meeting/
    │   ├── coffee/
    │   └── apple/
    └── logos/
```

Xiaohongshu-specific materials live inside this repository:

```text
小红书skill专用素材/
├── 封面参考图/
└── 标签素材/
```

## Installation

1. Fork this repository.
2. Clone your fork.
3. Add reference covers to `./assets/reference/`.
4. Add reusable stickers, backgrounds, and logos to `./assets/`.
5. For Xiaohongshu covers, add or keep materials in `./小红书skill专用素材/封面参考图/` and `./小红书skill专用素材/标签素材/`.
6. Ask your AI agent to read `./SKILL.md` and follow the workflow.

No package manager is required. All operating instructions are Markdown.

## Usage

Give the agent one complete form instead of a chain of questions:

```text
① 上传人物照片：已上传
② 上传内容：我要做一期关于 AI Agent 工作流的视频
③ 内容类型：Agent
④ Layout：AI自动推荐
⑤ 人物风格：科技达人
⑥ 服装：米白西装
⑦ 背景：Apple办公室
⑧ 配色：粉绿
⑨ 标题：留空，AI自动生成
```

Then instruct the agent:

```text
Read ./SKILL.md and run Cover Agent.
Use the submitted form as the only user input.
Do not ask follow-up questions unless required assets are missing.
```

## GitHub Directory Guide

- `./SKILL.md` is the entry workflow.
- `./layouts/` contains layout-specific operating manuals.
- `./library/` contains reusable design modules.
- `./review/` contains design review rules and regeneration logic.
- `./assets/reference/` stores example covers for visual learning.
- `./assets/stickers/` stores reusable sticker assets.
- `./assets/background/` stores reusable background assets.
- `./assets/logos/` stores brand or product logo assets.
- `./小红书skill专用素材/封面参考图/` stores Xiaohongshu cover references.
- `./小红书skill专用素材/标签素材/` stores Xiaohongshu label materials.

## Asset Placement

Place images in the directory that describes how they should be used.

- Reference cover examples go in `./assets/reference/layout01/` through `./assets/reference/layout05/`.
- Arrows go in `./assets/stickers/arrow/`.
- Badges go in `./assets/stickers/badge/`.
- Speech bubbles go in `./assets/stickers/bubble/`.
- Emojis go in `./assets/stickers/emoji/`.
- Tape strips go in `./assets/stickers/tape/`.
- Labels go in `./assets/stickers/label/`.
- Office backgrounds go in `./assets/background/office/`.
- Meeting backgrounds go in `./assets/background/meeting/`.
- Coffee shop backgrounds go in `./assets/background/coffee/`.
- Apple-style workspaces go in `./assets/background/apple/`.
- Product or platform logos go in `./assets/logos/`.
- Xiaohongshu reference covers go in `./小红书skill专用素材/封面参考图/`.
- Xiaohongshu label assets go in `./小红书skill专用素材/标签素材/`.

## Xiaohongshu Material Rule

For each generated Xiaohongshu cover:

- Select exactly 1 reference cover from `./小红书skill专用素材/封面参考图/`.
- Learn its title ratio, person ratio, color relationship, reading order, whitespace, and sticker density.
- Do not copy the reference cover's exact title, face, brand, logo, or composition.
- Select 1 to 4 label assets from `./小红书skill专用素材/标签素材/`.
- Use label assets as visible components only when they support the title-first reading order.
- Count those 1 to 4 label assets inside the layout's component limit.
- Remove a label asset if it competes with the title or covers the face.

File names should be descriptive:

```text
ai-agent-green-badge-01.png
whiteboard-meeting-room-wide-01.jpg
apple-office-window-soft-light-01.jpg
layout03-checklist-reference-01.png
```

## Layout Guide

The first five layouts are:

- `./layouts/layout01.md`: Title Press Top. For large title-first covers.
- `./layouts/layout02.md`: Corporate Interview. For founder, expert, meeting, or business content.
- `./layouts/layout03.md`: Tutorial Checklist. For step-by-step, AI tutorial, prompt, and workflow content.
- `./layouts/layout04.md`: Notebook Collage. For hand-drawn, scrapbook, thinking-note, or knowledge-card covers.
- `./layouts/layout05.md`: Lifestyle Workspace. For softer productivity, creator life, app review, and day-in-workflow content.

Each layout includes:

- applicable scenarios
- reading order
- visual center
- title ratio
- person ratio
- background ratio
- typography rules
- UI rules
- whitespace rules
- prompt block
- negative prompt block
- review checklist

## Add A New Layout

1. Copy an existing layout file.
2. Rename it as `./layouts/layout06.md`.
3. Add reference images to `./assets/reference/layout06/`.
4. Keep the same section structure.
5. Define layout-specific rules instead of changing `./SKILL.md`.
6. Add a one-line summary to this README.

The main workflow loads available layout files dynamically. It should not need structural edits for every new layout.

## Add New Assets

1. Put the asset in the closest matching folder under `./assets/`.
2. Use descriptive file names.
3. Avoid embedding private credentials or unlicensed materials.
4. Add a short note in the relevant folder README if the asset has usage limits.
5. Let the agent select assets by intent, not by hard-coded file names.

## Contribution Guide

Pull requests should preserve the modular structure.

Good contributions:

- new layout files
- stronger review checklist rules
- better design language definitions
- new sticker categories
- new reference examples
- clearer asset naming conventions

Avoid:

- moving all instructions into `./SKILL.md`
- adding long monolithic prompts
- hard-coding GitHub URLs
- storing secrets, license keys, or private assets
- making layout rules depend on one specific image generation model

## License

MIT. See [LICENSE](LICENSE).
