# Visual Companion Brief Template (`--visual`)

Load this reference file only when the user passes `--visual` or explicitly asks for an accompanying image concept or prompt.

Output the brief directly below the thread or reply so it can be pasted straight into `nano-visual-studio` or an image-generation skill without extra editing.

## Brief Template

```text
VISUAL BRIEF (Corporate Satire Companion)
- Format & Aspect Ratio: 16:9 (X feed card) | 1:1 (square carousel) | 4:5 (vertical feed)
- Subject & Pose: [Fictional executive archetype, age/wardrobe/expression - e.g., smug corporate VP giving double thumbs-up or adjusting cufflinks calmly]
- Background Scene: [Office/boardroom/keynote stage showing subtle visual chaos matching the thread's twist - e.g., blinking server lights or stacked binders behind spotless glass]
- Spoof Chart / Visual Gag: [Explicit chart flaw - e.g., Y-axis starts at 98.5%, unlabeled dotted line drawn upward with a thick marker, or fire icon labeled "Q3 Synergy"]
- Overlay Text (max 6 words): "[Exact short deadpan headline, e.g., 'COGNITIVE VELOCITY: +400%*']"
- Footnote Fine Print (optional, 3 to 6 words): "[e.g., '*adjusted for uptime']"
- Visual Style & Lighting: [Clean editorial corporate stock-photo parody, crisp keynote lighting, slight high-contrast satirical polish]
- Negative Constraints: No real company logos, no identifiable living public figures, no photorealistic fake breach/ransom screenshots, no garbled extra text labels
```

## Design Rules

- **Keep it legible on a phone screen:** Limit overlay text to 6 words or fewer plus one tiny asterisk footnote. Dense dashboards kill the punchline.
- **Show the irony visually:** Pair a completely relaxed, triumphant executive expression with one subtle background contradiction that mirrors Post 4 of the thread (never spell out the entire joke on the image).
- **Real-entity safety:** Never include real corporate trademarks, real breach notices, or likenesses of real executives/politicians. Use generic fictional aesthetics and clean geometric spoof charts.
- **Localization:** When `--lang it` is active, write the `Overlay Text` and `Footnote Fine Print` in crisp Italian (*"'RESILIENZA OLISTICA: +340%*'", "'*esclusi i ticket aperti'"*), keeping visual direction cues clear for the image renderer.
- **Handoff note:** When the user asks to actually generate the graphic, pass this brief directly into `nano-visual-studio` (or the active image-generation tool) instead of trying to embed ASCII art.
