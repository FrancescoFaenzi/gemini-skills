---
name: image-style-apply
description: "Compile a Style DNA JSON profile and a new subject into a high-fidelity natural-language prompt (or generated image) optimized for Gemini image generation. Use when the user provides a Style DNA JSON and a new subject, asks to apply an extracted style to a new scene, or invokes /image-style-apply (or /image-style-apply /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/image-style-apply /help` or `image-style-apply /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page derived directly from this skill's specification using these sections:
- **NAME**: `image-style-apply` — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# image-style-apply

Translate a "Style DNA" JSON profile (from `image-style-extract`) and a new subject into a dense, high-fidelity natural-language prompt optimized for Gemini's image generation engine.

## When to Use

- The user provides a Style DNA JSON (or references one from earlier in the chat) and a new subject or scene to generate.
- The user wants to recreate an extracted visual style in Gemini image generation.
- The user invokes `/image-style-apply`.

## Steps

1. **Gather inputs.** Confirm you have both the `Style DNA JSON` and the `New Subject` (plus optional aspect ratio like `16:9`, `4:5`, `1:1`, or `9:16`). If either is missing, ask a single brief clarifying question.
2. **Compile into natural visual prose (never raw JSON).** Gemini's image generator responds best to cohesive, descriptive natural language rather than raw JSON keys or comma-stuffed tag lists.
3. **Follow Gemini's high-fidelity prompt structure:**
   - **Explicit generation intent:** Start with "Generate an image of..." or "Create an image of..." so the model triggers image generation cleanly.
   - **Front-load core style identity:** Place the `style_archetype`, `primary_medium`, `linework_and_edges`, and `lighting_and_atmosphere` in the opening sentences.
   - **Layer the scene spatially:** Organize the new subject clearly from background to midground to foreground, integrating the `composition_and_camera` framing and lens terms.
   - **Weave in the 60/30/10 color system:** Assign the dominant, secondary, and accent colors naturally to the new subject's environment, focal elements, and highlights.
   - **Add surface and finish:** Describe the `material_finish` and `imperfections` (grain, paper tooth, halftone, or clean finish) as physical properties of the final artwork.
   - **Reframe `anti_patterns` positively:** Gemini image generation handles positive descriptions much better than negative lists. Convert every item in `anti_patterns` into a positive visual constraint (for example, convert "no 3D shading" into "strictly flat 2D color planes with zero volumetric shading", and "no lens flare" into "clean, flare-free optics").
   - **Specify aspect ratio:** Append the requested aspect ratio at the end if provided (or suggest the best fit for the subject).
4. **Deliver the output.**
   - If the user asked for the prompt only, output the compiled prompt in a clean copy-paste block.
   - If the user asked to generate the image directly and image generation is available, run the compiled prompt to generate the image and also show the compiled prompt so they can iterate.

## Gotchas

- Never copy raw JSON braces, field names, or hex codes into the compiled prompt.
- Do not copy over objects or locations from an earlier reference image; adapt the lighting and color palette purely to the new subject.
- Keep the final prompt tight and vivid (roughly 120-200 words) so every visual directive carries weight without diluting attention.
- If the user wants a small tweak after generation, advise iterating with a targeted follow-up edit (e.g., "warm up the shadows slightly") rather than rewriting the entire prompt from scratch.
