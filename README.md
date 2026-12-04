# Business Model Canvas for AI

**Turn a one-line business idea into a professional, editable Business Model Canvas — straight from your AI coding assistant.**

Maintained by **iXludaTech**.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-2.0.0-purple.svg)](.claude-plugin/plugin.json)
[![Skills](https://img.shields.io/badge/skills-1-green.svg)](skills/)
[![Agent Skills](https://img.shields.io/badge/standard-agentskills.io-orange.svg)](https://agentskills.io)

---

## Overview

This repository contains **Agent Skills** that teach AI coding assistants how to generate professional [Business Model Canvas](https://www.strategyzer.com/business-model-canvas) visualizations using the Alexander Osterwalder / Strategyzer 9-block framework.

Install the skill once, then ask your assistant for a canvas. It gathers the business details, fills all nine blocks with specific content, and writes a ready-to-share file to your project:

- **Interactive HTML** — a single, self-contained page you can edit, theme, and export.
- **PowerPoint** — a 16:9 `.pptx` deck for PowerPoint, Google Slides, or Keynote.

No build step. No dependencies in the HTML. No design tools required.

---

## Features

### Interactive HTML output

- **Pixel-accurate 9-block grid** matching the official Strategyzer layout.
- **Color-coded sections** — blue infrastructure, purple value proposition, green customers, red/amber financials.
- **Light + dark theme** with a toggle that respects your OS preference and remembers your choice.
- **Click-to-edit** — edit the title, subtitle, or any bullet directly in the browser.
- **Keyboard-friendly editing** — press `Enter` for a new bullet, clear a bullet and press `Backspace` to remove it.
- **Per-block add buttons** to append new bullet points.
- **Export menu** — download the current canvas as standalone **HTML**, **JSON**, or **Markdown**.
- **Print / PDF** — landscape A4 output with colors preserved and the toolbar hidden.
- **Responsive** — stacks into a readable single-column layout on mobile while preserving the desktop grid.
- **Accessible** — semantic landmarks, labelled regions, visible focus styles, and reduced-motion support.
- **Zero external dependencies** — no CDNs, web fonts, images, or JavaScript libraries.

### PowerPoint output

- The same color-coded 9-block grid on a 16:9 slide.
- Accent bars per section and a clean typographic hierarchy.
- Document metadata (title, author, subject) and speaker notes.
- Opens in PowerPoint, Google Slides, and Keynote.

### Works with your assistant

- Shared skill content for Claude Code, Cursor, Codex, and 38+ tools that support the `npx skills` format.
- One `SKILL.md` per canvas type, following the [Agent Skills](https://agentskills.io) open standard.

---

## Requirements

| Component | Requirement |
|-----------|-------------|
| AI assistant | Claude Code, Cursor, Codex, or any `npx skills`-compatible tool |
| Browser (HTML output) | Any modern browser (Chrome, Edge, Firefox, Safari) |
| Python (PowerPoint output only) | Python 3.8+ and `python-pptx` (`pip install python-pptx`) |
| Node.js (optional) | Only if you install through `npx skills` |

HTML output has no runtime requirements — it is a single file you can open offline.

---

## Installation

Choose the method that matches your assistant. All methods use the same shared `skills/` directory.

### Option 1 — npx (works with 38+ AI tools)

```bash
npx skills add iXludaTech/design-skill
```

### Option 2 — Claude Code

```text
/install-plugin https://github.com/iXludaTech/design-skill
```

### Option 3 — Cursor

Add `iXludaTech/design-skill` as a plugin source in Cursor settings, or copy `skills/bmc/` into your Cursor skills directory.

### Option 4 — Codex

Clone the repo and point Codex at the local marketplace, then install the `bmc` plugin:

```bash
git clone https://github.com/iXludaTech/design-skill.git
```

Load `.agents/plugins/marketplace.json` from the cloned repo and install `bmc` from that marketplace.

### Option 5 — Manual install (any tool)

```bash
git clone https://github.com/iXludaTech/design-skill.git
```

Copy the skill folder into your assistant's skills directory, or reference the file directly:

| Assistant | Common location |
|-----------|-----------------|
| Claude Code (project) | `.claude/skills/bmc/SKILL.md` |
| Claude Code (user) | `~/.claude/skills/bmc/SKILL.md` |
| Cursor | Your configured skills/plugin directory |
| Any tool | Point it at `skills/bmc/SKILL.md` |

> The skill is a single Markdown file with YAML frontmatter. If your assistant supports custom instructions, you can also paste `skills/bmc/SKILL.md` into a project rule or system prompt.

---

## Usage

After installing, ask your assistant in natural language. Examples:

```text
Create a business model canvas for Airbnb
Generate a BMC for my SaaS startup
Build a Strategyzer canvas for a subscription coffee service
Map the business model for a peer-to-peer delivery marketplace
Create a business model canvas as PowerPoint for Notion
```

In Claude Code you can also use the slash command:

```text
/bmc Airbnb
```

When you ask, the assistant will:

1. **Gather** the business model details (or research a known company).
2. **Fill** all nine blocks with specific, actionable bullets.
3. **Generate** the output file in your current working directory.
4. **Tell you** where the file is and how to use it.

### Default output files

| You ask for | File |
|-------------|------|
| A canvas (default) | `bmc-output.html` |
| PowerPoint / pptx / slides | `bmc-output.pptx` |
| Both formats | `bmc-output.html` + `bmc-output.pptx` |

### Prompting tips

- **Name the company or idea** and its market: "BMC for a B2B SaaS invoicing tool for freelancers."
- **Ask for PowerPoint explicitly** if you want slides: "…as a PowerPoint deck."
- **Request detail level**: "3 bullets per block" or "include pricing and cost drivers."
- **Ask for a comparison**: "Generate separate canvases for our B2C and B2B models."
- **Iterate**: open the HTML, edit inline, and export when you are happy.

---

## Working with the HTML canvas

Open `bmc-output.html` in any browser. Everything runs locally and offline.

| Action | How |
|--------|-----|
| Edit the company name or subtitle | Click the text and type |
| Edit a bullet | Click the bullet and type |
| Add a bullet | Press `Enter` at the end of a bullet, or hover a block and click **+** |
| Remove a bullet | Clear its text and press `Backspace` |
| Switch light/dark theme | Click the 🌙 / ☀️ button |
| Export standalone HTML | **Export ▾ → Download HTML** (or `Ctrl/Cmd + S`) |
| Export structured JSON | **Export ▾ → Download JSON** |
| Export Markdown | **Export ▾ → Download Markdown** |
| Print or save as PDF | **Print / PDF** button |

**Printing tip:** In the browser print dialog, enable **Background graphics** so the color-coded sections appear in the PDF. The layout is set to landscape A4.

### JSON export shape

The JSON export is intentionally simple so you can feed it into other tools:

```json
{
  "formatVersion": 2,
  "company": "Airbnb",
  "subtitle": "Business Model Canvas",
  "generatedAt": "2026-01-01T00:00:00.000Z",
  "generator": "iXludaTech Business Model Canvas skill",
  "blocks": {
    "Key Partners": ["Host community", "Payment processors"],
    "Value Propositions": ["Unique stays in 220+ countries"]
  }
}
```

---

## Customization

### Rebrand the canvas

The generated HTML is branded **iXludaTech** in the app bar and footer. To rebrand an output file, edit:

- `.brand-mark` and `.brand-name` in the toolbar.
- The text inside `.canvas-footer`.
- The `<title>` and `<meta name="description">`.

### Change the color palette

Edit the design tokens in `:root` and `[data-theme="dark"]` inside the template. Keep the semantic accent variables so the color classes continue to work:

```
--accent-infra, --accent-offer, --accent-cust, --accent-cost, --accent-rev
```

Do not hardcode colors inside individual block rules.

### Keep the layout intact

The CSS grid positions match the official Strategyzer template. Content changes are safe; grid positions, block classes, `data-block` attributes, the toolbar, and the inline script should stay unchanged.

---

## Project Structure

```text
design-skill/
├── README.md                       This file
├── SKILL_TREE.md                   Master index of available skills
├── CLAUDE.md                       Repository instructions for AI maintainers
├── LICENSE                         MIT license (iXludaTech)
├── skills/
│   └── bmc/
│       └── SKILL.md                Business Model Canvas skill (HTML + PowerPoint)
├── .claude-plugin/
│   └── plugin.json                 Claude Code plugin manifest
├── .cursor-plugin/
│   ├── plugin.json                 Cursor plugin manifest
│   └── marketplace.json            Cursor marketplace metadata
└── .agents/
    └── plugins/
        └── marketplace.json        Codex marketplace metadata
```

---

## How Skills Work

Each skill follows the Agent Skills open standard and the same three-step pattern:

1. **Gather** — collect business model details from the user, or research a known company.
2. **Generate** — fill all nine blocks with specific bullets and render the HTML or PowerPoint template.
3. **Verify** — confirm all blocks are filled, the HTML is valid and self-contained, and print styles work.

Skills are plain Markdown with YAML frontmatter, so they are easy to read, diff, and extend.

---

## Troubleshooting

**The assistant does not use the skill**
- Confirm the plugin/skill is installed and enabled, then restart or reload the assistant.
- Mention "business model canvas" or "BMC" explicitly in your prompt.
- For manual installs, verify the `SKILL.md` file exists and its YAML frontmatter parses.

**The HTML has no styling or buttons do nothing**
- Make sure you opened the saved `.html` file in a modern browser (not a text editor or a restricted preview).
- The file must be self-contained — HTML, CSS, and JavaScript are all inline.

**PDF is missing the colors**
- Enable **Background graphics** in the browser print dialog.
- Choose landscape orientation. The template sets `@page { size: A4 landscape; }`.

**PowerPoint generation fails**
- Install the dependency: `pip install python-pptx`.
- Use the Python command that works on your machine (`python`, `python3`, or `py`).
- Ask the assistant to show the error output if the script still fails.

**Dark mode does not persist**
- Some browsers block `localStorage` for local files. The toggle still works per session; use the export feature or serve the file from a local web server if persistence is required.

---

## FAQ

**Is this affiliated with Strategyzer?**
No. The canvas structure is based on the publicly documented Osterwalder/Strategyzer Business Model Canvas. Strategyzer and Business Model Generation are trademarks of their respective owners. This project is an independent implementation.

**Do I need an internet connection?**
No — once the skill is installed, the generated HTML works fully offline.

**Can I use the output commercially?**
Yes. The repository is MIT-licensed. Attribution to iXludaTech is appreciated but not required.

**Can it generate other canvases?**
The Business Model Canvas is available today. Value Proposition Canvas and Lean Canvas skills are on the roadmap.

**Can I contribute a new canvas type?**
Yes. Add a new folder under `skills/`, follow the existing `SKILL.md` pattern, update `SKILL_TREE.md`, and open a pull request.

---

## Roadmap

- [x] Business Model Canvas (interactive HTML + PowerPoint)
- [x] Dark mode, inline editing, HTML/JSON/Markdown export
- [ ] Value Proposition Canvas (`vpc`)
- [ ] Lean Canvas (`lean`)
- [ ] Additional export formats (PNG / SVG)
- [ ] Optional local draft autosave

---

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Keep HTML templates self-contained (no CDNs or external assets).
4. Preserve the 9-block grid, interactive toolbar, and print styles.
5. Update `SKILL_TREE.md` and `README.md` where relevant.
6. Validate YAML frontmatter and test the HTML in a browser.
7. Open a pull request describing the change.

---

## License

Released under the [MIT License](LICENSE).

Copyright © 2026 **iXludaTech**.

---

## Credits

- Business Model Canvas framework by **Alexander Osterwalder** and **Yves Pigneur** — [Strategyzer](https://www.strategyzer.com/business-model-canvas).
- Skill format follows the [Agent Skills](https://agentskills.io) open standard.
- Built and maintained by **iXludaTech**.
