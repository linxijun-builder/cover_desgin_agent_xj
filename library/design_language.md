# Design Language

This file defines the global design language for Cover Agent. It teaches agents how to reason about video cover design rather than how to copy any one reference image.

## Core Principle

A successful cover is not a pretty picture. It is a fast-reading visual argument.

The viewer should understand these in order:

1. What is the content about?
2. Why should I care now?
3. Who is speaking?
4. What emotional style does this content promise?

## Reading Order

Default reading order:

1. Main title
2. Face or body
3. Proof sticker or category label
4. Secondary supporting text
5. Background context

The title must be readable before the viewer studies the person.

## Title Hierarchy

- Main title gets priority 1.
- Person gets priority 2.
- Stickers get priority 3.
- Background gets priority 4.
- Texture gets priority 5.

The title should usually occupy 45% to 65% of the canvas height in title-first layouts, and 25% to 40% in interview or lifestyle layouts.

## Person Ratio

The person should support the title, not defeat it.

- Strong title-first covers: person width 34% to 46%.
- Interview covers: person width 38% to 54%.
- Checklist covers: person width 28% to 42%.
- Notebook collage covers: person width 24% to 38%.
- Lifestyle covers: person width 32% to 48%.

The face should remain visible, expressive, and cleanly separated from the background.

## Visual Center

The visual center is the point the eye lands on after reading the first title phrase.

Good visual centers:

- title block and face overlap diagonally
- face looks toward the title
- arrow points from supporting proof to title
- sticker frames the key benefit

Bad visual centers:

- background object brighter than title
- title split into equal-weight fragments
- stickers competing with face
- face too large and cutting off the title

## Whitespace

Whitespace is not empty space. It is reading infrastructure.

Rules:

- Keep an intentional title safe zone.
- Keep edge padding consistent.
- Do not place tiny stickers in the title safe zone.
- Avoid equal spacing everywhere; create one dominant area and one supporting area.
- If the cover feels crowded, remove components before reducing title size.

## UI Density

Cover Agent uses high-density components only when they improve comprehension.

Allowed:

- arrows that guide reading
- tags that classify the content
- checkmarks that imply steps
- badges that signal proof or ranking
- sticky notes that create a knowledge-work mood

Avoid:

- decorative components with no semantic job
- more than two competing badge styles
- tiny unreadable text
- random tech symbols without content meaning

## Xiaohongshu Reference And Label Protocol

For Xiaohongshu cover generation, read:

- `./小红书skill专用素材/封面参考图/`
- `./小红书skill专用素材/标签素材/`

Use exactly 1 reference cover per generated cover.

The selected reference cover teaches:

- title size
- title line count
- title-to-face distance
- person crop ratio
- sticker density
- background quietness
- color contrast
- edge padding
- first-read path

The selected reference cover must not be copied. Abstract the system behind it, then create a new cover for the user's content.

Use 1 to 4 label assets per generated Xiaohongshu cover.

Label assets should:

- support the title-first reading path
- add proof, category, urgency, or emotional speed
- sit outside the most important title strokes
- avoid covering eyes, mouth, or hands
- match the selected layout's component density

If a label asset looks visually attractive but does not help the viewer understand the cover faster, do not use it.

## Color Relationship

Use color as a hierarchy system.

Recommended structure:

- base color: controls background mood
- title color: highest contrast
- accent color: highlights one or two words
- sticker color: secondary attraction
- outline color: separates person and text

Avoid one-hue covers unless the layout intentionally demands restraint.

## Click Logic

The cover should answer:

- What result can I get?
- What pain does this solve?
- What is surprising or specific?
- Why is this not generic advice?

Title copy should prefer:

- concrete outcome
- clear object
- useful contrast
- immediate benefit

Weak:

- "AI Tips"
- "Useful Tools"
- "Productivity"

Stronger:

- "AI帮你把重复工作接走"
- "3步搭一个视频封面Agent"
- "别再手写Prompt了"

## Brand Consistency

All generated covers in a series should share:

- title block logic
- outline thickness
- sticker vocabulary
- color temperature
- face treatment
- spacing rhythm

Do not force every cover into the same layout. Consistency comes from design language, not identical composition.

## Reference Learning Protocol

When new reference images are added to `./assets/reference/` or `./小红书skill专用素材/封面参考图/`, learn these properties:

- title area percentage
- title line count
- dominant word size
- supporting word size
- person area percentage
- person crop position
- face direction
- background blur level
- sticker count
- sticker role
- color contrast
- edge padding
- reading direction
- emotional tone

Summarize the pattern. Do not replicate the exact reference.

## Failure Signals

A generated cover fails the design language when:

- the title is not readable in 3 seconds
- the person dominates the content promise
- the background has higher contrast than the title
- sticker count creates noise
- the cover has no clear first read
- the style looks like a generic poster instead of a clickable video cover
- all elements are centered with no visual hierarchy
