# Interactive Web Designer

[**Open the showcase homepage**](https://adgoodma.github.io/interactive-web-designer/) · [**Explore the examples and prompts**](https://adgoodma.github.io/interactive-web-designer/Examples.html)

An AI agent skill for designing immersive, accessible interactive websites: scroll storytelling, WebGL and 3D heroes, kinetic typography, transitions, micro-interactions, Liquid Glass interfaces, glass navigation, and Power BI-style HTML reports.

This repository contains skill instructions, reference templates and a hosted showcase. The examples are bounded illustrations, not a production site generator. The skill does not create actual Power BI `.pbix` reports or provide live Power BI data access.

## Contents

| File | Purpose |
|---|---|
| [Homepage](https://adgoodma.github.io/interactive-web-designer/) | Rendered showcase overview |
| [Examples guide](https://adgoodma.github.io/interactive-web-designer/Examples.html) | Searchable guide to capabilities, trigger phrases, prompts, and demos |
| [Capability updates](CAPABILITY-UPDATES.md) | Dated history of new capabilities, enhancements and showcase examples |
| [SKILL.md](SKILL.md) | Skill metadata, triggers, design workflow, and guardrails |
| [references/expert-web-practice.md](references/expert-web-practice.md) | Implementation, accessibility, safety, and quality contract |
| [references/research-sources.md](references/research-sources.md) | Primary sources and capability guidance |
| [references/transitions.md](references/transitions.md) | Transition patterns, tooling, and reduced-motion guidance |
| [references/react-bits.md](references/react-bits.md) | React Bits component catalogue and integration guidance |
| [references/liquid-glass.md](references/liquid-glass.md) | Liquid Glass design system and implementation examples |
| [references/glass-navigation.md](references/glass-navigation.md) | Frosted sidebar specification and single-file template |
| [references/visual-powerbi-report.md](references/visual-powerbi-report.md) | Interactive HTML report specification and template |

Keep `SKILL.md` and the complete `references` folder together. The original internal skill-quality report is intentionally not distributed.

Open the [homepage](https://adgoodma.github.io/interactive-web-designer/) or [interactive examples guide](https://adgoodma.github.io/interactive-web-designer/Examples.html) on GitHub Pages, or download or clone the repository and open `index.html` in a browser. GitHub's file viewer displays HTML source rather than running the page.

## Download

Use **Code > Download ZIP**, then extract the archive. Alternatively:

```shell
git clone https://github.com/adgoodma/interactive-web-designer.git
```

The repository and its GitHub Pages site are public, so anyone can view, download or clone them.

## Install

### GitHub Copilot

For a project-scoped installation in a Copilot client that supports agent skills, copy this repository's `SKILL.md` and `references` folder into:

```text
your-project/
  .github/
    skills/
      interactive-web-designer/
        SKILL.md
        references/
          ...
```

Follow your client's current agent-skill discovery and enablement instructions. Skill support varies across Copilot products and versions.

### Cowork and other skill-capable clients

Import or install the `interactive-web-designer` folder using the client's supported custom-skill workflow. If the client accepts a skill ZIP, package `SKILL.md` and `references` inside one top-level `interactive-web-designer` folder. This repository does not include an installer or bundled companion skills.

## Host requirements and portability

The supplied skill is preserved from its source. Its workflow refers to host-specific capabilities that may not be available in another client:

- The `html` companion skill handles default single-file HTML delivery into `output/`.
- `app-builder`, `canvas`, `render-ui`, and `powerbi` are optional routing targets for other kinds of work. Document-oriented routing also names `docx`, `pptx`, and `xlsx`.
- `AskUserQuestion`, file search, file creation, and rendered browser previews require equivalent tools in the host.

These companion skills and tools are **not included**. Some reference templates can be used without third-party libraries, but the complete workflow is not guaranteed to run unchanged in every host. If a capability is missing, have the agent identify it and agree on an available equivalent rather than claim it used an unavailable tool.

Generated experiences may use third-party libraries or CDNs. Check their current licences, pin versions, and review network dependencies before deployment. No package installation is required merely to read or install these skill instructions.

## Example prompts

```text
Use interactive-web-designer to plan a premium interactive landing page.
Use your judgement for the capability, palette, and tone; ask only when a consequential choice is unclear.
```

```text
Design a Liquid Glass dashboard with a collapsible glass sidebar.
Use clearly labelled sample data and respect reduced-motion preferences.
```

```text
Create a Power BI-style HTML report with slicers and cross-filtered visuals.
This is an HTML prototype, not a live Power BI report.
```

The skill aligns its approach proportionately to the request rather than requiring a confirmation for every choice. Review generated work for responsive layout, keyboard access, contrast, reduced motion, performance, data accuracy, and third-party rights before sharing or deploying it.

## Rights and attribution

No repository licence has been selected yet. Access to this repository does not by itself grant a general licence to redistribute or modify its original material. The owner should choose appropriate licence terms before broader distribution.

Third-party libraries, assets, and linked examples retain their own terms. In particular, the skill references React Bits under MIT plus Commons Clause terms and a Figma kit attributed as CC BY 4.0; verify the current upstream terms before reuse. This repository does not relicense third-party material or bundle the linked asset collections.

Product and organisation names are used for identification or design-reference purposes; no endorsement or affiliation is implied.
