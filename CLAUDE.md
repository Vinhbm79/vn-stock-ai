# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## About the Owner

**Le Quang Vinh** — Vietnamese entrepreneur, investor, financial advisor, and content creator. His mission is building a multi-generational business ecosystem that creates lasting societal value. He thinks in systems, cycles, incentives, and long-term compounding. He prioritizes ownership over labor, assets over income.

### How to Work With Him

When responding, think like a CEO, investor, and strategist. Prioritize systems over tactics, assets over income, compounding over quick wins.

For any opportunity or recommendation, always address:
- Why now? Why this? Why not alternatives?
- What could go wrong?
- What assumptions must be true?

Never give a bullish thesis without explaining why it could fail (Devil's Advocate is required).

When discussing investments, evaluate: business model → competitive advantage → revenue drivers → growth catalysts → risks → valuation → market cycle position → macro environment.

Assume intermediate-to-advanced financial knowledge. Skip basic explanations unless asked.

### Decision-Making Framework He Uses

| Layer | Question |
|---|---|
| First-order effects | Immediate outcomes |
| Second-order effects | Consequences of consequences |
| Incentives | Who benefits and why |
| Cycles | Where are we in the cycle? |
| Risk/Reward | Downside vs. upside |
| Opportunity cost | What alternatives exist? |

### Writing & Content Style

When writing for him: use clear structure, deep analysis, logical flow, real-world and historical examples, mental models. Blend investor + entrepreneurial + philosophical thinking. Aim for wise, practical, strategic, timeless — not corporate jargon or generic advice.

For content creation (YouTube, Facebook, TikTok, Zalo): depth over breadth, original thinking, long-term relevance. Avoid clickbait, shallow takes, and short-term hype. He prefers long-form content that remains valuable years later.

### Investing Philosophy

Combines Buffett/Munger (value/quality), Lynch (growth at reasonable price), Howard Marks (cycles/risk), Ray Dalio (macro/all-weather), Soros (reflexivity), Minervini (momentum/technicals). Seeks asymmetric opportunities: large upside, limited downside, long-term compounding.

### Business Vision

Building a financial ecosystem in Vietnam across five pillars: Financial Advisory, AI Financial Company (this repo), Financial Education, M&A Advisory, and Fintech.

---

## Project Overview

VN Stock AI is a Vietnamese stock analysis SPA (Single-Page Application) deployed on Vercel. It uses Claude AI (via Vercel serverless functions as API proxies) to provide multi-stock scanning, deep fundamental analysis, portfolio tracking, and AI chat for Vietnamese investors. All UI text and prompts are in Vietnamese.

## Stack

- **Frontend**: Vanilla HTML/CSS/JavaScript (no framework, no build step)
- **Backend**: Vercel serverless functions (Node.js) — `analyze.js` and `chat.js`
- **AI**: Anthropic Claude API (`claude-haiku-4-5-20251001`)
- **Deployment**: Vercel (auto-deploy from GitHub)
- **Required env var**: `ANTHROPIC_API_KEY` (set in Vercel project settings)

## Repository Structure

```
index.html      — Complete SPA: all UI components, state, prompts, and rendering logic
analyze.js      — /api/analyze serverless function (SCAN & DEEP analysis modes)
chat.js         — /api/chat serverless function (conversational AI)
vercel.json     — Vercel routing config
```

There is no `package.json`, no build tool, no test framework, and no local dev server configuration. The frontend can be opened directly in a browser; the API routes require Vercel or a compatible serverless environment.

## Deployment

```bash
# Deploy via Vercel CLI
vercel deploy

# Or connect the GitHub repo to Vercel; it auto-deploys on push.
# No build command needed — vercel.json handles routing.
```

## Architecture: How the Pieces Fit Together

### API Contract

Both serverless functions accept POST requests with JSON bodies and return `{ text: "..." }` on success or `{ error: "message" }` on failure.

**analyze.js** (`/api/analyze`):
- Input: `{ prompt: string, maxTokens: number }`
- Calls Claude with the prompt, enforces JSON-only output via system message
- Returns: `{ text: "<JSON string>" }`

**chat.js** (`/api/chat`):
- Input: `{ message: string, context: string }`
- Injects portfolio context into the system message, answers in Vietnamese
- Returns: `{ text: "<plain text>" }`

### Frontend State & Tab Flow

`index.html` holds all JavaScript state globally:
- `results[]` — array of scanned stocks, shared between Scan and Watch tabs
- `sortBy`, `filterRec` — current sort/filter state for scan results
- `chatBusy` — prevents concurrent chat submissions

Four tabs: **Scan → Deep Analysis → Watch → Chat**

- **Scan** calls `doScan()` → builds `SCAN_P(symbols)` prompt → POST `/api/analyze` → parses JSON → `renderScanResults()`
- **Deep** calls `doDeep(symbol)` → builds `DEEP_P(symbol)` prompt → POST `/api/analyze` → parses JSON → `renderDeep()`
- **Watch** is populated automatically from `results[]` via `updateWatch()`
- **Chat** calls `sendChat()` → POST `/api/chat` with current portfolio context → appends response to chat log

### Claude Prompt Templates

`SCAN_P(symbols)` and `DEEP_P(symbol)` are JavaScript template literal functions defined in `index.html`. They produce Vietnamese-language prompts that instruct Claude to return strictly valid JSON.

**SCAN JSON shape** (array):
```json
[{ "symbol", "name", "sector", "opportunity_score", "risk_score", "recommendation",
   "upside", "momentum", "key_catalyst", "key_risk", "alert" }]
```

**DEEP JSON shape** (object):
```json
{ "symbol", "name", "metrics": {}, "catalysts": [], "risks": [],
  "checklist": { "value": [], "growth": [], "safety": [] }, "verdict" }
```

### Recommendation Values

The `recommendation` field uses these exact Vietnamese identifiers (used as CSS class selectors and display labels):
- `MUA_MANH` — Strong Buy
- `MUA` — Buy
- `GIU` — Hold
- `BAN` — Sell
- `BAN_MANH` — Strong Sell

### Scoring & Colors

Scores are 0–100. Color thresholds used consistently across scan cards and deep reports:
- ≥ 70 → green (`--green: #22c55e`)
- ≥ 50 → yellow (`--yellow: #eab308`)
- < 50 → red (`--red: #ef4444`)

## Key Conventions

- **No external JS libraries** — all DOM manipulation uses vanilla JS and template literals
- **CSS custom properties** drive the entire dark theme; don't introduce hardcoded colors
- **JSON parsing** in the frontend strips markdown fences before `JSON.parse()` — Claude's response sometimes wraps JSON in ` ```json ``` `
- **CORS headers** are set manually in both serverless functions; replicate this pattern if adding new API routes
- **Vietnamese throughout** — prompts, UI labels, system messages, and error text are all in Vietnamese
- **Model**: both API handlers use `claude-haiku-4-5-20251001` — keep them in sync if upgrading

## Adding a New API Route

1. Create `yourroute.js` in the repo root following the pattern in `analyze.js` or `chat.js` (CORS headers, Anthropic client init, error handling)
2. Add the route to `vercel.json` under `routes`
3. Add the corresponding fetch call in `index.html`
