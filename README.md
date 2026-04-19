# Claude Skills — Reference Guide

---

## How to Use a Skill

You have two options:

- **Type the slash command** directly — for example, /docx or /pdf — to force that skill immediately.
- **Just describe what you want** — Claude will detect the right skill and invoke it automatically based on what you say.

The trigger phrases listed under each skill below are examples of what activates each one automatically.

---

# CREATIVE & DESIGN

---

## Algorithmic Art

Generates interactive generative art — flow fields, particle systems, noise animations — delivered as a self-contained HTML file with live seed controls and parameter sliders.

- **Best for** — Code-generated visual art, creative projects, artistic data visualizations
- **Trigger by saying** — "create generative art", "make a flow field", "build a particle system"
- **Slash command** — /algorithmic-art
- **Why it's useful** — Every piece is seed-controlled, so you can explore hundreds of variations without re-running anything

---

## Canvas Design

Creates static, museum-quality visual designs — posters, art prints, brand materials — output as PDF or PNG using a philosophy-first creative process.

- **Best for** — Posters, event flyers, abstract art, any designed static piece
- **Trigger by saying** — "create a poster", "design a piece of art", "make a visual"
- **Slash command** — /canvas-design
- **Why it's useful** — Uses a two-pass process (philosophy then execution) to produce gallery-quality work rather than generic AI output

---

## Frontend Design

Builds production-grade web interfaces — components, landing pages, dashboards, full apps — with distinctive aesthetics, bold typography, and custom animations.

- **Best for** — Any web UI you want to look genuinely designed, not templated
- **Trigger by saying** — "build a webpage", "create a landing page", "make a React component", "design a dashboard"
- **Slash command** — /frontend-design
- **Why it's useful** — Enforces a deliberate aesthetic direction; actively avoids the clichéd purple-gradient AI look

---

## Theme Factory

Applies one of 10 professional color and font themes to any artifact — slides, documents, HTML pages. Themes include Ocean Depths, Midnight Galaxy, Desert Rose, and more. Can also generate a custom theme.

- **Best for** — Polishing any artifact with a consistent, professional visual style
- **Trigger by saying** — "apply a theme to this", "style this with a theme", "I want a dark professional look"
- **Slash command** — /theme-factory
- **Why it's useful** — Pre-tested color palettes paired with matching fonts — no guesswork on what looks good together

---

## Brand Guidelines

Applies Anthropic's official brand identity — Poppins headings, Lora body text, and the official color palette (dark charcoal, warm white, orange, blue, green) — to any artifact.

- **Best for** — Anything that needs to look like it came from Anthropic
- **Trigger by saying** — "apply Anthropic branding", "use Anthropic brand colors", "make this look like Anthropic"
- **Slash command** — /brand-guidelines
- **Why it's useful** — Uses exact official hex values and font rules, not approximations

---

# DOCUMENTS & FILES

---

## Word Documents — docx

Creates, reads, edits, and manipulates Word files with full formatting support — tables of contents, tracked changes, comments, footnotes, headers, footers, images, multi-column layouts, and hyperlinks.

- **Best for** — Any time the output needs to be a proper .docx file
- **Trigger by saying** — "create a Word doc", "write a report", "edit this Word file", "add tracked changes"
- **Slash command** — /docx
- **Why it's useful** — Handles complex Word formatting programmatically, including tracked changes with author names and proper bullet list numbering

---

## PDF

Works with PDF files — reading content, extracting text, creating new PDFs, filling forms, and merging documents.

- **Best for** — Anything involving a .pdf file
- **Trigger by saying** — "read this PDF", "extract text from PDF", "create a PDF", "fill out this form"
- **Slash command** — /pdf
- **Why it's useful** — Handles PDFs at a structural level, including form fields and multi-page operations

---

## PowerPoint — pptx

Creates and edits PowerPoint presentations — slides, layouts, charts, images, animations, and master slide templates.

- **Best for** — Any time the output needs to be a .pptx file
- **Trigger by saying** — "create a PowerPoint", "make slides", "build a presentation", "edit this presentation"
- **Slash command** — /pptx
- **Why it's useful** — Proper slide control with correct aspect ratios, chart data binding, and master layout support

---

## Excel Spreadsheets — xlsx

Creates and edits Excel files — formulas, charts, multiple sheets, conditional formatting, and pivot tables.

- **Best for** — Any time the output needs to be a real .xlsx file
- **Trigger by saying** — "create a spreadsheet", "make an Excel file", "build a report in Excel"
- **Slash command** — /xlsx
- **Why it's useful** — Produces real Excel files with working formulas — not just CSV exports

---

# WRITING & COMMUNICATION

---

## Doc Co-Authoring

Runs a structured three-stage workflow for writing important documents — stage one gathers context, stage two builds the doc section by section through brainstorming and refinement, stage three tests it with a fresh Claude to catch blind spots.

- **Best for** — PRDs, design docs, decision docs, RFCs, proposals, technical specs
- **Trigger by saying** — "help me write a doc", "draft a design doc", "write a proposal", "create a spec"
- **Slash command** — /doc-coauthoring
- **Why it's useful** — The reader-testing stage catches assumptions the author doesn't notice, so the final doc is clear to anyone who wasn't part of writing it

---

## Internal Comms

Writes structured internal company communications in the right format — 3P updates (Progress, Plans, Problems), newsletters, status reports, leadership updates, FAQ responses, and incident reports.

- **Best for** — Any internal communication where format and professionalism matter
- **Trigger by saying** — "write a 3P update", "draft a status report", "write an incident report", "create a newsletter"
- **Slash command** — /internal-comms
- **Why it's useful** — Follows established formats so your comms are easy to skim and look professional every time

---

# DEVELOPER TOOLS

---

## Claude API

Builds, debugs, and optimizes code that uses the Anthropic API — supports Python, TypeScript, Java, Go, Ruby, C#, PHP, and cURL. Covers prompt caching, streaming, tool use, structured outputs, Managed Agents, batch processing, and model migration.

- **Best for** — Writing or fixing any code that calls the Claude API
- **Trigger by saying** — "build a Claude API app", "set up prompt caching", "migrate to Opus 4.7" — or auto-triggers when your code imports the Anthropic SDK
- **Slash command** — /claude-api
- **Why it's useful** — Knows the exact current model IDs, deprecation rules, and breaking changes across versions so you don't have to look them up

---

## MCP Builder

Guides you through building a complete MCP (Model Context Protocol) server — from researching the target API and designing tools, to TypeScript or Python implementation, testing with MCP Inspector, and writing evaluations.

- **Best for** — Exposing any external API or service as Claude-compatible tools
- **Trigger by saying** — "build an MCP server", "create an MCP integration for X", "make Claude work with X API"
- **Slash command** — /mcp-builder
- **Why it's useful** — Covers the full four-phase process including evaluation creation; you end up with a tested server, not just boilerplate

---

## Web Artifacts Builder

Builds complex multi-component HTML artifacts using React 18, TypeScript, Tailwind CSS, and shadcn/ui with over 40 pre-installed components — all bundled into a single shareable HTML file.

- **Best for** — When a simple HTML file isn't enough and you need state management, routing, or polished UI components
- **Trigger by saying** — "build a React artifact", "create a complex web app", "use shadcn/ui for this"
- **Slash command** — /web-artifacts-builder
- **Why it's useful** — Full modern stack bundled into one file — no deployment, no setup, just share it

---

## Web App Testing

Tests local web applications using browser automation — checks interactions, validates flows, and surfaces issues that code alone can't catch.

- **Best for** — Verifying a web app actually works after building it
- **Trigger by saying** — "test this web app", "run UI tests", "check if this works in the browser"
- **Slash command** — /webapp-testing
- **Why it's useful** — Catches real browser behavior issues that TypeScript types and unit tests miss

---

## Skill Creator

Creates new Claude skills from scratch — writes the SKILL.md, sets up the folder structure, builds supporting scripts or templates, and evaluates how well the skill performs.

- **Best for** — Building a reusable capability that doesn't exist yet
- **Trigger by saying** — "create a new skill", "build a skill for X", "I want Claude to always do X"
- **Slash command** — /skill-creator
- **Why it's useful** — Skills persist across every conversation — build it once, have the capability forever

---

## Slack GIF Creator

Creates animated GIFs sized and compressed specifically for Slack — correct dimensions, proper frame timing, optimized file size.

- **Best for** — Reaction GIFs, demo clips, or any animated content for Slack
- **Trigger by saying** — "make a GIF for Slack", "create an animated GIF", "make a reaction GIF"
- **Slash command** — /slack-gif-creator
- **Why it's useful** — Output is pre-optimized for Slack's file size limits and display constraints

---

# UTILITY

---

## AI FOMO

Researches any AI feature announcement or product launch and scores it 1 to 10 on how worth your time it is — delivering a Skip It, Worth Exploring, or Must Learn verdict with a concise breakdown of real-world usage and relevance to your work.

- **Best for** — Getting a fast, honest verdict on a new AI tool before you invest time in it
- **Trigger by saying** — "ai fomo - [product name] - [URL or description]"
- **Slash command** — /ai-fomo
- **Why it's useful** — Searches Reddit, HackerNews, and X for real usage signals, cross-references your interests, and gives a direct recommendation — not a neutral summary

---

# QUICK REFERENCE

| What you want | What to say or type |
|---|---|
| Generative / algorithmic art | "make generative art"  or  /algorithmic-art |
| Static poster or visual design | "create a poster"  or  /canvas-design |
| Web UI or component | "build a webpage"  or  /frontend-design |
| Apply a visual theme | "apply a theme"  or  /theme-factory |
| Anthropic brand styling | "use Anthropic branding"  or  /brand-guidelines |
| Word document | "create a Word doc"  or  /docx |
| PDF work | "work with this PDF"  or  /pdf |
| PowerPoint slides | "make a presentation"  or  /pptx |
| Excel spreadsheet | "create a spreadsheet"  or  /xlsx |
| Write a doc collaboratively | "help me write a doc"  or  /doc-coauthoring |
| Internal comms or status update | "write a status report"  or  /internal-comms |
| Claude API code | "build a Claude API app"  or  /claude-api |
| MCP server | "build an MCP server"  or  /mcp-builder |
| Complex React artifact | "build a React artifact"  or  /web-artifacts-builder |
| Test a web app | "test this webapp"  or  /webapp-testing |
| Create a new skill | "create a skill for X"  or  /skill-creator |
| Slack GIF | "make a Slack GIF"  or  /slack-gif-creator |
| Evaluate a new AI tool | "ai fomo - [tool] - [link]"  or  /ai-fomo |
