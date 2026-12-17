---
name: knowledge-graph
description: "Distill articles, URLs, documents, or complex topics into an irreducible 4-layer causal explanation model (Surface, Mechanism, Principle, Axiom) and package it into a self-contained, dual-theme interactive Graphviz DOT HTML viewer. Use when the user invokes /knowledge-graph or /kg, asks to build a knowledge graph, map causal concepts, extract core principles and mechanisms from text, or convert an article or document into a visual concept diagram."
---
# Knowledge Graph

Transform unstructured articles, URLs, documents, or complex topics into an irreducible 4-layer causal explanation model (`Axiom -> Principle -> Mechanism -> Surface`) packaged inside a self-contained, dual-theme interactive HTML viewer powered by `@viz-js/viz`.

## `/help` Command Handler (Priority Override)

If invoked with `/help` (for example, `/knowledge-graph /help`, `/kg /help`, or `/knowledge-graph help`), **DO NOT fetch sources, DO NOT extract graphs, and DO NOT ask intake questions**. Immediately output the following Unix-style `man` page and stop:

```text
NAME
    knowledge-graph - Causal concept extraction & dual-theme Graphviz HTML renderer

SYNOPSIS
    /knowledge-graph [OPTIONS] <text | URL | file | topic>
    /kg [OPTIONS] <INPUT>
    /knowledge-graph /help

DESCRIPTION
    Distills source material into an irreducible multi-layer causal hierarchy:
    Axiom (fundamental invariants) -> Principle (governing rules) ->
    Mechanism (how it works) -> Surface (observable facts and evidence).
    Maps vertical causal chains and horizontal contrast/evidence links using
    a strict 8-verb edge ontology, rendered via @viz-js/viz into a standalone
    HTML viewer with live dark/light theme switching, pan/zoom, and SVG export.

INPUTS & OPTIONS
    <text | URL | file | topic>
                           Inline text, web URL, attached PDF/DOCX/MD/TXT file,
                           Workspace document, or conceptual topic to analyze.
    --theme dark|light     Initial theme on load (default: dark). The floating
                           action button toggles both themes live at runtime.
    --lang auto|en|it      Output language for node cards and edge labels
                           (default: auto, which mirrors the source language).
    --depth 3|4            Maximum causal hierarchy layers (default: 4; caps at
                           3 automatically if source lacks axiomatic claims).
    --nodes MIN-MAX        Target node count range (default: 8-16).
    --dot-only             Output only the validated Graphviz DOT source code.
    --html-only            Output only the self-contained HTML without prose.
    /help                  Display this manual page without executing extraction.

LAYER ONTOLOGY
    1. Axiom       Top root (rank=min). Irreducible core thesis or invariant.
    2. Principle   Governing laws, architectural constraints, or strategic rules.
    3. Mechanism   Operational engines, processes, and cause-effect dynamics.
    4. Surface     Concrete evidence, observable metrics, symptoms, or examples.

EDGE VOCABULARY (CONTROLLED PREDICATES)
    emerges from | leads to | drives | enables |
    transforms   | supported by | contrasted with | evidenced by

WORKFLOW
    1. Intake & Normalization   Parses CLI flags and extracts clean source text.
    2. Causal Decomposition     Applies the Principle of Irreducibility to isolate
                                8-16 essential nodes across 3-4 causal tiers.
    3. Canonical DOT Build      Generates one Graphviz DOT graph with HTML-like
                                two-tier concept cards and semantic node classes.
    4. Dual-Theme Packaging     Injects the single DOT string into assets/viewer.html
                                with live CSS/SVG theme toggling and error recovery.

EXAMPLES
    /knowledge-graph https://example.com/deep-dive-article
    /kg --theme light --lang it <pasted policy or technical document>
    /knowledge-graph --depth 3 --dot-only "Zero-trust lateral movement prevention"

SEE ALSO
    systems-thinking (/systems-thinking), multi-audience-summarizer (/multi-audience-summarizer)
```

## When to Use

Trigger this skill when the user:

- Invokes `/knowledge-graph` or `/kg`
- Pastes an article, paper, transcript, or note and asks for a knowledge graph, causal map, or concept diagram
- Provides a URL, attached document, or Workspace file and wants its core thesis decomposed into underlying principles, mechanisms, and visual relationships
- Asks to visualize how concepts, incentives, or system components cause or reinforce one another

## Execution Protocol

### Step 1: Intake & Flag Parsing

1. Parse optional CLI flags from the prompt:
   - `--theme`: `dark` (default) or `light`
   - `--lang`: `auto` (default, mirrors source language), `en`, or `it`
   - `--depth`: `4` (default) or `3`
   - `--nodes`: target node count (default `8-16`)
   - `--dot-only`: boolean flag (default `false`)
   - `--html-only`: boolean flag (default `false`)
2. Resolve the source material:
   - If inline text or a clear conceptual topic is provided, use it directly.
   - If a URL is provided, fetch its content first before extracting concepts.
   - If a file is attached or referenced in Google Workspace, read its full content first.
   - If no source text, URL, file, or topic is provided, ask one concise question requesting the input before proceeding.

### Step 2: Causal Decomposition (Principle of Irreducibility)

Distill the source into **8 to 16 essential nodes** (or the user-specified `--nodes` target). Prune tangential examples, duplicate terminology, and decorative trivia so every node earns its place in the causal chain.

Organize nodes into up to 4 hierarchical layers from top to bottom:

1. **Axiom (Layer 1 - Top Root, `rank=min`):** The fundamental invariant, irreducible first principle, or overarching thesis that anchors the entire graph.
2. **Principle (Layer 2):** Governing laws, design constraints, or strategic rules that follow directly from the axiom.
3. **Mechanism (Layer 3):** Operational engines, cause-and-effect processes, feedback loops, or architectures explaining how principles work in practice.
4. **Surface (Layer 4 - Bottom):** Concrete observable facts, empirical evidence, measurable outcomes, symptoms, or real-world examples.

**Epistemic Grounding Rule:** Every `Principle` and `Axiom` must trace directly back to explicit mechanisms or evidence in the source material. If the source is purely tactical or descriptive and lacks deeper axiomatic claims, cap the graph at 3 layers (`Principle -> Mechanism -> Surface`) rather than inventing unsupported abstractions.

### Step 3: Canonical Graphviz DOT Construction

Generate **one single canonical DOT graph** (`digraph KnowledgeGraph`). Never generate duplicate DOT graphs for dark and light themes, because the viewer handles both themes dynamically from one graph.

Apply these structural and visual rules:

- **Graph Layout:** Use `rankdir=TB;`, `splines=polyline;`, `nodesep=0.55;`, `ranksep=0.85;`, `pad=0.35;`, and `bgcolor="transparent";`.
- **Vertical Flow:** Model causal and logical progression downward across layers (`Axiom -> Principle -> Mechanism -> Surface`).
- **Horizontal Flow:** Group contrasting concepts, parallel mechanisms, or peer evidence onto the same horizontal tier using `{ rank=same; node_a; node_b; }`.
- **Semantic Node Classes:** Assign `class="layer-axiom"`, `class="layer-principle"`, `class="layer-mechanism"`, or `class="layer-surface"` to every node so the HTML viewer can apply tier-specific visual emphasis.
- **Two-Tier Concept Cards (HTML-Like Labels):** Define every node with `shape=box`, `style="rounded,filled"`, and a valid Graphviz HTML-like table label containing a bold title (`POINT-SIZE="16"`) and a concise 1-to-2 line essence (`POINT-SIZE="12"`):

```dot
digraph KnowledgeGraph {
  rankdir=TB;
  splines=polyline;
  nodesep=0.55;
  ranksep=0.85;
  pad=0.35;
  bgcolor="transparent";

  node [shape=box, style="rounded,filled", margin="0.16,0.12", fontname="Inter, system-ui, sans-serif"];
  edge [fontname="Inter, system-ui, sans-serif", fontsize=11, arrowsize=0.8];

  { rank=min; axiom_1; }

  axiom_1 [
    class="layer-axiom",
    label=<<TABLE BORDER="0" CELLBORDER="0" CELLPADDING="4" CELLSPACING="2">
      <TR><TD><FONT POINT-SIZE="16"><B>Short Core Axiom</B></FONT></TD></TR>
      <TR><TD><FONT POINT-SIZE="12">Concise two-line essence<BR/>or structural invariant</FONT></TD></TR>
    </TABLE>>
  ];

  mech_1 [
    class="layer-mechanism",
    label=<<TABLE BORDER="0" CELLBORDER="0" CELLPADDING="4" CELLSPACING="2">
      <TR><TD><FONT POINT-SIZE="16"><B>Operational Mechanism</B></FONT></TD></TR>
      <TR><TD><FONT POINT-SIZE="12">How the system executes<BR/>the governing rule</FONT></TD></TR>
    </TABLE>>
  ];

  axiom_1 -> mech_1 [label=" drives "];
}
```

- **Controlled Edge Vocabulary:** Every directed edge must carry a `label` chosen strictly from these 8 semantic predicates (localized cleanly when `--lang` resolves to a non-English language):
  - `emerges from`
  - `leads to`
  - `drives`
  - `enables`
  - `transforms`
  - `supported by`
  - `contrasted with`
  - `evidenced by`
- **Strict XML Escaping:** Inside HTML-like labels (`label=<...>`), escape `&` as `&amp;`, `<` as `&lt;`, `>` as `&gt;`, and `"` as `&quot;`, and keep `<BR/>` self-closed so `@viz-js/viz` never throws an XML syntax error.

If `--dot-only` is enabled, output only the validated DOT code block and stop.

### Step 4: Dual-Theme Interactive HTML Packaging

1. Load the standalone HTML template by calling `skills:get_skill_resources(name="knowledge-graph", filenames=["assets/viewer.html"])`.
2. Inject the single canonical DOT string into `<script id="dot-source" type="text/vnd.graphviz">{{DOT_SOURCE}}</script>` (replacing `{{DOT_SOURCE}}` with the raw DOT code) and replace `{{INITIAL_THEME}}` with `dark` or `light` per `--theme`.
3. Deliver the packaged HTML cleanly:
   - If `--html-only` is enabled, output only the complete HTML document with zero surrounding text.
   - Otherwise, provide a crisp 4-bullet executive synthesis tracing `Axiom -> Principle -> Mechanism -> Surface` followed by the complete self-contained HTML artifact (or downloadable `.html` file when file generation tools are appropriate).

## Gotchas

- **Never generate two DOT graphs:** Generating separate DOT strings for dark and light modes doubles token cost and introduces wording drift. One canonical DOT graph styled dynamically by `assets/viewer.html` guarantees identical structure across themes.
- **Never use plain quoted strings for multi-size cards:** Graphviz ignores font-size tags inside `label="Title\nSubtitle"`. Always use angle-bracket HTML-like labels (`label=<<TABLE>...`) with `<FONT POINT-SIZE="...">`.
- **Never use deprecated `viz.js@2.1.2`:** Always use `@viz-js/viz@3.32.0` (`Viz.instance()`), which bundles modern Graphviz 16.x WebAssembly and clean promise-based SVG rendering.
- **Protect against XML syntax breaks:** Unescaped `&` or `<` characters inside Graphviz HTML-like labels cause immediate parser failure. Always sanitize label text before emitting DOT.
