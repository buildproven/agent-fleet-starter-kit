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
├── QUICKSTART.md                     ← Your first 30 minutes — start here
├── SETUP-GUIDE.md                    ← Full step-by-step fleet deployment
├── FLEET-RULES.md                    ← The behavioral contract all agents follow
├── LICENSE
├── agents/                           ← Templates (fill in YOUR_* placeholders)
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
├── examples/
│   └── saas-business/                ← FILLED-IN example (MetricFlow B2B SaaS)
│       ├── README.md
│       └── agents/                   ← All 7 agents with real values, no placeholders
│           ├── orchestrator/SOUL.md
│           ├── builder/SOUL.md
│           ├── writer/SOUL.md
│           ├── researcher/SOUL.md
│           ├── marketer/SOUL.md
│           ├── ops/SOUL.md
│           └── finance/SOUL.md
├── commands/
│   └── fleet-init.md                 ← Claude Code slash command (auto-generates SOUL.md)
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

## Quick Start

**New here? Start with [QUICKSTART.md](./QUICKSTART.md)** — a 30-minute guide that takes you from download to first heartbeat. It has you read the filled-in example first so you know what "done" looks like before you start.

For the full deployment reference (OpenClaw install, Discord bot setup, all 7 phases), see [SETUP-GUIDE.md](./SETUP-GUIDE.md).

**Using Claude Code?** Copy `commands/fleet-init.md` to your `.claude/commands/` directory and run `/fleet-init` — it interviews you about your business and auto-generates customized SOUL.md files for every agent role.

---

## What a Running Fleet Looks Like

Here's actual Discord output from a production fleet over 48 hours. Notice how quiet it is — that's by design.

**Monday — Normal operations (zero messages in most channels)**

Most channels show nothing. Agents ran heartbeats, drafted content, published posts, and monitored infrastructure — all silently, writing to workspace files. No Discord posts because nothing needed human attention.

**Tuesday 2:14pm — #ops (self-healing, no escalation)**
```
[ops] LinkedIn API returned 429. Backed off 60s, retried, succeeded.
      Logged to memory/2026-03-18.md. No action needed.
```
This message was written to workspace files, not Discord. You'd only see it if you checked the ops workspace. The agent fixed the rate limit itself and moved on.

**Tuesday 3:02pm — #orchestrator (weekly report, during report window)**
```
[orchestrator] Fleet weekly: 7/7 heartbeats passing. Writer produced 12 posts
               (10 published, 2 in staging). Ops resolved 3 incidents
               autonomously. No open escalations. Finance report ready at
               /home/node/projects/metricflow/data/finance/weekly-2026-03-18.md
```
This is the one scheduled message the orchestrator sends per week — a 4-line summary during the report window. Everything behind it happened autonomously.

**Wednesday 9:41am — #marketer (self-heal → spawn, no human needed)**
```
[marketer] Content queue at 2 posts (threshold: 5). Spawning Writer for
           emergency batch. Topics: conversion attribution, cohort analysis.
```
Queue ran low. Marketer detected it, spawned the Writer agent via `sessions_spawn`, Writer drafted 8 posts, Marketer queued them. No human involved at any step.

**Wednesday 6:12pm — #ops (P0 escalation — correct use of Discord)**
```
[ops] P0: Stripe webhook endpoint returning 503 for 15 minutes. Attempted:
      restart endpoint (failed), check DNS (ok), verify cert (ok). Stripe
      is processing payments but webhook events are queuing. Sarah: need
      manual check on Vercel deployment status. Stripe dashboard link:
      https://dashboard.stripe.com/webhooks
```
This is the rare P0 — a real infrastructure failure the agent couldn't fix after 3 attempts. It tells the human exactly what's broken, what was tried, and what action is needed. Five lines, actionable, no noise.

**What you DON'T see:** Agents posting "starting heartbeat", "heartbeat complete", "draft saved", "cron finished", or "checking in". Silence is the default. The only Discord messages are: weekly summaries (during report window), queue alerts (spawning other agents), and genuine P0 failures requiring human action.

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
