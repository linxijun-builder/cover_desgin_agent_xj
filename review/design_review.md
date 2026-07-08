# Design Review

This review checks design quality, not generic image quality.

Run it after each generated cover.

## Scoring

Score each category from 0 to 2:

- `0`: fail
- `1`: acceptable but weak
- `2`: pass

The cover passes when:

- title clarity is 2
- title priority is 2
- reading order is 2
- layout fit is at least 1
- total score is 15 or higher out of 20

## Checklist

### 1. Title Clarity

- Can the title be understood in 3 seconds?
- Is the first line the strongest phrase?
- Is the title concrete rather than abstract?
- Are highlighted words meaningful?
- Is the title readable at phone thumbnail size?

Fail if:

- viewer must read supporting stickers to understand the topic
- the title is split into too many equal parts
- the title is too small or too thin

### 2. Title Priority

- Is the title the first visual read?
- Does any sticker compete with the title?
- Does the background reduce title contrast?
- Does the person overlap important title strokes?

Fail if:

- face, logo, or background object becomes priority 1
- title outline makes the title muddy
- title is hidden by components

### 3. Person Proportion

- Does the person support the message?
- Is the face visible?
- Is the crop intentional?
- Is the outline clean?
- Does the person fit the selected layout ratio?

Fail if:

- person is too large and compresses title
- face is too small to build trust
- body is cut awkwardly

### 4. Background Control

- Does the background explain context without stealing attention?
- Is blur or contrast controlled?
- Are bright objects away from the title?
- Does the background match the content type?

Fail if:

- background is sharper than title area
- background has unrelated visual noise
- brand logos dominate without purpose

### 5. Reading Order

- Does the eye move from title to person to proof?
- Do arrows point in the right direction?
- Are stickers placed after the main read?
- Do selected label assets support the scan path instead of becoming the first read?
- Is there a clear visual center?

Fail if:

- viewer does not know where to look first
- components create circular confusion
- every element has equal weight

### 6. Whitespace

- Is there a protected title safe zone?
- Are edges intentionally padded?
- Is the cover dense without becoming cramped?
- Are small labels away from key title strokes?

Fail if:

- title touches canvas edges unintentionally
- stickers fill all breathing room
- person, title, and background merge together

### 7. Layout Fit

- Does the result follow the selected layout file?
- Are title ratio, person ratio, and background ratio within range?
- Does the layout's visual center remain intact?
- Does the cover preserve the layout's intended use case?

Fail if:

- the result looks like a different layout
- the selected layout weakens the content promise
- core layout ratios are ignored

### 8. Brand Consistency

- Would this cover fit a series?
- Are outline, colors, and stickers consistent?
- Does the emotional tone match the creator brand?
- Are logos used with restraint?
- Do selected Xiaohongshu label assets match the cover's color temperature and density?

Fail if:

- the cover looks like a one-off random poster
- visual vocabulary changes without reason
- brand or product marks feel pasted on

### 9. Click Logic

- Does the cover promise a result, method, or strong contrast?
- Is the pain or benefit visible?
- Does it avoid generic AI buzzwords?
- Would a viewer know why to click now?
- Did exactly 1 Xiaohongshu reference cover guide the design language without being copied?
- Were 1 to 4 label assets used only when they made the click logic faster?

Fail if:

- the cover only says a topic
- it has no clear audience benefit
- the visual drama is unrelated to the content

### 10. Regeneration Decision

If one critical category fails, regenerate.

Critical categories:

- title clarity
- title priority
- reading order
- layout fit

If two non-critical categories fail, regenerate with the same layout.

If layout fit fails because the content does not match the layout, switch layout.

## Regeneration Playbook

### Title Fails

- shorten the title
- increase title area
- reduce sticker count
- add stronger outline
- move person away from title strokes

### Person Fails

- reduce person width
- change crop
- add outline
- rotate pose toward title
- move person to layout-defined zone

### Background Fails

- increase blur
- reduce saturation
- darken or lighten title zone
- remove high-contrast objects
- choose a simpler background category

### Reading Order Fails

- remove decorative components
- add one directional arrow
- group labels near the related title phrase
- create a stronger diagonal between title and face
- reduce Xiaohongshu label assets to the 1 or 2 most useful pieces

### Layout Fit Fails

- reload the selected layout file
- compare ratios
- choose a better layout if content type conflicts
- regenerate prompt with explicit placement constraints

## Output Format

Return the review as:

```text
Review result: pass / fail
Total score:
Critical failures:
Layout fit:
Required changes:
Regeneration decision:
```
