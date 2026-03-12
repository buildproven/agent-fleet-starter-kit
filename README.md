# AI Agent Fleet Starter Kit

**7 production-ready agent templates for OpenClaw. Ship a working autonomous AI business fleet in a weekend.**

---

## What Is This?

This kit gives you the exact templates, rules, and patterns behind a real autonomous AI agent fleet running a bootstrapped software business — 24/7, without manual intervention.

Not a tutorial. Not a demo. The actual production scaffolding, generalized so you can drop it into your own OpenClaw deployment and customize for your business.

**Built on real fleet operation.** These templates are extracted from a live system that autonomously handles content production, social publishing, market research, code deployments, ops monitoring, and financial tracking. The rules in this kit are battle-tested constraints that prevent agent chaos, duplicate work, and runaway spending.

---

## Who It's For

Builders running (or planning to run) an AI agent business on OpenClaw. Specifically:

- You're building a product or content business with autonomous AI agents
- You want a starting point that doesn't require learning painful lessons from scratch
- You need a fleet that's quiet by default, self-healing, and stays in its lane
- You want agents that talk to each other — not to you — unless something is actually on fire

---

## What's Included

```
agent-fleet-starter-kit/
├── README.md                         ← You are here
├── SETUP-GUIDE.md                    ← Step-by-step fleet deployment
├── FLEET-RULES.md                    ← The behavioral contract all agents follow
├── LICENSE
├── agents/
│   ├── orchestrator/                 ← Coordinates the fleet, owns strategy
│   │   ├── SOUL.md
│   │   ├── HEARTBEAT.md
│   │   └── TOOLS.md
│   ├── builder/                      ← Code, tools, integrations, builds
│   ├── writer/                       ← Content — newsletters, blog posts, copy
│   ├── researcher/                   ← Market intel, competitors, trends
│   ├── marketer/                     ← Social distribution, queue, performance
│   ├── ops/                          ← Infrastructure, tokens, crons, health
│   └── finance/                      ← Revenue tracking, pricing, MRR
├── cron-patterns/
│   ├── README.md
│   ├── daily-heartbeat.json
│   ├── weekly-reporting.json
│   ├── content-pipeline.json
│   └── health-checks.json
└── gumroad/
    ├── product-description.md
    └── cover-image-brief.md
```

---

## Quick Start (5 Steps)

**Step 1 — Install OpenClaw**
```bash
# Follow https://openclaw.ai/docs/install
# Create your first agent workspace
openclaw agent create orchestrator
```

**Step 2 — Copy the templates**
```bash
cp -r agents/orchestrator/.openclaw/agents/orchestrator/workspace/ \
  ~/.openclaw/agents/orchestrator/workspace/
# Repeat for each role you want to deploy
```

**Step 3 — Customize SOUL.md**

Open each agent's `SOUL.md` and replace the placeholder values:
- `[YOUR_BUSINESS]` — what your business does
- `[YOUR_CHANNEL_IDS]` — your Discord channel IDs
- `[YOUR_TIMEZONE]` — your local business timezone

**Step 4 — Set up Discord routing + first cron jobs**

See `SETUP-GUIDE.md` for Discord bot config and cron job setup using the templates in `cron-patterns/`.

**Step 5 — Run a heartbeat test**

Trigger each agent's heartbeat manually and verify it outputs `HEARTBEAT_OK` before going live.

---

## Key Insights from Real Fleet Operation

**1. Silence is the default mode.**
Agents that post to Discord for everything create noise that buries real signals. The correct default is: do the work, write to files, stay quiet. Post only when a human needs to take action. Almost never means almost never.

**2. sessions_spawn is the only reliable way agents talk to each other.**
Discord posts do not wake up other agents. If you want an agent to do something, you must `sessions_spawn` it directly. This is non-negotiable and one of the most common failure modes when people build fleets from scratch.

**3. Metric ownership prevents chaos.**
When every agent reports everything, nothing is trustworthy. Each agent should only report the metrics it directly produces and owns. Cross-agent metrics get reported by the owning agent, not the one that happened to observe them.

**4. Self-heal before escalate.**
A fleet that escalates every error to the human is worse than no fleet. The pattern is: fix → retry → fix → retry → escalate with full context of what was tried. Three genuine attempts minimum before anything reaches the human layer.

---

## Built by BuildProven

[BuildProven](https://buildproven.ai) — Where experienced professionals turn expertise into AI-built products.

*Your expertise is the product. AI is just the factory.*

---

*v1.0 — March 2026*
