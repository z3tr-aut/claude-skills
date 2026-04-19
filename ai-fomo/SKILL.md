---
name: ai-fomo
description: AI FOMO Summarizer — given an AI feature announcement, press release, or product URL, research it and score how valuable it would be for the user to spend time learning and using it. Trigger when the user says "ai fomo", pastes an AI announcement link, or asks whether a new AI tool/feature is worth their time.
---

# AI FOMO Summarizer

Given an AI feature announcement or press release, perform research and score how valuable it would be for the user to spend time learning and using it — based on what is known about them from conversation history.

## How to Invoke

Say: `ai fomo - [product name] - [URL or description]`

Example: `ai fomo - OpenAI Atlas - https://openai.com/index/introducing-chatgpt-atlas/`

## Process

### Step 1: Understand the User

Use what is known about the user from conversation history to determine relevance.

If there isn't enough insight, ask up to **3 clarifying questions** before proceeding. Do not ask more than 3.

### Step 2: Research

Search for additional context about the announcement:
- How real people are actually using it (Reddit, HackerNews, X/Twitter)
- Look through past conversations to understand the user's interests and workflow
- Do **not** use external tool-checking or attempt to install/run the product

### Step 3: Output

Deliver the following, broken into clear sections:

#### Score & Recommendation
- **Numerical score**: 1–10
- **Recommendation**: one of — `Skip It` / `Worth Exploring` / `Must Learn`
- **Why**: 2–3 sentence explanation of the score

#### Summary (by topic)
Concise breakdown covering:
- What the feature/product actually does
- How it relates to the user's **work** (professional relevance)
- How it relates to the user's **personal productivity**
- Any real-world usage patterns found in community discussions

## Tone & Style
- Direct and opinionated — this is a recommendation, not a neutral summary
- Concise — no padding
- Honest — if it's hype, say so; if it's genuinely useful, say why
