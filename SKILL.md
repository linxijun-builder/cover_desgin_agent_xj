---
name: cover-agent
description: Markdown agent workflow for AI video cover design. Use when an agent must create, review, and iterate a video cover from user content, reference images, layout rules, design-language modules, and reusable visual assets.
---

# Cover Agent Workflow

Run this workflow as an agent procedure. Do not treat this file as a long prompt. Load the referenced modules only when the step requires them.

## Operating Rules

- Use relative paths only.
- Do not ask the user repeated follow-up questions.
- If the user did not provide a full brief, present the complete intake form once.
- After the form is answered, proceed with best judgment.
- Do not copy reference images.
- Learn design language from references, then generate a new cover.
- For Xiaohongshu covers, use the local material folder before generic sticker assets.
- Keep `./SKILL.md` lean; layout-specific rules live in `./layouts/`.
- Keep reusable choices in `./library/`.
- Keep review logic in `./review/design_review.md`.

## Intake Form

Present this form once when required input is missing:

```text
① 上传人物照片：
② 上传内容：
③ 内容类型：AI教程 / Prompt / Agent / 产品设计 / UX / 其它
④ Layout：标题压顶风 / 企业采访风 / 教程清单风 / 手帐风 / 生活方式 / AI自动推荐
⑤ 人物风格：知性熟女 / 商务精英 / 都市白领 / 老师 / 科技达人 / AI推荐
⑥ 服装：米白西装 / 黑西装 / 针织衫 / 衬衫 / 风衣 / AI推荐
⑦ 背景：Apple办公室 / 咖啡馆 / 会议室 / 设计工作室 / 落地窗 / AI推荐
⑧ 配色：粉绿 / 黑黄 / 奶白 / 蓝白 / AI推荐
⑨ 标题：可以留空，AI自动生成
```

Do not ask another question after the user completes the form unless a required source image or asset is unavailable.

## Step01: Study References

Read all available reference images under:

- `./assets/reference/`

For Xiaohongshu cover generation, also read:

- `./小红书skill专用素材/封面参考图/`

Learn:

- title ratio
- person ratio
- font size relationship
- whitespace
- color relationship
- reading order
- visual center
- UI density
- component rhythm

Do not copy:

- exact composition
- exact titles
- exact faces
- exact stickers
- exact brands

Selection rule:

- Select exactly 1 cover reference image for each generated cover.
- Use the selected reference to learn composition, title scale, person scale, color relationship, sticker density, and reading order.
- Do not combine multiple reference covers into one design unless the user explicitly asks for a hybrid.
- Do not copy the selected reference's exact title, face, brand, logo, or composition.

Output an internal design-language summary before generation.

## Step02: Load Design Language

Read:

- `./library/design_language.md`

Use it as the global design standard for every layout.

## Step03: Choose Layout

Read available files under:

- `./layouts/`

Use the user's selected layout when provided.

If the user chose `AI自动推荐`, select by content intent:

- AI tutorial, prompt tutorial, workflow teaching: `./layouts/layout03.md`
- Agent framework, AI product, tool comparison: `./layouts/layout01.md` or `./layouts/layout03.md`
- founder, interview, opinion, B2B: `./layouts/layout02.md`
- note-taking, thinking, personal method: `./layouts/layout04.md`
- productivity, creator life, app review, softer lifestyle: `./layouts/layout05.md`

If two layouts are plausible, choose the one that makes the title readable in 3 seconds.

## Step04: Compose Library Modules

Read:

- `./library/title.md`
- `./library/pose.md`
- `./library/background.md`
- `./library/clothing.md`
- `./library/color.md`
- `./library/typography.md`
- `./library/component.md`

Combine choices according to:

- content type
- selected layout
- uploaded person photo
- title intent
- background category
- color mode
- reading order

## Step05: Select Assets

Read available assets under:

- `./assets/stickers/`
- `./assets/background/`
- `./assets/logos/`

For Xiaohongshu cover generation, also read:

- `./小红书skill专用素材/标签素材/`

Randomly combine eligible visual components:

- arrows
- capsules
- sticky notes
- labels
- emoji
- ratings
- logos
- badges
- bubbles
- tape

Xiaohongshu label material rule:

- Select 1 to 4 label material assets for each generated cover.
- Choose by semantic fit and visual rhythm, not by file name order.
- The 1 to 4 selected label assets count toward the selected layout's component limit.
- Use label assets as visible design components when the image tool supports references; otherwise describe their visual role in the prompt.
- Resize, rotate, recolor, or crop label assets only to support reading order.
- Remove any selected label asset that weakens title clarity or covers the face.

Respect the selected layout's maximum component count. If a layout defines fewer components, the layout wins.

## Step06: Generate Complete Prompt

Generate a complete image-generation prompt with this structure:

```text
Cover goal:
User content:
Content type:
Selected layout:
Canvas ratio:
Title:
Title placement:
Person placement:
Pose:
Clothing:
Background:
Color system:
Typography:
Stickers and components:
Selected Xiaohongshu reference:
Selected label assets:
Reading order:
Whitespace:
Design language:
Quality constraints:
```

Also generate:

```text
Negative prompt:
```

The prompt must be specific enough for GPT Image or another image model, but it must remain generated from modular rules, not copied from one long preset.

## Step07: Generate Image

Call GPT Image or the available image-generation tool with:

- final prompt
- negative prompt
- uploaded person reference when available
- selected Xiaohongshu cover reference when generating a Xiaohongshu cover
- 1 to 4 selected Xiaohongshu label material assets when available
- selected background or sticker assets when available

Recommended output ratio:

- default: `3:4`
- optional: `4:3`
- optional: `16:9`

Generate `3:4` first unless the user requested another ratio.

## Step08: Review And Iterate

Read:

- `./review/design_review.md`

Review the generated image for design quality:

- title clarity
- title priority
- person proportion
- background control
- reading order
- visual center
- whitespace
- layout fit
- brand consistency
- whether exactly 1 Xiaohongshu reference guided the cover
- whether 1 to 4 label assets were used without breaking hierarchy

If review fails:

1. Identify the failed rule.
2. Decide whether to keep the same layout or switch layout.
3. Regenerate the prompt.
4. Regenerate the image.
5. Review again.

Stop after the first passing cover or after three failed attempts. If all attempts fail, return the best result with the failed checklist items.

## Minimal Layout Contract

Every layout file must include:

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

## Extension Policy

To add `layout06`:

1. Create `./layouts/layout06.md`.
2. Create `./assets/reference/layout06/`.
3. Keep the same layout contract.
4. Do not rewrite this workflow unless the global process changes.
