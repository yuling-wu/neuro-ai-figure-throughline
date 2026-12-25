---
name: neuro-ai-figure-throughline
description: Design, render, revise, and audit scientific figures for computational and cognitive neuroscience, psychology, and AI. Use for manuscript data plots, rate maps, neural dynamics, behavior, network and circuit schematics, task timelines, multi-panel figures, editable SVG/PDF/PPTX, and 科研绘图、论文插图、神经网络示意图、组会图、图示审查.
---

# NeuroAI Figure Throughline

Make the scientific question, computation, evidence, and conclusion immediately legible. Protect the science while improving the visual design. Write labels in the requested language; use the conventions of the field and venue.

## Choose the task and route

- **Data figure:** render from verified numerical or image data with the existing plotting stack (Python/Matplotlib, R/ggplot2, MATLAB, or appropriate native tools). Load [quantitative figures](references/quantitative-figures.md).
- **Mechanism, task, architecture, or workflow schematic:** first establish its scientific content and layout. Load [schematics and visual audit](references/schematics-and-visual-audit.md).
- **Neuroscience and AI conventions:** for neural activity, neural connectivity, spatial maps, dynamics, representational geometry, behavior, model comparisons or planning, load the corresponding part of [domain visual grammar](references/neuro-ai-visual-grammar.md).
- **Assemble panels, restyle, audit, or export:** reuse the editable source if accessible; load [export and integrity](references/export-and-integrity.md). A local edit does not trigger a wholesale redesign.

For each substantive figure, define a compact figure contract internally:
1. What should a reader understand in one sentence? What question does each panel answer?
2. What is observed, computed, hypothesized, or purely illustrative? Identify the input data, code, methods or approved topology, labels and units.
3. Who is the audience, where will it appear, what size and formats are needed, and which existing visual conventions must be preserved?
4. What should be emphasized, and what must remain invariant?

Infer known details from supplied materials. Ask a targeted question only when a consequential choice cannot be resolved. Never invent a measurement, connection, label, statistical test, anatomical relationship, or experimental condition to fill visual space.

## Compose around the argument

Plan the visual path before rendering; use left-to-right, top-to-bottom, radial, temporal, or other layout according to the actual scientific relationships, not a compulsory template. Allocate the most space and contrast to the key evidence or mechanism. Prefer visual marks (trajectories, curves, activity bumps, transforms, actual branches) over repeated prose-filled rectangles when they convey more information. Keep useful grouping boundaries and standard symbols.

Use white or neutral backgrounds, clear sans-serif typography (Arial or Helvetica when appropriate), disciplined spacing, stable colors for the same entities throughout a manuscript, and direct labels where useful. A strong hierarchy is better than decorative uniformity. Do not use color as the only cue. For a new quantitative panel, the optional [Matplotlib style](assets/neuro-ai.mplstyle) is a starting point, not a journal-compliance preset.

## Render faithfully

Use deterministic plotting for all measured or simulated results; preserve raw data, independent sampling units, selection, normalizations, scales, and uncertainty. Use editable vector/native shapes for precise circuits, labels, arrows and equations. Image generation, when explicitly wanted or appropriate, is only for clearly illustrative concept drafts, never for invented measurements or microscopy, and must be checked against the scientific specification. Do not upload unpublished materials or private data to outside services without authorization.

When changing an existing figure, preserve its approved topology, values, panel identities, order, labels, units, geometry and encodings unless the user authorizes the specific change. If source data are missing, offer a visual-only edit or explicitly labeled illustrative schematic rather than reconstructing quantitative evidence from appearance.

## Review before delivery

Inspect the actual rendered output, at thumbnail size and final placement size; use the two separate gates below:

- **Scientific fidelity (mandatory):** reconcile data, reference conditions, sample units, scale ranges, labels, statistical annotations and figures/captions; verify every meaningful edge, direction, sign, feedback loop, time arrow and symbol in a schematic. Mark unresolved scientific information rather than guessing.
- **Visual fidelity:** inspect thumbnail-level visual hierarchy, then apply the semantic and visual encoding audit in [schematics and visual audit](references/schematics-and-visual-audit.md). Check legibility, alignment, whitespace, clipping, export, contrast and accessibility. Fix the most consequential defect first; preserve the accepted content.

For a full manuscript figure, check the ordering and meaning of panels against its caption and text; if renumbering, update all affected references in authorized files.

## Deliver

Return the actual figure, source and requested formats, plus a concise caption or source/QA note when useful. Keep editable text and shapes where supported; disclose any raster-only elements or missing evidence. Prefer a reusable script and SVG/PDF for papers, a preview PNG, and native editability for presentation slides if requested. Provide only necessary author notes; don't present an internal checklist as a polished figure. Do not claim to have verified what was inaccessible or tested only visually.
