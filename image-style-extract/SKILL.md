---
name: image-style-extract
description: "Extract the transferable visual style of any attached image into a content-agnostic Style DNA JSON profile optimized for high-fidelity recreation in Gemini image generation. Use when the user attaches an image and asks to extract its style, reverse-engineer its aesthetic, create a style JSON, or invokes /image-style-extract (or /image-style-extract /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/image-style-extract /help` or `image-style-extract /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page derived directly from this skill's specification using these sections:
- **NAME**: `image-style-extract` — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# image-style-extract

Extract a reference image's visual identity into a structured, content-agnostic "Style DNA" JSON profile designed for maximum fidelity when applied by `image-style-apply` in Gemini image generation.

## When to Use

- The user attaches an image and asks to extract, analyze, or save its visual style.
- The user wants a reusable JSON style profile to recreate an aesthetic on new subjects.
- The user invokes `/image-style-extract`.

## Steps

1. **Inspect the attached image purely for style, ignoring subject matter.** Identify the medium, rendering technique, lighting geometry, color distribution, camera optics, and surface texture.
2. **Enforce zero subject leakage.** Strip out all objects, people, clothing, locations, or literal text content from the original image. Describe only transferable visual properties so the JSON can be applied cleanly to any unrelated subject.
3. **Convert colors into descriptive names with 60/30/10 ratios.** Image generators ignore raw hex codes. Use precise, evocative color names paired with finish, saturation, and approximate area coverage (e.g., "muted oxidized teal with matte finish").
4. **Prioritize high-impact visual drivers.** Give the most detail to `medium_and_rendering` and `lighting_and_atmosphere`, as these carry the majority of visual fidelity in Gemini image generation.
5. **Capture both positive anchors and negative guardrails.** Explicitly list `anti_patterns` (visual traits that are absent and would break the style if introduced) so the companion `image-style-apply` skill can translate them into positive scene constraints.
6. **Output ONLY valid JSON matching the schema below inside a single fenced code block.**

```json
{
  "style_archetype": "2-5 word summary of core medium and aesthetic (e.g., '1970s risograph editorial illustration')",
  "medium_and_rendering": {
    "primary_medium": "e.g., 35mm analog film photography, digital vector, oil impasto, cel-shaded 2D",
    "linework_and_edges": "e.g., crisp uniform ink outlines, soft feathered edges, lineless color blocking",
    "detail_density": "e.g., minimalist flat shapes, hyper-detailed micro-textures"
  },
  "lighting_and_atmosphere": {
    "light_source": "Direction, quality, and motivation (e.g., harsh directional top-left sunlight, soft diffuse overcast)",
    "contrast_and_shadows": "e.g., deep crushed blacks with hard shadow edges, low-contrast pastel shadows",
    "atmospheric_effects": "e.g., subtle halation, volumetric haze, crisp air with zero bloom"
  },
  "color_system": {
    "dominant_60_percent": "Descriptive color name + saturation/finish",
    "secondary_30_percent": "Descriptive color name + saturation/finish",
    "accent_10_percent": "Descriptive color name + saturation/finish",
    "color_harmony": "e.g., split-complementary, muted analogous, duotone",
    "grading_and_tint": "e.g., warm sepia shadow tint, cool cyan highlights"
  },
  "composition_and_camera": {
    "framing_tendency": "e.g., symmetrical centered, dynamic low-angle rule of thirds, isometric orthographic",
    "depth_of_field": "e.g., razor-thin bokeh, infinite flat focus",
    "lens_characteristics": "e.g., 85mm portrait compression, 24mm wide-angle perspective, non-photographic flat plane"
  },
  "surface_and_texture": {
    "material_finish": "e.g., matte toothy paper grain, glossy lacquer sheen, weathered canvas",
    "imperfections": "e.g., halftone dot matrix, fine 400-ISO film grain, subtle chromatic aberration, clinical clean"
  },
  "typography_if_present": {
    "has_text": false,
    "style": "null if absent; otherwise font classification, weight, kerning, and surface integration"
  },
  "anti_patterns": [
    "4-6 specific visual traits that are ABSENT and would break this style (e.g., 'photorealistic skin pores', 'glossy 3D gradients', 'lens flare')"
  ]
}
```

## Gotchas

- Never leak original objects or scenery into lighting or texture fields (write "wet reflective surfaces" only if it is a core style trait, not because the reference happened to be a rainy street).
- Do not include hex codes (`#FFFFFF`), camera brand buzzwords without visual meaning, or vague filler like "masterpiece" or "8K".
- If no image is attached, ask the user to upload or attach the reference image before generating the JSON.
