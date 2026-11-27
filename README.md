# Structure Lab

A Claude skill that infers the **internal structure** of things — products, machines, buildings, vehicles, tools, organisms, food — from photos and public information, and reports it as a structural model in which every element carries its evidence and a confidence label.

The goal is not a plausible-sounding guess. It is a model you can audit: **observation → source → inference → confidence**.

![Estimated cross-section of an AirTag](examples/airtag/airtag-cross-section.svg)

> The skill instructions (`SKILL.md` and `references/`) are written in Japanese. Claude follows them regardless of the language you talk to it in, but reports come out in Japanese unless you ask for another language.

## What it does

1. **Scope** — pins down the subject and the depth you want (L1 overview, L2 standard, L3 detailed).
2. **Observe** — lists facts visible from the outside: labels, certification marks, seams, screws, vents, materials, moving parts.
3. **Collect** — gathers public information in order of reliability: manuals and datasheets, regulatory filings and patents, teardowns, reviews, similar products.
4. **Infer** — fills in the inside using physical and engineering constraints: function, energy flow, heat, load paths, manufacturing, cost, regulation, analogy.
5. **Report** — produces a component tree, at least one diagram, the operating principle, an evidence table, and a list of what to check to raise confidence.

Every element is labelled:

| Label | Meaning |
|---|---|
| ✅ Confirmed | Verified in a primary source or real internal imagery |
| 🟢 Strong inference | Several independent pieces of evidence agree |
| 🟡 Inference | One piece of evidence, or analogy with similar products |
| 🔴 Speculation | Weak hypothesis; alternatives are listed alongside |

## Works with any model

The skill decides by **capability, not tool name**, and degrades gracefully:

| Capability | If missing |
|---|---|
| Image input | Asks you to describe what is visible |
| Web search | Reasons from model knowledge and marks everything as unverified |
| File output | Prints the same report in chat |
| Diagram rendering | Falls back from SVG to Mermaid to ASCII |

A **lightweight mode** in `SKILL.md` covers small models and short context windows, and works without the reference files.

## Install

Clone the repository into your personal skills folder:

```bash
git clone https://github.com/Ag3497120/structure-lab.git ~/.claude/skills/structure-lab
```

Start a new Claude Code session afterwards so the skill is picked up. For claude.ai, zip the folder and upload it under Settings → Capabilities → Skills.

## Use

Ask in natural language, with or without a photo:

- "What's inside this? Infer the internal structure from the photo."
- "Draw a cross-section of a typical electric kettle."
- "How is the Joy-Con built internally? L3 detail, please."

## Examples

Both are full L2 runs made from public information only, with no photo supplied. Component positions and dimensions in the diagrams are schematic estimates, not measurements.

| Subject | Report | Diagram |
|---|---|---|
| Apple AirTag (1st generation) | [report](examples/airtag/airtag-structure-report.md) | [cross-section](examples/airtag/airtag-cross-section.svg) |
| XREAL Aura (glasses + compute puck) | [report](examples/xreal-aura/xreal-aura-structure-report.md) | [three-view diagram](examples/xreal-aura/xreal-aura-structure.svg) |

The XREAL Aura run shows how far the skill gets when no teardown exists: most components are confirmed from the official spec sheet, while their placement is inferred and labelled as such. It also derives conclusions from the numbers, such as a two-cell series battery from 34.84 Wh ÷ 4.455 Ah = 7.82 V.

![Estimated structure of the XREAL Aura](examples/xreal-aura/xreal-aura-structure.svg)

## Repository layout

```
SKILL.md                        Workflow, confidence labels, lightweight mode, safety limits
references/domain-guides.md     Typical structures and outside-to-inside clues for 7 domains
references/output-templates.md  Report templates and diagram rules (SVG / Mermaid / ASCII)
examples/                       Sample outputs (AirTag, XREAL Aura)
```

## Limits

Structure Lab is for understanding and learning. It will not produce:

- internal details of weapons or explosives, or anything usable to build or modify them
- details that help defeat locks, security devices, payment terminals, DRM, or authentication
- estimates of a specific private home or critical facility that would help someone break in or damage it
- copies of other people's teardown text or drawings (it summarises and cites instead)

When disassembly comes up, it flags the hazards: high-voltage capacitors, lithium cells, stored spring or gas energy, refrigerant, and old building materials.

All output is an estimate. Verify against primary sources before relying on it.

## License

[MIT](LICENSE)
