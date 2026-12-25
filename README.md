# NeuroAI Figure Throughline | 认知神经科学与 AI 科研绘图 Skill

**Scientific fidelity first. Clear visual hierarchy. Editable, reproducible figures.**

面向计算与认知神经科学、心理学及 AI 研究的 Agent Skill。既能从数据生成论文图，也能绘制或审查认知任务、神经群体和回路机制、模型结构及多面板图。核心特色是**将科学忠实性与视觉表现分开审查**，以缩略图层级、图形语义、运算关系、颜色编码和数学排版为依据，建立有明确科学主线、可复现且可编辑的科研图示。

## What it handles | 适用任务
- 论文结果图：ratemap、spike raster、PSTH、神经群体活动、权重矩阵、行为曲线、配对比较、潜在空间、拓扑图。
- 机制示意图：连续吸引子、纯/联合调谐群体、循环回路、短时突触可塑性、任务和认知过程。
- AI 图：RNN、world model、记忆、imagined rollout 与真实动作、训练/推理路径、ablation。
- 从源代码重绘并保持数据、角度、比例、箭头与符号；组合论文多面板、组会图、可编辑 SVG/PDF/PPTX；审查图例、配色和统计标注。

## Install | 安装
This repository follows the [Agent Skills specification](https://agentskills.io/specification). Install the entire skill directory, including the references and optional Matplotlib style.

```bash
npx skills add yuling-wu/neuro-ai-figure-throughline --skill neuro-ai-figure-throughline
```

Or install manually:

```bash
# Codex (user scope)
git clone https://github.com/yuling-wu/neuro-ai-figure-throughline.git ~/.agents/skills/neuro-ai-figure-throughline

# Claude Code (user scope)
git clone https://github.com/yuling-wu/neuro-ai-figure-throughline.git ~/.claude/skills/neuro-ai-figure-throughline
```

Then invoke `$neuro-ai-figure-throughline` in Codex or `/neuro-ai-figure-throughline` in Claude Code. Follow the current agent's installation conventions. The package has no required API keys; the agent uses an already available plotting/authoring backend. The optional Matplotlib preset is not a journal compliance claim.

## Example requests
```text
$neuro-ai-figure-throughline
Design a publication figure from my existing plots, preserving the original
rate-map orientations, grid spacing, units, and data. Use white backgrounds,
consistent color semantics, and align all panels. Export individual and assembled
SVG/PDF files; check the caption and cross-references.
```
```text
$neuro-ai-figure-throughline
Draw an editable figure describing my RNN-based spatial memory mechanism.
Use only the supplied method and code, distinguish real environment inputs from
internal recurrent updates, verify every connection's direction and sign, and review visual hierarchy
and semantic encoding after rendering.
```

## Package
- [SKILL.md](SKILL.md) — entrypoint, routing and quality gates.
- [Quantitative figures](references/quantitative-figures.md) — data, uncertainty, matching, independence and plot choice.
- [Domain visual grammar](references/neuro-ai-visual-grammar.md) — neural activity, dynamics, maps, cognition, AI models and representations.
- [Schematics and visual audit](references/schematics-and-visual-audit.md) — source-grounded diagram design, thumbnail-level hierarchy, and semantic encoding.
- [Export and integrity](references/export-and-integrity.md) — final-size QA, editability and provenance.
- [Matplotlib style](assets/neuro-ai.mplstyle) — neutral starting point for local plots.

## Design references
Independently authored synthesis; the following projects and official guides informed the workflow. They are not dependencies or endorsements.

- [Scientific Agent Skills: scientific visualization](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/scientific-visualization) and [scientific schematics](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/scientific-schematics): traceable data figures, semantic schematics, accessible encoding and QA.
- [PaperBanana / PaperVizAgent](https://github.com/google-research/papervizagent) and [PaperBanana's skill](https://github.com/dwzhu-pku/PaperBanana/tree/main/skill): plan, style, render and critique scientific illustrations; this skill does not require or automatically call external generation services.
- [Nature Figure Skill](https://github.com/wp-a/nature-figure): figure specification, scientific evidence hierarchy and source/export contracts.
- [Nature Research Figure Guide](https://research-figure-guide.nature.com/figures/preparing-figures-our-specifications/) and [building and exporting panels](https://research-figure-guide.nature.com/figures/building-and-exporting-figure-panels/): readable, accessible, editable artwork.
- [Matplotlib colormap guide](https://matplotlib.org/stable/users/explain/colors/colormaps.html): choose sequential, diverging or cyclic maps according to the underlying quantity.

## Companion skill | 配套 Skill

[Academic Writing Throughline](https://github.com/yuling-wu/academic-writing-throughline) complements this project with reader-centered academic writing for cognitive neuroscience and psychology.
