---
name: consulting-visual
description: Create premium strategy-consulting visuals with boardroom-grade restraint, typography-led composition, business metaphors, and clear commercial narrative. Use when asked to design or generate high-end consulting report covers, PPT covers, X/WeChat covers, portfolio covers, business report covers, infographics, consulting analysis pages, methodology diagrams, flowcharts, matrices, strategy visuals, or prompts/artifacts described as 高端咨询风格, 咨询报告视觉, 商业概念视觉, 信息图, 方法论图, 流程图, or 矩阵图.
---

# Consulting Visual

## Overview

Create final visuals that feel like boardroom-ready consulting output: rational, restrained, typographic, structured, and commercially legible. Treat text as the core visual structure, not as decoration placed on top of a template.

## Input Contract

Accept these fields when provided:

- Theme / main title
- Subtitle, optional
- Aspect ratio: `5:2`, `16:9`, `4:5`, `3:4`, or `1:1`
- Language: Chinese, English, or mixed Chinese/English
- Use case: X cover, PPT cover, business report cover, portfolio cover, WeChat cover, infographic, consulting analysis page, methodology diagram, flowchart, or matrix
- Optional context: industry, audience, use scenario, mood
- Optional banned elements

If a non-critical field is missing, make a conservative consulting-style assumption. Ask only when the theme/main title or intended output format is impossible to infer.

## Output Mode

When the user asks for a final visual, create the final visual directly. Do not respond with analysis, rationale, or a generic prompt unless the user explicitly asks for prompt text.

Prefer code-rendered or slide-rendered layouts for exact text-heavy work, especially Chinese. Use HTML/CSS/SVG/Canvas/PPTX when text accuracy matters; use image generation mainly for bitmap texture, materiality, or non-textual visual exploration. If using image generation for a text-bearing image, keep text minimal and QA the rendered text.

Map aspect ratio into composition:

- `5:2`: ultra-wide editorial cover or X banner, strong horizontal grid.
- `16:9`: PPT/report cover or consulting analysis page.
- `4:5`: social/portfolio vertical cover with compressed hierarchy.
- `3:4`: vertical report or poster composition.
- `1:1`: square executive card or compact infographic.

## Workflow

1. Classify the use case as `cover` or `infographic`.
2. Extract a three-layer title system.
3. Select exactly one core business metaphor.
4. Reconstruct the main visual word so the title itself becomes the structure.
5. Compose with Swiss-grid discipline, controlled density, premium white space, and precise annotations.
6. QA hierarchy, text accuracy, metaphor integration, density, and prohibited elements before final delivery.

## Cover Logic

Use cover logic for X covers, PPT covers, business report covers, portfolio covers, and WeChat covers.

Create a low-density, memorable cover:

- One giant reconstructed main visual word.
- One core business metaphor fused into the typography.
- One restrained subtitle/title information system.
- Two to four precise labels.
- Optional short conclusion, ideally 12-22 Chinese characters or a short English line.
- Sparse fine lines, nodes, numbering, grid marks, and anchors.

Use this structure:

- Top information bar: complete title, category label, year, report number.
- Central visual field: giant reconstructed word plus core metaphor.
- Edge anchors: at most two or three concepts such as risk, value, start, end, or direction.
- Bottom line: short executive judgment or compact positioning statement.

Never make a cover look like a full content slide. Avoid five-step flows, complete funnels, dense matrices, icon piles, long explanations, heavy modules, oversized bold blocks, and crowded text.

## Infographic Logic

Use infographic logic for infographics, consulting analysis pages, methodology diagrams, flowcharts, and matrix charts.

Create a richer but still restrained analytical page:

- Three to six main information modules.
- One central structure: process, matrix, system, path, funnel, value chain, layered architecture, or coordinate map.
- One clear reading path: left-to-right, top-to-bottom, problem-to-solution, input-to-output, current-state-to-opportunity, or mechanism-to-result.
- Short labels, sparse data points, numbering, legends, and annotations.
- Bottom conclusion area with one to three concise recommendations or findings.

Keep the graphic analytical rather than decorative. Avoid dashboards, random module collages, classroom handouts, long body text, icon dumps, and structures that cannot be understood at a glance.

## Title System

For long themes, split the title into three layers:

- `A layer`: main visual core word. Extract the most forceful and visually transformable term. Use 2-8 Chinese characters or 1-4 English words. Make it huge on covers and structurally central on infographics.
- `B layer`: complete title. Preserve the user's full title in a smaller top bar, edge bar, or subtitle area.
- `C layer`: minimal labels. Use only precise labels such as `STRATEGY`, `MARKET INSIGHT`, `BUSINESS MODEL`, `OPERATING MODEL`, `GROWTH SYSTEM`, `TRANSFORMATION`, `INDUSTRY VIEW`, `REPORT COVER`, `INFOGRAPHIC`, or the year.

Do not enlarge a full long sentence as the main title. Do not alter user-provided brand names, people names, terminology, capitalization, or core words.

## Typography Reconstruction

Make the main visual word carry the metaphor. Use one or two reconstruction techniques, not a pile of effects:

- Structural: stretch, compress, slice, hollow, offset, layer, modularize, frame, path, converge, stair-step, matrix, architecture, data, chart, or spatialize the word.
- Semantic: match the structure to the theme.
- Growth: expansion, ascent, flywheel, compounding curve.
- Conversion: convergence, filter, funnel, path.
- Strategy: route, coordinates, forks, decision gates.
- System: modules, links, nodes, architecture.
- Risk: thresholds, defenses, fault lines, grading.
- Market: coordinates, windows, zones, competitive map.
- Value: steps, scale marks, containers, exchange.
- Efficiency: compression, acceleration, flow, automation.
- Opportunity: opening, window, breakthrough, growth channel.
- Organization: layers, restructuring, collaboration network, governance.

Fuse graphic and text:

- Let business lines pass through letterforms.
- Let paths enter and leave the word.
- Hide funnels, windows, or thresholds in negative space.
- Use matrix grids as typographic skeletons.
- Use stairs as the word's base.
- Let data flows emerge from strokes.
- Cut the word with a fault line.
- Connect strokes with sparse network nodes.
- Embed coordinates in the title.

Never place a normal title beside an unrelated icon or chart. The metaphor must grow from the word.

## Metaphor Library

Choose one primary metaphor:

- Funnel: screening, conversion, convergence, user path, sales process, opportunity identification.
- Path: strategy execution, methodology, growth route, action plan, transformation journey.
- Staircase: upgrade, value lift, capability maturity, pricing tiers.
- Matrix: positioning, comparison, selection, competitive landscape, priority judgment.
- Coordinates: market map, strategic position, opportunity zone, risk-return.
- Flywheel: growth loop, compounding mechanism, network effects.
- Node network: system collaboration, organization links, technology architecture, resource relationships.
- Data flow: information movement, automation, efficiency, input-output.
- Threshold: access, screening, risk control, stage gate, decision standard.
- Window: market opportunity, timing, breakthrough, trend entry.
- Defense line: risk management, governance, compliance, safety boundary.
- Fault line: structural shift, generational change, industry inflection, cognition gap.
- Container: value capture, business model, resource pool, profit pool.
- Compass: direction choice, strategic judgment, long-term positioning.
- Architecture: organization structure, capability foundation, system build, governance framework.

Use one metaphor on covers. On infographics, allow submodules only when they clearly extend the same metaphor.

## Visual System

Use a premium consulting vocabulary:

- Palette: white, deep navy, black, cool gray, light gray.
- Accent: restrained blue, tiny orange, tiny green, or tiny red only for key nodes, risks, value points, end states, decision points, or important arrows.
- Type: modern sans-serif with Helvetica, Neue Haas Grotesk, Univers, Swiss-style, or modern Chinese sans-serif feeling. Use restrained weight; avoid heavy poster boldness.
- Texture: optional subtle paper grain, tiny print noise, faint shadows, precise hairlines, fine borders, small numbering, page headers/footers, coordinates, and annotation systems.
- Layout: Swiss grid, sharp alignment, strong hierarchy, generous white space, boardroom-ready restraint.

For covers, keep the main visual large but not oppressive. Favor line type, partial hollow type, structural type, and thin-line reconstruction.

For infographics, make module titles medium weight, body copy very short, hierarchy explicit, and modules visually connected to the central analytical structure.

## Hard Bans

Do not use:

- Ordinary large titles without reconstruction.
- Visual metaphors disconnected from text.
- Decorative abstract backgrounds unrelated to the topic.
- Generic PPT templates or cheap social-media cover styles.
- Business people, handshake icons, cartoon characters, robot heads, or decorative illustration mascots.
- Cyberpunk blue-purple backgrounds, neon glow, rainbow palettes, high-saturation advertising colors, or large warm backgrounds.
- Icon piles, excessive colors, random decorative modules, uncontrolled complexity, illegible titles, cramped pages, or long explanatory paragraphs.

## Final QA

Before delivering, verify:

- The core theme is clear at first glance.
- The main word is readable and structurally reconstructed.
- The chosen metaphor is integrated with the text.
- The full title and subtitle are accurate.
- The use case density is correct: sparse for covers, structured for infographics.
- The palette, grid, typography, and annotations feel consulting-grade.
- Removing decoration would still leave a coherent commercial structure.
