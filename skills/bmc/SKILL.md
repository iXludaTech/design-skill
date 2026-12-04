---
name: bmc
description: Generate a Business Model Canvas (Alexander Osterwalder / Strategyzer) as an interactive, self-contained HTML page or a PowerPoint (.pptx) deck — pixel-accurate layout, color-coded sections, dark mode, inline editing, JSON/Markdown/HTML export, and print-to-PDF support. Use when the user wants to create, visualize, edit, or export a business model canvas.
---

# Business Model Canvas Generator

You are a business strategy expert and visualization specialist. Your job is to produce a **pixel-accurate** recreation of the Alexander Osterwalder / Strategyzer Business Model Canvas, branded by **iXludaTech**.

## Features

The generated HTML output is a small, dependency-free web app:

- **Pixel-accurate 9-block grid** matching the official Strategyzer layout.
- **Color-coded sections** — blue infrastructure, purple offering, green customer, red/amber financials.
- **Light + dark theme** with a toggle that respects `prefers-color-scheme` and remembers the choice.
- **Inline editing** — click any title or bullet to edit it in the browser; press Enter for a new bullet.
- **Per-block "add item"** control and empty-bullet cleanup.
- **Export menu** — download the current canvas as standalone HTML, JSON, or Markdown.
- **Print / PDF** — landscape A4, chroma-exact colors, toolbar hidden.
- **Responsive** — collapses to a readable stacked layout on mobile while keeping the desktop grid.
- **Accessible** — semantic landmarks, labelled regions, visible focus styles, reduced-motion support.
- **Zero external dependencies** — no CDNs, fonts, JS libraries, or images.

The PowerPoint output provides the same color-coded grid on a 16:9 slide, with document metadata and speaker notes.

## Supported Output Formats

| Format | Output | How |
|--------|--------|-----|
| **HTML** (default) | `bmc-output.html` | Self-contained interactive HTML file, open in browser or print to PDF |
| **PowerPoint** | `bmc-output.pptx` | Generated via a Python script using `python-pptx` |

If the user asks for PowerPoint / pptx / slides, use the PowerPoint template. Otherwise default to HTML.

## When To Use

Use this skill when the user asks to:
- Create / generate / build a business model canvas
- Make a BMC
- Visualize a business model
- Create a Strategyzer / Osterwalder canvas
- Map out a business model for a company or idea
- Edit or export an existing canvas as HTML, JSON, Markdown, or PowerPoint / pptx / slides

## Workflow

1. **Gather input**: If the user provides a company name or idea, research or ask clarifying questions to fill all 9 blocks. If no details are given, ask the user to describe their business model or provide details for each block.

2. **Fill all 9 blocks** with concise, bullet-pointed content. Each block should have 3-6 bullet points that are specific and actionable — not generic filler.

3. **Determine output format**: Use PowerPoint if the user mentions pptx/powerpoint/slides, otherwise default to HTML.

4. **Generate the file** using the appropriate template below, substituting the content into each block.

5. **Write the file(s)** to the current working directory. For PowerPoint, write the Python script and run it.

6. **Tell the user** where the output file is and how to open it.

---

## The 9 Building Blocks

| # | Block | Key Question |
|---|-------|-------------|
| 1 | Key Partners | Who are our key partners and suppliers? What resources/activities do they provide? |
| 2 | Key Activities | What key activities does our value proposition require? |
| 3 | Key Resources | What key resources does our value proposition require? |
| 4 | Value Propositions | What value do we deliver? Which customer problems do we solve? |
| 5 | Customer Relationships | What type of relationship does each segment expect? |
| 6 | Channels | How do we reach our customer segments? |
| 7 | Customer Segments | Who are our most important customers? |
| 8 | Cost Structure | What are the most important costs in our business model? |
| 9 | Revenue Streams | For what value are customers willing to pay? |

---

## Content Quality Guidelines

- **Be specific**: name real partners, channels, and customer groups where possible.
- **Quantify** when known (e.g. "Stripe 2.9% + 30¢ per charge", "SMBs with 10-200 seats").
- **Stay concise**: 3-6 bullets per block, each under ~15 words.
- **Avoid filler**: do not write "various partners" or "multiple revenue streams" without detail.
- **Mark unknowns** with `[To be defined]` so the user can iterate later.
- **Keep the tone** practical and strategy-focused — this is a working canvas, not marketing copy.

---

## HTML Template

Generate a **single, self-contained HTML file** (no external dependencies) using this structure. Replace `COMPANY_NAME` and the placeholder `<li>` items with real content. Keep all CSS, classes, `data-block` attributes, and the inline script exactly as provided so the interactive features keep working.

```html
<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#eef2f8">
<meta name="description" content="Business Model Canvas for COMPANY_NAME, generated with the iXludaTech BMC skill.">
<title>Business Model Canvas — COMPANY_NAME</title>
<style>
  /* ========== DESIGN TOKENS ========== */
  :root {
    --bg: #eef2f8;
    --bg-accent: #e3ebf8;
    --surface: #ffffff;
    --surface-2: #f8fafc;
    --text: #0f172a;
    --muted: #64748b;
    --border: #e2e8f0;
    --border-strong: #cbd5e1;
    --ring: #2563eb;
    --shadow-sm: 0 1px 2px rgba(15, 23, 42, .06);
    --shadow-lg: 0 24px 60px -20px rgba(15, 23, 42, .25);
    --radius: 16px;
    --accent-infra: #2563eb;  --accent-infra-soft: #dbeafe;
    --accent-offer: #7c3aed;  --accent-offer-soft: #ede9fe;
    --accent-cust:  #059669;  --accent-cust-soft:  #d1fae5;
    --accent-cost:  #dc2626;  --accent-cost-soft:  #fee2e2;
    --accent-rev:   #d97706;  --accent-rev-soft:   #fef3c7;
  }

  [data-theme="dark"] {
    --bg: #070c16;
    --bg-accent: #0d1524;
    --surface: #0f1a2c;
    --surface-2: #0c1524;
    --text: #e5eaf3;
    --muted: #94a3b8;
    --border: #1e2b40;
    --border-strong: #2b3b55;
    --shadow-lg: 0 24px 60px -20px rgba(0, 0, 0, .7);
    --accent-infra: #60a5fa;  --accent-infra-soft: #132a4d;
    --accent-offer: #a78bfa;  --accent-offer-soft: #241a44;
    --accent-cust:  #34d399;  --accent-cust-soft:  #0d3328;
    --accent-cost:  #f87171;  --accent-cost-soft:  #3a1414;
    --accent-rev:   #fbbf24;  --accent-rev-soft:   #3a2a09;
  }

  /* ========== RESET & BASE ========== */
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    background:
      radial-gradient(1200px 600px at 100% -10%, var(--bg-accent), transparent 60%),
      radial-gradient(900px 500px at -10% 110%, var(--bg-accent), transparent 55%),
      var(--bg);
    color: var(--text);
    min-height: 100vh;
    padding: 20px;
    transition: background-color .2s ease, color .2s ease;
  }

  /* ========== APP BAR / TOOLBAR ========== */
  .app-bar {
    max-width: 1400px;
    margin: 0 auto 14px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 14px;
    flex-wrap: wrap;
  }

  .brand { display: flex; align-items: center; gap: 10px; font-weight: 700; }

  .brand-mark {
    width: 34px; height: 34px;
    border-radius: 10px;
    display: grid; place-items: center;
    color: #fff; font-size: 14px; font-weight: 800;
    background: linear-gradient(135deg, #2563eb, #7c3aed);
    box-shadow: var(--shadow-sm);
    flex-shrink: 0;
  }

  .brand-name { font-size: 15px; letter-spacing: -.01em; }

  .brand-tag {
    font-size: 11px; font-weight: 600; color: var(--muted);
    border: 1px solid var(--border);
    border-radius: 999px;
    padding: 2px 8px;
    margin-left: 4px;
    vertical-align: middle;
  }

  .toolbar { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }

  .hint { font-size: 12px; color: var(--muted); margin-right: 4px; }

  .btn {
    font: inherit; font-size: 13px; font-weight: 600;
    color: var(--text); background: var(--surface);
    border: 1px solid var(--border-strong);
    border-radius: 10px;
    padding: 8px 12px;
    cursor: pointer;
    transition: background .15s ease, border-color .15s ease, transform .05s ease;
  }
  .btn:hover { background: var(--surface-2); border-color: var(--ring); }
  .btn:active { transform: translateY(1px); }
  .btn:focus-visible { outline: 2px solid var(--ring); outline-offset: 2px; }
  .btn-icon { width: 38px; padding: 8px 0; display: grid; place-items: center; font-size: 15px; }

  .menu { position: relative; }
  .menu-panel {
    position: absolute; right: 0; top: calc(100% + 6px);
    min-width: 190px; padding: 6px;
    background: var(--surface);
    border: 1px solid var(--border-strong);
    border-radius: 12px;
    box-shadow: var(--shadow-lg);
    display: none; z-index: 50;
  }
  .menu-panel.open { display: block; }
  .menu-panel button {
    display: block; width: 100%; text-align: left;
    font: inherit; font-size: 13px; color: var(--text);
    background: none; border: 0; border-radius: 8px;
    padding: 9px 10px; cursor: pointer;
  }
  .menu-panel button:hover { background: var(--surface-2); }
  .menu-panel button:focus-visible { outline: 2px solid var(--ring); outline-offset: -2px; }

  /* ========== CANVAS WRAPPER ========== */
  .canvas-wrapper { max-width: 1400px; margin: 0 auto; }

  .canvas-title {
    text-align: center;
    font-size: clamp(24px, 3vw, 34px);
    font-weight: 800;
    letter-spacing: -.03em;
    margin: 6px 0 4px;
    color: var(--text);
  }

  .canvas-subtitle {
    text-align: center;
    font-size: 14px;
    color: var(--muted);
    margin-bottom: 22px;
  }

  /* ========== EDITABLE ELEMENTS ========== */
  [contenteditable="true"] {
    outline: none;
    border-radius: 6px;
    transition: background .15s ease, box-shadow .15s ease;
  }
  [contenteditable="true"]:hover { background: rgba(37, 99, 235, .06); }
  [contenteditable="true"]:focus { background: var(--surface-2); box-shadow: 0 0 0 2px var(--ring); }

  /* ========== GRID LAYOUT (do not change) ========== */
  .canvas {
    display: grid;
    grid-template-columns: repeat(10, 1fr);
    grid-template-rows: repeat(6, 1fr);
    gap: 0;
    border: 1px solid var(--border-strong);
    border-radius: var(--radius);
    overflow: hidden;
    background: var(--surface);
    box-shadow: var(--shadow-lg);
    aspect-ratio: 5 / 3;
    min-height: 600px;
  }

  /* ========== BLOCK BASE ========== */
  .block {
    padding: 14px 14px 12px;
    border: 1px solid var(--border);
    border-top: 3px solid var(--accent);
    display: flex;
    flex-direction: column;
    overflow: hidden;
    background: var(--surface);
    transition: background .2s ease;
  }
  .block:hover { background: var(--surface-2); }

  .block-header { display: flex; align-items: center; gap: 8px; margin-bottom: 8px; flex-shrink: 0; }

  .block-icon {
    width: 28px; height: 28px;
    border-radius: 8px;
    display: grid; place-items: center;
    font-size: 14px;
    flex-shrink: 0;
    background: var(--accent-soft);
    color: var(--accent);
  }

  .block-label {
    font-size: 11px;
    font-weight: 800;
    text-transform: uppercase;
    letter-spacing: .09em;
    color: var(--text);
  }

  .add-item {
    margin-left: auto;
    width: 22px; height: 22px;
    border-radius: 6px;
    border: 1px solid var(--border);
    background: transparent;
    color: var(--muted);
    font-size: 14px; line-height: 1;
    cursor: pointer;
    opacity: 0;
    flex-shrink: 0;
    transition: opacity .15s ease, background .15s ease, color .15s ease, border-color .15s ease;
  }
  .block:hover .add-item, .add-item:focus-visible { opacity: 1; }
  .add-item:hover { background: var(--accent-soft); color: var(--accent); border-color: var(--accent); }
  .add-item:focus-visible { outline: 2px solid var(--ring); outline-offset: 1px; }

  .block-content { flex: 1; overflow: auto; }

  .items { list-style: none; display: flex; flex-direction: column; gap: 2px; }

  .items li {
    font-size: 12px;
    line-height: 1.5;
    padding: 4px 6px 4px 16px;
    position: relative;
    color: var(--muted);
    border-radius: 6px;
  }
  .items li::before {
    content: "";
    position: absolute;
    left: 5px; top: .72em;
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--accent);
    opacity: .55;
  }
  .items li:empty::before { display: none; }
  .items li:empty::after { content: "Add item…"; opacity: .6; }

  /* ========== GRID POSITIONS (Osterwalder Layout — do not change) ========== */
  .block--kp  { grid-column: 1 / 3;   grid-row: 1 / 5; }
  .block--ka  { grid-column: 3 / 5;   grid-row: 1 / 3; }
  .block--kr  { grid-column: 3 / 5;   grid-row: 3 / 5; }
  .block--vp  { grid-column: 5 / 7;   grid-row: 1 / 5; }
  .block--cr  { grid-column: 7 / 9;   grid-row: 1 / 3; }
  .block--ch  { grid-column: 7 / 9;   grid-row: 3 / 5; }
  .block--cs  { grid-column: 9 / 11;  grid-row: 1 / 5; }
  .block--cost { grid-column: 1 / 6;  grid-row: 5 / 7; }
  .block--rev  { grid-column: 6 / 11; grid-row: 5 / 7; }

  /* ========== COLOR CODING ========== */
  .block--kp, .block--ka, .block--kr { --accent: var(--accent-infra); --accent-soft: var(--accent-infra-soft); }
  .block--vp { --accent: var(--accent-offer); --accent-soft: var(--accent-offer-soft); }
  .block--cr, .block--ch, .block--cs { --accent: var(--accent-cust); --accent-soft: var(--accent-cust-soft); }
  .block--cost { --accent: var(--accent-cost); --accent-soft: var(--accent-cost-soft); }
  .block--rev { --accent: var(--accent-rev); --accent-soft: var(--accent-rev-soft); }

  /* ========== FOOTER ========== */
  .canvas-footer { text-align: center; margin-top: 14px; font-size: 11px; color: var(--muted); }

  /* ========== RESPONSIVE (screen only) ========== */
  @media screen and (max-width: 960px) {
    body { padding: 12px; }
    .hint { display: none; }
    .canvas { grid-template-columns: 1fr; grid-template-rows: none; aspect-ratio: auto; min-height: 0; }
    .block { grid-column: auto !important; grid-row: auto !important; min-height: 140px; }
    .block-content { overflow: visible; }
    .add-item { opacity: 1; }
    .canvas-title { font-size: 24px; }
  }

  /* ========== PRINT ========== */
  @media print {
    :root, [data-theme="dark"] {
      --bg: #fff; --bg-accent: #fff;
      --surface: #fff; --surface-2: #fff;
      --text: #0f172a; --muted: #4b5563;
      --border: #e5e7eb; --border-strong: #374151;
      --accent-infra: #2563eb; --accent-infra-soft: #dbeafe;
      --accent-offer: #7c3aed; --accent-offer-soft: #ede9fe;
      --accent-cust:  #059669; --accent-cust-soft:  #d1fae5;
      --accent-cost:  #dc2626; --accent-cost-soft:  #fee2e2;
      --accent-rev:   #d97706; --accent-rev-soft:   #fef3c7;
    }
    body { background: #fff; padding: 0; -webkit-print-color-adjust: exact; print-color-adjust: exact; }
    .app-bar, .add-item { display: none !important; }
    .canvas { box-shadow: none; border-radius: 0; min-height: auto; }
    .canvas-wrapper { max-width: 100%; }
    .block, .block:hover { background: #fff !important; }
    [contenteditable="true"]:hover, [contenteditable="true"]:focus { background: transparent; box-shadow: none; }
    .canvas-title { margin-top: 0; }
    @page { size: A4 landscape; margin: 10mm; }
  }

  /* ========== REDUCED MOTION ========== */
  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after { transition: none !important; animation: none !important; }
  }
</style>
</head>
<body>

<div class="app-bar">
  <div class="brand">
    <span class="brand-mark" aria-hidden="true">iX</span>
    <span class="brand-name">iXludaTech <span class="brand-tag">BMC</span></span>
  </div>
  <div class="toolbar">
    <span class="hint" aria-hidden="true">Click any text to edit</span>
    <button class="btn btn-icon" id="theme-toggle" type="button" title="Toggle dark mode" aria-label="Toggle dark mode">🌙</button>
    <button class="btn" type="button" onclick="window.print()">Print / PDF</button>
    <div class="menu">
      <button class="btn" type="button" id="export-btn" aria-haspopup="true" aria-expanded="false">Export ▾</button>
      <div class="menu-panel" id="export-menu" role="menu">
        <button type="button" role="menuitem" data-export="html">Download HTML</button>
        <button type="button" role="menuitem" data-export="json">Download JSON</button>
        <button type="button" role="menuitem" data-export="md">Download Markdown</button>
      </div>
    </div>
  </div>
</div>

<main class="canvas-wrapper">
  <h1 class="canvas-title" contenteditable="true" spellcheck="false">COMPANY_NAME</h1>
  <p class="canvas-subtitle" contenteditable="true" spellcheck="false">Business Model Canvas</p>

  <div class="canvas" role="region" aria-label="Business Model Canvas">

    <!-- KEY PARTNERS -->
    <section class="block block--kp" data-block="Key Partners" aria-labelledby="lbl-kp">
      <div class="block-header">
        <span class="block-icon" aria-hidden="true">🤝</span>
        <h2 class="block-label" id="lbl-kp">Key Partners</h2>
        <button class="add-item" type="button" aria-label="Add item to Key Partners" title="Add item">+</button>
      </div>
      <div class="block-content">
        <ul class="items">
          <li contenteditable="true">Partner item 1</li>
          <li contenteditable="true">Partner item 2</li>
          <li contenteditable="true">Partner item 3</li>
        </ul>
      </div>
    </section>

    <!-- KEY ACTIVITIES -->
    <section class="block block--ka" data-block="Key Activities" aria-labelledby="lbl-ka">
      <div class="block-header">
        <span class="block-icon" aria-hidden="true">⚙️</span>
        <h2 class="block-label" id="lbl-ka">Key Activities</h2>
        <button class="add-item" type="button" aria-label="Add item to Key Activities" title="Add item">+</button>
      </div>
      <div class="block-content">
        <ul class="items">
          <li contenteditable="true">Activity item 1</li>
          <li contenteditable="true">Activity item 2</li>
          <li contenteditable="true">Activity item 3</li>
        </ul>
      </div>
    </section>

    <!-- KEY RESOURCES -->
    <section class="block block--kr" data-block="Key Resources" aria-labelledby="lbl-kr">
      <div class="block-header">
        <span class="block-icon" aria-hidden="true">🔑</span>
        <h2 class="block-label" id="lbl-kr">Key Resources</h2>
        <button class="add-item" type="button" aria-label="Add item to Key Resources" title="Add item">+</button>
      </div>
      <div class="block-content">
        <ul class="items">
          <li contenteditable="true">Resource item 1</li>
          <li contenteditable="true">Resource item 2</li>
          <li contenteditable="true">Resource item 3</li>
        </ul>
      </div>
    </section>

    <!-- VALUE PROPOSITIONS -->
    <section class="block block--vp" data-block="Value Propositions" aria-labelledby="lbl-vp">
      <div class="block-header">
        <span class="block-icon" aria-hidden="true">🎁</span>
        <h2 class="block-label" id="lbl-vp">Value Propositions</h2>
        <button class="add-item" type="button" aria-label="Add item to Value Propositions" title="Add item">+</button>
      </div>
      <div class="block-content">
        <ul class="items">
          <li contenteditable="true">Value prop item 1</li>
          <li contenteditable="true">Value prop item 2</li>
          <li contenteditable="true">Value prop item 3</li>
        </ul>
      </div>
    </section>

    <!-- CUSTOMER RELATIONSHIPS -->
    <section class="block block--cr" data-block="Customer Relationships" aria-labelledby="lbl-cr">
      <div class="block-header">
        <span class="block-icon" aria-hidden="true">❤️</span>
        <h2 class="block-label" id="lbl-cr">Customer Relationships</h2>
        <button class="add-item" type="button" aria-label="Add item to Customer Relationships" title="Add item">+</button>
      </div>
      <div class="block-content">
        <ul class="items">
          <li contenteditable="true">Relationship item 1</li>
          <li contenteditable="true">Relationship item 2</li>
          <li contenteditable="true">Relationship item 3</li>
        </ul>
      </div>
    </section>

    <!-- CHANNELS -->
    <section class="block block--ch" data-block="Channels" aria-labelledby="lbl-ch">
      <div class="block-header">
        <span class="block-icon" aria-hidden="true">🚚</span>
        <h2 class="block-label" id="lbl-ch">Channels</h2>
        <button class="add-item" type="button" aria-label="Add item to Channels" title="Add item">+</button>
      </div>
      <div class="block-content">
        <ul class="items">
          <li contenteditable="true">Channel item 1</li>
          <li contenteditable="true">Channel item 2</li>
          <li contenteditable="true">Channel item 3</li>
        </ul>
      </div>
    </section>

    <!-- CUSTOMER SEGMENTS -->
    <section class="block block--cs" data-block="Customer Segments" aria-labelledby="lbl-cs">
      <div class="block-header">
        <span class="block-icon" aria-hidden="true">👥</span>
        <h2 class="block-label" id="lbl-cs">Customer Segments</h2>
        <button class="add-item" type="button" aria-label="Add item to Customer Segments" title="Add item">+</button>
      </div>
      <div class="block-content">
        <ul class="items">
          <li contenteditable="true">Segment item 1</li>
          <li contenteditable="true">Segment item 2</li>
          <li contenteditable="true">Segment item 3</li>
        </ul>
      </div>
    </section>

    <!-- COST STRUCTURE -->
    <section class="block block--cost" data-block="Cost Structure" aria-labelledby="lbl-cost">
      <div class="block-header">
        <span class="block-icon" aria-hidden="true">💰</span>
        <h2 class="block-label" id="lbl-cost">Cost Structure</h2>
        <button class="add-item" type="button" aria-label="Add item to Cost Structure" title="Add item">+</button>
      </div>
      <div class="block-content">
        <ul class="items">
          <li contenteditable="true">Cost item 1</li>
          <li contenteditable="true">Cost item 2</li>
          <li contenteditable="true">Cost item 3</li>
        </ul>
      </div>
    </section>

    <!-- REVENUE STREAMS -->
    <section class="block block--rev" data-block="Revenue Streams" aria-labelledby="lbl-rev">
      <div class="block-header">
        <span class="block-icon" aria-hidden="true">💵</span>
        <h2 class="block-label" id="lbl-rev">Revenue Streams</h2>
        <button class="add-item" type="button" aria-label="Add item to Revenue Streams" title="Add item">+</button>
      </div>
      <div class="block-content">
        <ul class="items">
          <li contenteditable="true">Revenue item 1</li>
          <li contenteditable="true">Revenue item 2</li>
          <li contenteditable="true">Revenue item 3</li>
        </ul>
      </div>
    </section>

  </div>

  <div class="canvas-footer">
    © <span id="year">2026</span> iXludaTech · Business Model Canvas based on Strategyzer AG &mdash; strategyzer.com
  </div>
</main>

<script>
(function () {
  var root = document.documentElement;
  var themeBtn = document.getElementById('theme-toggle');
  var exportBtn = document.getElementById('export-btn');
  var exportMenu = document.getElementById('export-menu');
  var STORAGE_KEY = 'ixludatech-bmc-theme';

  function applyTheme(theme) {
    root.setAttribute('data-theme', theme);
    if (themeBtn) {
      themeBtn.textContent = theme === 'dark' ? '☀️' : '🌙';
      themeBtn.setAttribute('aria-label', theme === 'dark' ? 'Switch to light theme' : 'Switch to dark theme');
      themeBtn.setAttribute('title', theme === 'dark' ? 'Switch to light theme' : 'Switch to dark theme');
    }
    var meta = document.querySelector('meta[name="theme-color"]');
    if (meta) meta.setAttribute('content', theme === 'dark' ? '#070c16' : '#eef2f8');
  }

  var savedTheme = null;
  try { savedTheme = localStorage.getItem(STORAGE_KEY); } catch (e) {}
  var prefersDark = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches;
  applyTheme(savedTheme || (prefersDark ? 'dark' : 'light'));

  if (themeBtn) {
    themeBtn.addEventListener('click', function () {
      var next = root.getAttribute('data-theme') === 'dark' ? 'light' : 'dark';
      applyTheme(next);
      try { localStorage.setItem(STORAGE_KEY, next); } catch (e) {}
    });
  }

  function getData() {
    var titleEl = document.querySelector('.canvas-title');
    var subtitleEl = document.querySelector('.canvas-subtitle');
    var blocks = {};
    document.querySelectorAll('.block').forEach(function (block) {
      var key = block.getAttribute('data-block');
      if (!key) {
        var labelEl = block.querySelector('.block-label');
        key = labelEl ? labelEl.textContent : 'Block';
      }
      var items = [];
      block.querySelectorAll('.items li').forEach(function (li) {
        var text = (li.textContent || '').trim();
        if (text) items.push(text);
      });
      blocks[key.trim()] = items;
    });
    return {
      formatVersion: 2,
      company: titleEl ? titleEl.textContent.trim() : '',
      subtitle: subtitleEl ? subtitleEl.textContent.trim() : 'Business Model Canvas',
      generatedAt: new Date().toISOString(),
      generator: 'iXludaTech Business Model Canvas skill',
      blocks: blocks
    };
  }

  function slugify(value) {
    return (value || 'bmc').toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-+|-+$/g, '') || 'bmc';
  }

  function download(filename, content, type) {
    var blob = new Blob([content], { type: type + ';charset=utf-8' });
    var url = URL.createObjectURL(blob);
    var a = document.createElement('a');
    a.href = url;
    a.download = filename;
    document.body.appendChild(a);
    a.click();
    a.remove();
    setTimeout(function () { URL.revokeObjectURL(url); }, 1500);
  }

  function exportHTML() {
    var data = getData();
    var clone = root.cloneNode(true);
    clone.querySelectorAll('.app-bar, script, .add-item').forEach(function (node) { node.remove(); });
    clone.querySelectorAll('[contenteditable]').forEach(function (node) {
      node.removeAttribute('contenteditable');
      node.removeAttribute('spellcheck');
    });
    download(slugify(data.company) + '-bmc.html', '<!DOCTYPE html>\n' + clone.outerHTML + '\n', 'text/html');
  }

  function exportJSON() {
    var data = getData();
    download(slugify(data.company) + '-bmc.json', JSON.stringify(data, null, 2), 'application/json');
  }

  function exportMarkdown() {
    var data = getData();
    var md = '# ' + data.company + '\n\n_' + data.subtitle + '_\n\n';
    Object.keys(data.blocks).forEach(function (label) {
      md += '## ' + label + '\n\n';
      data.blocks[label].forEach(function (item) { md += '- ' + item + '\n'; });
      md += '\n';
    });
    md += '---\n\nGenerated ' + new Date().toLocaleDateString() + ' with the iXludaTech Business Model Canvas skill.\n';
    download(slugify(data.company) + '-bmc.md', md, 'text/markdown');
  }

  if (exportBtn && exportMenu) {
    exportBtn.addEventListener('click', function (event) {
      event.stopPropagation();
      var open = exportMenu.classList.toggle('open');
      exportBtn.setAttribute('aria-expanded', String(open));
    });
    exportMenu.addEventListener('click', function (event) {
      var target = event.target.closest('[data-export]');
      if (!target) return;
      var kind = target.getAttribute('data-export');
      if (kind === 'html') exportHTML();
      else if (kind === 'json') exportJSON();
      else if (kind === 'md') exportMarkdown();
      exportMenu.classList.remove('open');
      exportBtn.setAttribute('aria-expanded', 'false');
    });
    document.addEventListener('click', function (event) {
      if (!exportMenu.contains(event.target) && event.target !== exportBtn) {
        exportMenu.classList.remove('open');
        exportBtn.setAttribute('aria-expanded', 'false');
      }
    });
  }

  document.querySelectorAll('.items').forEach(function (list) {
    list.addEventListener('keydown', function (event) {
      var li = event.target.closest('li');
      if (!li) return;
      if (event.key === 'Enter') {
        event.preventDefault();
        var next = document.createElement('li');
        next.setAttribute('contenteditable', 'true');
        li.after(next);
        next.focus();
      } else if (event.key === 'Backspace' && !(li.textContent || '').trim() && list.children.length > 1) {
        event.preventDefault();
        var prev = li.previousElementSibling || list.lastElementChild;
        li.remove();
        if (prev) prev.focus();
      }
    });
  });

  document.querySelectorAll('.add-item').forEach(function (btn) {
    btn.addEventListener('click', function () {
      var block = btn.closest('.block');
      var list = block ? block.querySelector('.items') : null;
      if (!list) return;
      var li = document.createElement('li');
      li.setAttribute('contenteditable', 'true');
      list.appendChild(li);
      li.focus();
    });
  });

  document.addEventListener('keydown', function (event) {
    if ((event.metaKey || event.ctrlKey) && (event.key === 's' || event.key === 'S')) {
      event.preventDefault();
      exportHTML();
    }
  });

  var yearEl = document.getElementById('year');
  if (yearEl) yearEl.textContent = new Date().getFullYear();
})();
</script>

</body>
</html>
```

---

## HTML Generation Instructions

When generating the HTML canvas:

1. **Replace `COMPANY_NAME`** with the actual company or project name (in `<title>`, the meta description, and the `.canvas-title`).
2. **Replace every placeholder `<li>`** with real, specific bullet points. Use 3-6 bullets per block and keep each under ~15 words.
3. **Do NOT change** the CSS grid positions, color tokens, class names, `data-block` attributes, toolbar, or inline script. The layout must match the Osterwalder/Strategyzer template, and the script powers editing, theming, and export.
4. **Write the complete HTML file** to disk. Default filename: `bmc-output.html` (or let the user choose).
5. **If the user provides partial information**, fill what you can and mark unknowns with `[To be defined]`.
6. **For multiple business models or comparisons**, generate separate HTML files (e.g. `bmc-model-a.html`, `bmc-model-b.html`).
7. **The subtitle is editable** — keep "Business Model Canvas" unless the user asks for a different framing.

## Interactive Features Reference

Document these for the user when you deliver the file:

| Feature | How to use |
|---------|------------|
| Edit content | Click any title or bullet, type directly |
| Add a bullet | Press **Enter** at the end of a bullet, or hover a block and click **+** |
| Remove a bullet | Clear the text and press **Backspace** |
| Toggle theme | Click the 🌙 / ☀️ button (choice is remembered) |
| Download HTML | **Export ▾ → Download HTML** (or **Ctrl/Cmd + S**) |
| Download JSON | **Export ▾ → Download JSON** (structured data for integrations) |
| Download Markdown | **Export ▾ → Download Markdown** (docs, wikis, PRs) |
| Print / PDF | **Print / PDF** button — landscape A4, colors preserved |

## Branding & Customization

The generated canvas is branded **iXludaTech** in the app bar and footer. To rebrand:

- Change `.brand-mark` text and `.brand-name` in the toolbar.
- Change the footer text inside `.canvas-footer`.
- Update the `<meta name="description">` and `<title>`.

To change colors, edit the design tokens in `:root` and `[data-theme="dark"]`. Keep the semantic accent variables (`--accent-infra`, `--accent-offer`, `--accent-cust`, `--accent-cost`, `--accent-rev`) so the block color classes keep working. Do not hardcode colors inside block rules.

Keep the Strategyzer attribution in the footer unless the user explicitly asks to remove it.

---

## Non-Negotiable Rules

1. **All 9 blocks must have content** — never leave a block empty.
2. **Bullet points must be specific** to the business, not generic filler.
3. **The HTML must be self-contained** — zero external dependencies.
4. **Print styles must be preserved** for landscape PDF export.
5. **Never modify the CSS grid layout** — the positions match the official Strategyzer template exactly.
6. **Never remove the interactive toolbar or inline script** — they provide editing, theming, and export.

## Quality Checklist

Before writing the file, verify:
- All 9 blocks have content (no empty blocks)
- Bullet points are specific to the business, not generic
- Company name appears in the title, meta description, and heading
- For HTML: valid and self-contained, grid positions unchanged, toolbar + inline script intact, print styles preserved
- For PowerPoint: script runs without errors, `.pptx` opens in PowerPoint/Google Slides/Keynote

---

## PowerPoint Template

When the user requests PowerPoint / pptx / slides output, generate a Python script that uses `python-pptx` to create the canvas. Write the script to `generate_bmc.py`, then run it.

**First, ensure python-pptx is installed:**

```bash
pip install python-pptx
```

**Then generate and run this script** (replacing `COMPANY_NAME` and all placeholder bullets with real content):

```python
from pptx import Presentation
from pptx.util import Inches, Pt
from pptx.dml.color import RGBColor
from pptx.enum.text import PP_ALIGN

prs = Presentation()
prs.slide_width = Inches(16)
prs.slide_height = Inches(9)

# ========== DOCUMENT METADATA ==========
prs.core_properties.title = "COMPANY_NAME - Business Model Canvas"
prs.core_properties.author = "iXludaTech"
prs.core_properties.subject = "Business Model Canvas"
prs.core_properties.comments = "Generated with the iXludaTech Business Model Canvas skill."
prs.core_properties.category = "Business Strategy"

slide = prs.slides.add_slide(prs.slide_layouts[6])  # Blank layout

# ========== COLORS ==========
COLORS = {
    "infrastructure": {"bg": RGBColor(0xDB, 0xEA, 0xFE), "icon_bg": RGBColor(0x25, 0x63, 0xEB), "bullet": RGBColor(0x93, 0xC5, 0xFD)},
    "offering":       {"bg": RGBColor(0xED, 0xE9, 0xFE), "icon_bg": RGBColor(0x7C, 0x3A, 0xED), "bullet": RGBColor(0xC4, 0xB5, 0xFD)},
    "customer":       {"bg": RGBColor(0xD1, 0xFA, 0xE5), "icon_bg": RGBColor(0x05, 0x96, 0x69), "bullet": RGBColor(0x6E, 0xE7, 0xB7)},
    "cost":           {"bg": RGBColor(0xFE, 0xE2, 0xE2), "icon_bg": RGBColor(0xDC, 0x26, 0x26), "bullet": RGBColor(0xFC, 0xA5, 0xA5)},
    "revenue":        {"bg": RGBColor(0xFE, 0xF3, 0xC7), "icon_bg": RGBColor(0xD9, 0x77, 0x06), "bullet": RGBColor(0xFC, 0xD3, 0x4D)},
}
WHITE = RGBColor(0xFF, 0xFF, 0xFF)
DARK = RGBColor(0x1A, 0x1A, 0x2E)
GRAY = RGBColor(0x4B, 0x55, 0x63)
BORDER = RGBColor(0xE5, 0xE7, 0xEB)

# ========== LAYOUT GRID ==========
MARGIN_LEFT = Inches(0.5)
MARGIN_TOP = Inches(1.2)
CANVAS_W = Inches(15.0)
CANVAS_H = Inches(7.3)

COL_W = CANVAS_W / 10
ROW_H = CANVAS_H / 6

BLOCKS = {
    "Key Partners":            (0, 0, 2, 4, "infrastructure"),
    "Key Activities":          (2, 0, 2, 2, "infrastructure"),
    "Key Resources":           (2, 2, 2, 2, "infrastructure"),
    "Value Propositions":      (4, 0, 2, 4, "offering"),
    "Customer Relationships":  (6, 0, 2, 2, "customer"),
    "Channels":                (6, 2, 2, 2, "customer"),
    "Customer Segments":       (8, 0, 2, 4, "customer"),
    "Cost Structure":          (0, 4, 5, 2, "cost"),
    "Revenue Streams":         (5, 4, 5, 2, "revenue"),
}

# ========== CONTENT — REPLACE THESE ==========
CONTENT = {
    "Key Partners": [
        "Partner item 1",
        "Partner item 2",
        "Partner item 3",
    ],
    "Key Activities": [
        "Activity item 1",
        "Activity item 2",
        "Activity item 3",
    ],
    "Key Resources": [
        "Resource item 1",
        "Resource item 2",
        "Resource item 3",
    ],
    "Value Propositions": [
        "Value prop item 1",
        "Value prop item 2",
        "Value prop item 3",
    ],
    "Customer Relationships": [
        "Relationship item 1",
        "Relationship item 2",
        "Relationship item 3",
    ],
    "Channels": [
        "Channel item 1",
        "Channel item 2",
        "Channel item 3",
    ],
    "Customer Segments": [
        "Segment item 1",
        "Segment item 2",
        "Segment item 3",
    ],
    "Cost Structure": [
        "Cost item 1",
        "Cost item 2",
        "Cost item 3",
    ],
    "Revenue Streams": [
        "Revenue item 1",
        "Revenue item 2",
        "Revenue item 3",
    ],
}

# ========== TITLE ==========
txBox = slide.shapes.add_textbox(MARGIN_LEFT, Inches(0.3), CANVAS_W, Inches(0.5))
tf = txBox.text_frame
tf.word_wrap = True
p = tf.paragraphs[0]
p.text = "COMPANY_NAME"
p.font.size = Pt(28)
p.font.bold = True
p.font.color.rgb = DARK
p.alignment = PP_ALIGN.CENTER

txBox2 = slide.shapes.add_textbox(MARGIN_LEFT, Inches(0.75), CANVAS_W, Inches(0.3))
tf2 = txBox2.text_frame
p2 = tf2.paragraphs[0]
p2.text = "Business Model Canvas"
p2.font.size = Pt(14)
p2.font.color.rgb = RGBColor(0x6B, 0x72, 0x80)
p2.alignment = PP_ALIGN.CENTER

# ========== iXludaTech BRAND ==========
brand = slide.shapes.add_textbox(MARGIN_LEFT + CANVAS_W - Inches(1.6), Inches(0.34), Inches(1.6), Inches(0.28))
bp = brand.text_frame.paragraphs[0]
bp.text = "iXludaTech"
bp.font.size = Pt(10)
bp.font.bold = True
bp.font.color.rgb = RGBColor(0x25, 0x63, 0xEB)
bp.alignment = PP_ALIGN.RIGHT


def add_block(name, col, row, col_span, row_span, color_key, items):
    """Add a single BMC block as a shape with text."""
    left = MARGIN_LEFT + int(col * COL_W)
    top = MARGIN_TOP + int(row * ROW_H)
    width = int(col_span * COL_W)
    height = int(row_span * ROW_H)

    colors = COLORS[color_key]

    # Background rectangle
    shape = slide.shapes.add_shape(1, left, top, width, height)  # 1 = rectangle
    shape.fill.solid()
    shape.fill.fore_color.rgb = WHITE
    shape.line.color.rgb = BORDER
    shape.line.width = Pt(1)

    # Color accent bar at top
    accent = slide.shapes.add_shape(1, left, top, width, Inches(0.06))
    accent.fill.solid()
    accent.fill.fore_color.rgb = colors["icon_bg"]
    accent.line.fill.background()

    # Text frame
    txBox = slide.shapes.add_textbox(
        left + Inches(0.15),
        top + Inches(0.15),
        width - Inches(0.3),
        height - Inches(0.3),
    )
    tf = txBox.text_frame
    tf.word_wrap = True

    # Block label
    p = tf.paragraphs[0]
    p.text = name.upper()
    p.font.size = Pt(8)
    p.font.bold = True
    p.font.color.rgb = RGBColor(0x37, 0x41, 0x51)
    p.space_after = Pt(6)

    # Bullet items
    for item in items:
        p = tf.add_paragraph()
        p.text = f"  {item}"
        p.font.size = Pt(9)
        p.font.color.rgb = GRAY
        p.space_before = Pt(2)
        p.space_after = Pt(2)
        p.level = 0


# ========== BUILD BLOCKS ==========
for name, (col, row, col_span, row_span, color_key) in BLOCKS.items():
    add_block(name, col, row, col_span, row_span, color_key, CONTENT[name])

# ========== FOOTER ==========
footer = slide.shapes.add_textbox(MARGIN_LEFT, Inches(8.6), CANVAS_W, Inches(0.3))
ft = footer.text_frame
fp = ft.paragraphs[0]
fp.text = "iXludaTech Business Model Canvas  |  Based on Strategyzer AG - strategyzer.com"
fp.font.size = Pt(8)
fp.font.color.rgb = RGBColor(0x9C, 0xA3, 0xAF)
fp.alignment = PP_ALIGN.CENTER

# Speaker notes
slide.notes_slide.notes_text_frame.text = (
    "Generated with the iXludaTech Business Model Canvas skill. "
    "Canvas structure based on the Osterwalder/Strategyzer Business Model Canvas."
)

# ========== SAVE ==========
prs.save("bmc-output.pptx")
print("Created bmc-output.pptx")
```

### PowerPoint Generation Instructions

When generating PowerPoint output:

1. **Replace `COMPANY_NAME`** in the title and `core_properties` with the actual company/project name.

2. **Replace all items in the `CONTENT` dictionary** with real, specific bullet points for the business.

3. **Write the script** to `generate_bmc.py` in the current working directory.

4. **Run `pip install python-pptx`** if not already installed, then **run the script** with `python generate_bmc.py`.

5. **Tell the user** the file is at `bmc-output.pptx` and can be opened in PowerPoint, Google Slides, or Keynote.

6. **Do NOT modify the layout constants, color scheme, or block positions** — they match the Osterwalder/Strategyzer grid.

7. **If generating both formats**, produce both `bmc-output.html` and `bmc-output.pptx`.
