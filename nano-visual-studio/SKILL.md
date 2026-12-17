---
name: nano-visual-studio
description: "Unified single-frame visual generation, technical and data diagramming, social and editorial infographic synthesis, and photo or chart restoration engine. Use when the user asks to visualize text, summarize articles or transcripts into infographics, create technical callout annotations, build 2x2 strategic or SWOT matrices, redraw or annotate charts, design editorial quote cards, restore damaged or blurry photos, or invokes /nano-visual-studio (or /nano-visual-studio /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/nano-visual-studio /help` or `nano-visual-studio /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page derived directly from this skill's specification using these sections:

- **NAME**: `nano-visual-studio` - unified single-frame visual synthesis, diagramming, and photo/chart restoration engine
- **SYNOPSIS**: `/nano-visual-studio [--mode <mode>] [--ratio <16:9|4:5|9:16|1:1>] [--palette <theme|hex>] [--lang <en|it>] [--prompt-only] <text | topic | attachment>`
- **DESCRIPTION**: Consolidates text-to-infographic routing, technical callout annotations, 2x2 strategic matrices, chart redesign with notes, editorial quote cards, and likeness-preserving photo restoration into one single-frame visual studio. Do NOT use for extracting/cloning Style DNA JSON profiles (`image-style-extract` / `image-style-apply`), multi-frame narrative decks (`storyboard-modern-corp`), or word-shaped animal calligrams (`shape-text-sketch`).
- **INPUTS & OPTIONS**: Accepts pasted text, transcripts, data summaries, topics, or attached photos/charts. Auto-selects mode and aspect ratio unless overridden by `--mode` (`schematic`, `minimalist`, `editorial`, `whiteboard`, `cheatsheet`, `timeline`, `annotate`, `matrix`, `chart-remix`, `quote-card`, `restore`), `--ratio`, `--palette`, `--lang`, or `--prompt-only`.
- **WORKFLOW**: 1. Triage input and auto-route to the matching engine and mode. 2. Distill content within strict 3-tier typography and whitespace budgets. 3. Compile a positive-direction Gemini image prompt (with Reference Image 1 locks for image-to-image edits). 4. Generate the image (or output the prompt if `--prompt-only`) and offer single-delta refinement options.
- **EXAMPLES**: Two concrete invocation examples covering text-to-infographic and image-to-image chart/photo elaboration.
- **SEE ALSO**: `image-style-extract`, `image-style-apply`, `storyboard-modern-corp`, `shape-text-sketch`, `diorama-giant-hand-v2`

# Nano Visual Studio

Unified single-frame visual generation, technical and data diagramming, social/editorial infographic synthesis, and photo/chart restoration engine. For extended production prompt templates and worked examples across all 11 modes, load `references/prompt-templates.md` via `skills:get_skill_resources`.

## When to Use

- The user pastes an article, transcript, note, or concept and asks to visualize it or turn it into an infographic, schematic, whiteboard sketch, cheatsheet, or timeline.
- The user asks for an annotated technical illustration or cutaway callout diagram of a real-world object, hardware, or system.
- The user asks for a 2x2 strategic matrix (such as SWOT, risk quadrant, or prioritization grid).
- The user attaches a chart or graph and asks to redraw, modernize, or annotate it with explanatory notes.
- The user asks for a social or editorial quote card with a portrait.
- The user attaches an old, blurry, faded, or damaged photograph and asks to restore or sharpen it.
- The user invokes `/nano-visual-studio`.

## Companion Skill Boundaries

- **Style Cloning:** If the user wants to extract a reusable Style DNA JSON from a reference image or apply an existing Style DNA JSON, delegate to `image-style-extract` and `image-style-apply`.
- **Multi-Frame Decks:** If the user wants a multi-slide or multi-frame corporate storyboard, delegate to `storyboard-modern-corp`.
- **Typographic Calligrams:** If the user wants an animal or object drawn out of the letters of its name, delegate to `shape-text-sketch`.
- **Miniature Diorama Video:** If the user wants a 4-scene miniature diorama video prompt, delegate to `diorama-giant-hand-v2`.

## Steps

### 1. Triage Input & Route to Mode

Inspect the user's input and select the matching engine and mode automatically unless overridden by `--mode`:

- **Attached photo (old, scratched, faded, or blurry)** -> `restore` (Engine 4)
- **Attached chart or data plot** -> `chart-remix` (Engine 2)
- **Real-world object, hardware, or physical/technical system** -> `annotate` (Engine 2)
- **2x2 quadrant, SWOT, or pairwise matrix topic** -> `matrix` (Engine 2)
- **Quote with attribution or speaker portrait** -> `quote-card` (Engine 3)
- **Chronological milestones, dates, or roadmap** -> `timeline` (Engine 1)
- **Long text, transcript, article, or concept summary** -> Route within Engine 1:
  - Default to `minimalist` for clean executive/social takeaways.
  - Select `editorial` when the source combines quantitative metrics with a key pull-quote.
  - Select `schematic` when explaining architecture, causal flows, or system components.
  - Select `whiteboard` when explaining a concept pedagogically or in workshop style.
  - Select `cheatsheet` when summarizing rules, commands, checklists, or dense reference facts.

Infer sensible defaults without asking blocking questions:

- **Aspect Ratio (`--ratio`):** `4:5` for LinkedIn/X social infographics and quote cards; `16:9` for technical schematics, matrices, and charts; `9:16` when the user mentions mobile, Reels/Shorts, or vertical takeaways; preserve native photo ratio for `restore`.
- **Language (`--lang`):** Match the language of the user's prompt or source text unless overridden.
- **Palette (`--palette`):** Default to high-contrast editorial Swiss light (`#FFFFFF` matte canvas, `#111827` ink, `#0F62FE` primary accent) unless domain context or `--palette` specifies otherwise.

### 2. Distill Copy & Enforce Typography Budgets

Dense text causes rendering artifacts in image generation. Before compiling the image prompt, distill the source material into strict typographic tiers:

- **Level 1 Headline:** Maximum 8 words. High-impact, scannable title.
- **Level 2 Section Headers:** Maximum 4 words per block (3 to 5 blocks total).
- **Level 3 Body / Callout Labels:** Maximum 10 words per item.
- **Whitespace Rule:** Reserve at least 30% of the canvas as clean, unobstructed negative space.
- **Exact String Quoting:** Wrap every piece of text to be rendered inside double quotes (`"..."`) in the final prompt so the image model treats it as literal typography rather than scene description.

### 3. Compile Positive-Direction Image Prompt

Construct a cohesive natural-language prompt (120 to 220 words) starting with `"Generate an image of..."` or `"Create an image of..."`:

- **Positive Scene Direction:** Describe layout geometry, surface material, lighting, typography style, and HEX palette positively. Use negative phrasing strictly to prevent rendering defects (`"no watermarks, no overlapping callouts, no gibberish subtext"`).
- **Reference-Role Separation (Image-to-Image):** For `restore` and `chart-remix`, explicitly bind the uploaded image as **Reference Image 1** and separate locked invariants (facial geometry, identity, exact numerical values, axis proportions) from requested upgrades (scratch/blur removal, modern typography, callout badges).
- **Mode Execution Blueprints:**
  - `schematic`: Structured systems diagram with color-coded functional nodes, crisp directional flow arrows, and concise component labels on a clean flat canvas.
  - `minimalist`: Swiss-grid flat editorial infographic on matte `#FFFFFF`, left-aligned bold sans-serif typography, single HEX accent bar, zero decorative gradients or borders, and 3 to 4 scannable blocks.
  - `editorial`: Magazine-grade analytical summary combining a bold headline, 2 to 3 metric callout cards or simplified mini-charts, and a highlighted pull-quote box.
  - `whiteboard`: Realistic studio photograph of a clean dry-erase whiteboard featuring hand-drawn diagrams, four-color marker hierarchy (black, blue, red, green), directional arrows, and legible hand-lettered notes.
  - `cheatsheet`: Modular multi-column quick-reference grid organizing key rules, commands, or concepts into compact cards with crisp header bars.
  - `timeline`: Symmetrical vertical milestone progression with a central axis line, circular node markers, thin horizontal dividers, and concise date-and-event blocks.
  - `annotate`: Clean studio product/cutaway render or technical illustration of the subject with thin, non-crossing leader lines pointing to structural parts and concise, factually accurate callout labels.
  - `matrix`: Clean 2x2 quadrant grid (such as SWOT) with subtle distinct quadrant tints, bold quadrant titles, and 3 to 4 concise bullet points per quadrant (maximum 8 words each).
  - `chart-remix`: Reference Image 1 (Data Lock) redrawn with clean editorial typography, high-contrast color hierarchy, preserved exact axis scales and numbers, and 2 to 3 concise analytical callout badges.
  - `quote-card`: High-contrast editorial graphic card pairing the verbatim quote in bold serif or geometric sans typography, clear speaker attribution, and an art-directed studio portrait (or conceptual emblem if no speaker is depicted).
  - `restore`: Reference Image 1 (Identity and Composition Lock) restored to crisp photographic clarity by removing tears, scratches, grain, compression artifacts, and fading while preserving exact facial structure, expression, age, and scene details.

### 4. Generate & Offer Single-Delta Refinement

- If `--prompt-only` was requested (or image generation is unavailable), output the compiled prompt in a clean copy-paste code block.
- Otherwise, generate the image directly and display the compiled prompt alongside brief refinement suggestions.
- When the user requests follow-up tweaks, issue a **single-variable delta prompt** that locks all unchanged layers (`"Keep the existing layout, color palette, and portrait identical; only change the headline text to..."`).

## Gotchas

- Never leave raw bracketed placeholders like `[ask user ...]` or `[INSERT TEXT]` inside a compiled image prompt.
- Never alter numerical values, percentages, or axis scales when running `chart-remix`.
- Never allow `restore` to beautify, age-shift, or alter the facial geometry of subjects in Reference Image 1.
- Keep rendered text concise; if a transcript has 15 points, synthesize the top 4 to 5 highest-signal takeaways rather than cramming every detail onto one frame.
