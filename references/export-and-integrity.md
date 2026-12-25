# Export, reproducibility and integrity

## Source and output
Keep one canonical editable source per figure. Reuse the original implementation (plotting code, SVG, design document or PPTX) when possible, and keep unrelated files unchanged. Preserve original data and source figures. If no editable source exists, distinguish reconstruction of the graphic from retrieval of original data; any digitization must be requested and explicitly labeled approximate. Never trace an approximate plot and present extracted values as exact.

For papers, export SVG/PDF vector art with live text and vector lines where practical; TIFF/PNG at venue-specified dimensions and resolution for raster outputs. Complex arrays or micrographs may be raster within vector panels when appropriate; disclose that. Avoid unnecessary conversion through JPEG or flattening. An SVG with a full-figure embedded image is not an editable vector. A PPTX made entirely of raster slides is not natively editable; retain native text, grouped shapes, connectors and charts when editable components are requested. Use one of these authoring methods and emit requested downstream formats from the same source. Keep labs' existing file/path and publication conventions.

Consult the target journal/conference's current specifications for actual figure dimensions, font minimums, line widths, colorspace, accessibility, file type, resolution and AI imagery/disclosure rules. A style preset is not a compliance guarantee. At actual printed or displayed size, make labels large enough for readers, align panels, check tick labels, legend and scale bars, and eliminate unwanted clipping. Use consistent case, labels and captions across manuscript figures, and update panel references if authorized renumbering changes them.

## Evidence and provenance
For nontrivial quantitative or schematic jobs, capture a concise manifest in the artifact folder or existing project record as appropriate:
- Source data/figure/method identifiers (paths or checksums if applicable), plot code/version, run settings and random seed for reproducibility.
- Required scientific claims, panel purposes, exact label/edge/scale definitions.
- Filters, normalization and statistics (what n counts, uncertainty definition, exclusions). For data image modifications: crop/scale/intensity operations and justification, same adjustments for comparands when required.
- Destination/size, outputs, fonts and any unavoidable raster elements.
- Checks actually performed and unresolved blockers; sources of borrowed art, licenses/attribution, and generated illustration disclosure if required.

No image enhancement or generative edit may add, remove, or alter real research evidence. Avoid data manipulation that changes a result under a visual-only request. Keep generated or illustrative marks separate from observed data and identify them. Treat unpublished manuscripts, identifiable behavior, model checkpoints and peer-review materials as confidential; do not upload to unapproved external services.

## Final-size QA
1. Open actual exported PDF/SVG/PNG (and PPTX if requested) rather than inspecting only source.
2. Compare each layout, label, symbol, legend, unit, arrow, axis and colorbar to specification. Verify data transformations and comparisons from source; inspect invalid and missing observations. Check text integrity, math fonts, scale bars, panel IDs and cross-references.
3. Reduce to final placement and inspect grayscale/color-vision readability, clipping, text/line sizes and visual hierarchy. Check that identical entities and comparable panels retain consistent encodings; ensure plot lines, text and arrows are not accidentally rasterized if editable vectors requested.
4. Supply the figure plus requested editable file, export, caption or concise QA limitations. If a journal asks for images with data or code, preserve exactly what is needed for verification. Never mark compliance or scientific validation as passed without checking.

## Author-facing output
Use a compact final note: what was changed; where the canonical source and requested export are; any evidence or format limitation that affects use. No process diary. In a review-only task, prioritize the most consequential scientific mismatch and one or two visual fixes, not generic taste criticism.
