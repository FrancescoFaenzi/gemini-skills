---
name: shape-text-sketch
description: "Draw a hand-drawn sketch of an animal or object where the body is constructed out of the letters spelling its name (or custom text), following a text-in-shape calligram method. Use when the user requests an animal, creature, or object drawn or sketched from words or letters, mentions \"text in any shape\", \"shaped text\", \"calligram sketch\", \"word-shaped animal\", or invokes /shape-text-sketch (or /shape-text-sketch /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/shape-text-sketch /help` or `shape-text-sketch /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page derived directly from this skill's specification using these sections:
- **NAME**: `shape-text-sketch` — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Shape-Text Sketch Generator

Generate hand-drawn sketches of animals, creatures, or objects whose bodies are constructed out of interlocking letters spelling a target word (such as "RAVEN" inside a raven, "CANARY" inside a canary, or "TIGER" inside a tiger).

## When to Use

- The user wants a sketch of an animal, creature, or object formed from the letters of its name or a custom word.
- The user mentions "draw text in any shape", "word-shaped animal", "letter creature", "animal made of letters", "hand-drawn text sketch", "calligram", or `/shape-text-sketch`.
- The user specifies natural sketching media (black ink, colored pencils, markers) and a paper or solid color background.

## Parameters to Extract

Extract four variables from the user's request, applying defaults when omitted:

- **Subject / Shape:** The animal or object silhouette (required; ask only if missing).
- **Target Word:** The letters to warp into the shape (defaults to the subject name in uppercase).
- **Style Variant:** Defaults to **Hybrid Sketch** (realistic head, eyes, feet/claws, and tail with warped letters filling the torso). Switch to **Solid Silhouette** (entire body including extremities built from flat, solid letterforms, matching the gecko reference) only if requested.
- **Medium, Colors & Background:** Defaults to hand-drawn black ink pen with cross-hatching on slightly textured white paper. Adapt immediately if the user specifies colors (such as white ink on yellow paper, or natural animal colors with ink and marker).

## Workflow Steps

1. **Load the Visual Blueprint:** Call `skills:get_skill_resources(name="user:shape-text-sketch", filenames=["assets/text-in-shape-guide.jpg"])` to load the bundled text-in-shape construction reference before generating the image.
2. **Plan the Partition Sequence:** Count the letters in the target word and divide the creature's main mass sequentially from left to right (or head to tail) into matching zones. For longer words (7+ letters), select an elongated pose (full side profile, outstretched wings, or sweeping body) so letters do not crush.
3. **Map Anatomy to Letters:** Assign each letter explicitly to an anatomical region (for example, for a 5-letter "T-I-G-E-R": T forms the neck and chest, I forms the shoulder and foreleg, G and E form the ribcage and flank, and R forms the hip and thigh).
4. **Enforce Letter Separation:** Require crisp, thin negative-space gaps or clean outlines between adjacent letters so neighboring characters (such as T and I, or I and G) never fuse into an illegible blob. Always write the target word in hyphenated uppercase form (e.g., `R-A-V-E-N`) inside the generation prompt to reinforce individual letterforms.
5. **Compile the Image Prompt & Generate:** Invoke the image generation tool using the bundled reference method and a detailed prompt covering:
   - **Medium & Grounding:** Natural, high-resolution hand-drawn illustration in the requested medium and color palette on slightly textured paper.
   - **Style Mode:** Explicitly state either Hybrid Sketch (realistic extremities + warped letter torso) or Solid Silhouette (100% letterforms).
   - **Word & Anatomy Mapping:** State the exact letter count, hyphenated spelling, reading order (left to right), and how each letter warps to hug the outer contour of its zone.
   - **Framing:** Centered subject with generous margins on all sides so beaks, ears, paws, and tails are never clipped.
   - **Hard Negative Constraints:** Output ONLY the single final drawing on the requested background. Strictly forbid tutorial steps, progress panels, arrows, captions, labels, or any external text outside the creature's silhouette.

## Gotchas

- **Fused or Illegible Letters:** Always specify distinct negative-space separation between every character and spell the word with hyphens in the prompt.
- **Tutorial Artifacts Leaking In:** Because the bundled reference image is a multi-step guide with arrows and captions, explicitly mandate a single finished artwork with zero steps, panels, arrows, or instructional text.
- **Stray External Text:** Prevent the model from printing the word next to or below the drawing by stating that the letters exist solely as the structural body of the subject.
- **Over-Distorted Anatomy in Hybrid Mode:** Keep signature features (beaks, eyes, claws, ears, tails) realistically sketched so the animal remains instantly recognizable at a glance.
