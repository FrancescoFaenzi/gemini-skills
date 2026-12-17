---
name: diorama-giant-hand-v2
description: "Generates ultra-photorealistic 9:16 miniature diorama video prompts featuring a giant realistic human hand interacting with a handcrafted physical world. Activates when the user invokes /diorama-giant-hand-v2 (or /diorama-giant-hand-v2 /help), asks to create a miniature diorama video, tilt-shift rescue video, or giant-hand miniature scene, or wants to activate video creation mode for a miniature story. Always asks the user for the story concept first before compiling the 4-scene prompt."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/diorama-giant-hand-v2 /help` or `diorama-giant-hand-v2 /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page derived directly from this skill's specification using these sections:
- **NAME**: `diorama-giant-hand-v2` — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Diorama Giant Hand Video Prompt Generator

Generates ultra-photorealistic, 9:16 vertical, 10-second, 4K miniature diorama video prompts in which a giant realistic human hand interacts with a tiny handcrafted physical world. Separates hardcoded visual physics, material craft rules, and 4-beat pacing logic from the user's narrative by interactively gathering the story first.

## When to Use

- The user invokes `/diorama-giant-hand-v2` or asks to use the `diorama-giant-hand-v2` skill.
- The user asks to create a miniature diorama video, tilt-shift rescue scene, or giant-hand miniature video.
- The user wants a 9:16 vertical video prompt combining 1:87 handcrafted scale models with a real human hand.

## Workflow

### Step 1: Interactive Story Elicitation (Mandatory Pause)

Never invent a predefined story when the skill is triggered without one. If the user has not yet provided a story concept, pause and ask 3 concise, targeted questions to lock in the 4-act arc:

1. **Miniature World and Setting:** What is the handcrafted miniature environment? *(e.g., an alpine ski village, a rainy cobblestone harbor, a canyon railway bridge)*
2. **The Inciting Crisis:** What sudden danger or problem threatens the tiny figures? *(e.g., a snow avalanche, a rising flash flood, a collapsing wooden trestle)*
3. **The Giant Hand's Intervention and Payoff:** How does the giant realistic human hand step in to help, and what is the heartwarming final moment?

#### Handling Partial Inputs

- If the user provides **no story**, wait for their answers before generating any prompt.
- If the user provides **all 3 elements**, skip directly to Step 2.
- If the user provides **only 1 or 2 elements** (for example, just a setting or a 1-line idea), briefly propose the missing beats in 2 lines and ask them to confirm or tweak before compiling, unless they explicitly tell you to fill in the rest.

### Step 2: Material Translation and 10-Second Pacing Guardrails

Before assembling the prompt, apply these three quality guardrails to the user's story so AI video generators render coherent, photorealistic physical miniatures:

1. **Physical Craft Material Translation:** Translate every user element into tangible scale-model materials so the video model never drifts into CGI or cartoon rendering:
   - *Water, waves, rain, rivers:* Glossy poured epoxy resin, real dynamic micro-water droplets, fine sea-spray mist, wet dark slate rocks.
   - *Fire, explosions, smoke, clouds:* Warm flickering micro-LEDs under translucent amber resin, teased cotton-wool smoke plumes, dry-ice vapor.
   - *Snow, sand, terrain:* Fine baking-soda snowdrifts, damp kinetic sand, sifted cork bark, static-grass tufts, weathered plaster cliffs.
   - *Buildings, vehicles, props:* Hand-painted balsa wood, etched brass railings, miniature 1:87 scale figurines with visible brush-painted clothing texture.
2. **10-Second Action Compression:** Four scenes inside 10 seconds give roughly 2.5 seconds per beat. Restrict each scene to **one single physical micro-action** and enforce **continuous single-take macro camera motion** (such as a smooth slow push-in with subtle tilt-shift focus pull) to prevent jump-cut morphing.
3. **Macro Scale Contrast:** Anchor every scene in physical scale contrast between the tiny handcrafted miniatures and the giant real human hand (visible skin texture, pores, knuckle creases, fingerprints, natural weight, and realistic physical contact with water droplets, sand, or foliage).

### Step 3: Output and Tool Routing

1. **Check Active Tools First:** If a video-generation tool is available in your active tool list, call it directly with the compiled prompt.
2. **Standard Prompt Delivery (When No Video Tool Is Attached):** Never falsely claim to flip a native UI switch. Instead, inform the user that the prompt is ready and provide **both** formats below so they can paste it into any generator (such as selecting "Create video" / Veo in Gemini, Flow, Sora, Runway, or Kling):
   - **Format A (Structured JSON):** Exact JSON schema matching the master template.
   - **Format B (Copy-Ready Plain Text):** The identical prompt string unwrapped for single-box video generators.

#### Master Prompt Template

```json
{
  "prompt": "Ultra-photorealistic cinematic miniature diorama video, 9:16 vertical, 10 seconds, 4K. A handcrafted miniature [SETTING_AND_HANDCRAFTED_MATERIALS]. Scene 1: [SCENE_1_SETUP - single micro-action introducing tiny figures and escalating physical danger]. Scene 2: [SCENE_2_CLIMAX_AND_HAND_INTERVENTION - danger peaks just as a giant realistic human hand enters the frame and gently intervenes]. Scene 3: [SCENE_3_RESOLUTION_AND_REACTION - the giant hand carefully places or assists the tiny figures to safety while miniature onlookers watch in awe]. Scene 4: [SCENE_4_EMOTIONAL_PAYOFF - atmospheric shift to warm golden lighting as the giant hand completes a gentle finishing gesture and the tiny crowd cheers]. Macro photography, tilt-shift lens, shallow depth of field, seamless single-take camera push-in, realistic human skin texture, dynamic water droplets or fine particles, detailed miniature architecture, natural physics, emotional cinematic lighting. Everything must look like a real handcrafted physical model with believable scale and seamless transitions. No text, logos, watermark, cartoon or CGI look."
}
```

## Example Output

**User Input:** "An alpine ski village hit by a snow avalanche; the giant hand shields a tiny skier and clears the path."

**Compiled JSON Output:**

```json
{
  "prompt": "Ultra-photorealistic cinematic miniature diorama video, 9:16 vertical, 10 seconds, 4K. A handcrafted miniature alpine ski village built from painted balsa wood chalets, micro-LED warm window lights, static-grass pine trees, and fine baking-soda snow slopes. Scene 1: Tiny skiers on a steep snowy ridge freeze and point upward in panic as a massive wall of powdery snow breaks loose and thunders down toward a lone miniature skier below. Scene 2: The cascading snow surge engulfs the slope just as a giant realistic human hand plunges down into the snowpack, cupping its palm as a protective shield around the tiny skier. Scene 3: The giant hand gently lifts the snow-dusted skier onto the cleared wooden chalet terrace while miniature villagers rush out and watch in awe. Scene 4: Swirling snow dust settles into warm golden sunset light; the giant hand uses one fingertip to gently smooth a clear ski trail beside the skier as the tiny crowd cheers. Macro photography, tilt-shift lens, shallow depth of field, seamless single-take camera push-in, realistic human skin texture, fine airborne snow particles, detailed miniature architecture, natural physics, emotional cinematic lighting. Everything must look like a real handcrafted physical model with believable scale and seamless transitions. No text, logos, watermark, cartoon or CGI look."
}
```

## Gotchas

- **Never skip Step 1 on a bare trigger:** Always ask the 3 story questions first unless the user already gave a story.
- **One micro-action per scene:** Overloading a 2.5-second beat with multiple events causes AI video models to morph objects or lose hand anatomy.
- **No CGI vocabulary:** Never use words like "3D render", "Unreal Engine", "CGI", or "animation" anywhere in the generated prompt.
