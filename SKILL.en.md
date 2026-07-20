---
name: drawio-diagram-builder
description: Create, edit, replicate, and iteratively refine editable research and technical diagrams in diagrams.net/draw.io (.drawio XML).
---

# Research Draw.io Diagram Builder

> English version of the skill documentation. For Chinese, see `SKILL.md`.

This skill helps AI agents create, edit, and iterate draw.io technical diagrams through direct XML authoring, local preview, and automated validation.

## Quick Start

```bash
# Validate a .drawio file
python3 scripts/validate_drawio.py diagram.drawio

# Generate preview HTML
python3 scripts/make_drawio_preview.py diagram.drawio --out /tmp/preview.html

# Serve preview locally
python3 scripts/serve_drawio_preview.py diagram.drawio --port 8765

# Run pre-render static quality check
python3 scripts/validate_visual_quality.py diagram.drawio
```

## Prerequisites

- **Python 3** (3.7+) — for all preview/validation scripts
- **Browser automation** — for screenshot-based iterative refinement (Playwright, Puppeteer, or equivalent)
- **Internet access** — preview loads `https://embed.diagrams.net/` in an iframe

## Directory Structure

See `README.md` for the full layout.

## Workflow Overview

1. **Collect input context** — read prompts, reference images, papers, or code
2. **Build diagram brief** — define canvas, regions, hierarchy, colors, styles
3. **Author `.drawio` XML** — write shapes, edges, styles, and text
4. **Run pre-flight check** — `validate_visual_quality.py` (Zero FAILs required)
5. **Preview** — generate HTML, serve locally, screenshot
6. **Iterate** — minimum 3 screenshot→fix→verify cycles
7. **Validate** — self-score card, red-team audit, structural validation

## References

See `references/` directory for detailed documentation:

| File | Purpose |
|------|---------|
| `references/xml-authoring.md` | XML shapes, styles, edges, text layout |
| `references/drawio-workflow.md` | End-to-end workflow |
| `references/self-supervision-and-intake.md` | Intake, audit, and quality gates |
| `references/style-extraction.md` | Extract palette/typography from reference images |
| `references/topconf-paper-style.md` | Top-conference paper figure style |
| `references/primitive-icons.md` | Editable icon recipes |
| `references/xml-preflight.md` | Pre-render static checks explained |
| `references/reference-replication-protocol.md` | High-fidelity replication protocol |

## Scripts

| Script | Purpose |
|--------|---------|
| `scripts/validate_drawio.py` | Parse and structurally validate .drawio XML |
| `scripts/validate_visual_quality.py` | Pre-render defect detection (no screenshot needed) |
| `scripts/make_drawio_preview.py` | Generate local preview HTML |
| `scripts/serve_drawio_preview.py` | Generate preview + start HTTP server |
| `scripts/validate_replication_artifacts.py` | Validate replication protocol outputs |
| `scripts/check_skill_update.py` | Check for skill updates |

## Use Cases

- **System architecture diagrams** — module communication, data flow, control flow
- **Research paper method figures** — ML pipelines, multimodal architectures, benchmarks
- **API dependency graphs** — layered nodes and edges showing API relationships
- **Visual replication** — pixel-accurate reproduction of reference images
- **Iterative diagram polish** — text overlap fixes, arrow alignment, color coherence

## License

MIT

Based on [Will-hxw/drawio-diagram-builder-skill](https://github.com/Will-hxw/drawio-diagram-builder-skill)
