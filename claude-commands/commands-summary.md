# Claude Slash Commands Summary

## Development & Code

| Command | What it does |
|---|---|
| `/init` | Creates a `CLAUDE.md` file documenting your codebase |
| `/review` | Reviews a pull request |
| `/security-review` | Runs a security audit on pending branch changes |
| `/simplify` | Reviews changed code for quality/efficiency and fixes issues |
| `/claude-api` | Builds, debugs, and optimizes Claude API / Anthropic SDK apps |

## Configuration & Settings

| Command | What it does |
|---|---|
| `/update-config` | Edits `settings.json` — hooks, permissions, env vars, automated behaviors |
| `/keybindings-help` | Customizes keyboard shortcuts in `~/.claude/keybindings.json` |
| `/less-permission-prompts` | Scans transcripts and adds an allowlist to reduce permission prompts |

## Scheduling & Automation

| Command | What it does |
|---|---|
| `/loop` | Runs a prompt/command on a recurring interval, self-paced |
| `/schedule` | Creates/manages scheduled remote agents on cron schedules |
| `/anthropic-skills:schedule` | Another schedule interface for on-demand or interval tasks |

## Memory

| Command | What it does |
|---|---|
| `/anthropic-skills:consolidate-memory` | Merges duplicate memories, fixes stale facts, prunes the index |

## Documents & Files

| Command | What it does |
|---|---|
| `/anthropic-skills:pdf` | Read, extract, or work with PDF files |
| `/anthropic-skills:docx` | Create, read, edit Word documents (.docx) |
| `/anthropic-skills:pptx` | Create, read, edit PowerPoint files (.pptx) |
| `/anthropic-skills:xlsx` | Work with spreadsheet files |
| `/pdf-viewer:open` | Opens a PDF in an interactive viewer |
| `/pdf-viewer:view-pdf` | View and collaborate on a PDF visually |
| `/pdf-viewer:annotate` | Propose and review PDF markup collaboratively |
| `/pdf-viewer:fill-form` | Fill PDF form fields with live visual feedback |
| `/pdf-viewer:sign` | Place a signature/initials image on a PDF |

## Design & UX

| Command | What it does |
|---|---|
| `/design:design-system` | Audits or extends your design system |
| `/design:ux-copy` | Writes or reviews microcopy, error messages, CTAs |
| `/design:design-critique` | Structured feedback on usability and hierarchy |
| `/design:accessibility-review` | WCAG 2.1 AA accessibility audit |
| `/design:user-research` | Plans, conducts, and synthesizes user research |
| `/design:research-synthesis` | Synthesizes research into themes and recommendations |
| `/design:design-handoff` | Generates developer handoff specs from a design |
| `/anthropic-skills:canvas-design` | Creates visual art as `.png`/`.pdf` using design principles |
| `/anthropic-skills:algorithmic-art` | Creates algorithmic art using p5.js with seeded randomness |
| `/anthropic-skills:theme-factory` | Styles artifacts (slides, docs, HTML) with a theme |
| `/anthropic-skills:web-artifacts-builder` | Builds multi-component HTML artifacts using modern frontend tools |

## Operations & Business

| Command | What it does |
|---|---|
| `/operations:runbook` | Creates/updates operational runbooks |
| `/operations:status-report` | Generates status reports with KPIs, risks, action items |
| `/operations:capacity-plan` | Plans resource capacity and utilization forecasting |
| `/operations:change-request` | Creates change management requests with rollback plans |
| `/operations:risk-assessment` | Identifies, assesses, and mitigates operational risks |
| `/operations:process-optimization` | Analyzes and improves business processes |
| `/operations:process-doc` | Documents business processes — flowcharts, RACI, SOPs |
| `/operations:compliance-tracking` | Tracks compliance requirements and audit readiness |
| `/operations:vendor-review` | Evaluates vendors with cost analysis and recommendations |

## Integrations & Payments

| Command | What it does |
|---|---|
| `/anthropic-skills:stripe-integration` | Implements Stripe payment processing |
| `/anthropic-skills:internal-comms` | Writes internal communications in your company's format |

## Plugin Management

| Command | What it does |
|---|---|
| `/anthropic-skills:skill-creator` | Creates, modifies, and measures new skills |
| `/anthropic-skills:setup-cowork` | Guided Cowork setup — install plugins, connect tools |
| `/cowork-plugin-management:create-cowork-plugin` | Creates a new plugin from scratch |
| `/cowork-plugin-management:cowork-plugin-customizer` | Customizes a plugin for your org's tools and workflows |
