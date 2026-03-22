# Your First 30 Minutes

Go from "just downloaded this" to "fleet running its first heartbeat" in one sitting. This guide assumes you have OpenClaw installed and a Discord server ready.

If you haven't done that yet, see [SETUP-GUIDE.md](./SETUP-GUIDE.md) Phase 1.

---

## Minute 0-5: See What "Done" Looks Like

Before touching any templates, read the completed example.

Open `examples/saas-business/` and read through the MetricFlow fleet — a B2B SaaS analytics company with all 7 agents fully configured. This is what your fleet will look like when you're done.

**Read these three files in order:**

1. `examples/saas-business/README.md` — overview of the example business and what was customized
2. `examples/saas-business/agents/orchestrator/SOUL.md` — see how the Orchestrator template becomes specific ("coordinate the MetricFlow agent fleet" not "coordinate your agent fleet")
3. `examples/saas-business/agents/writer/SOUL.md` — see how content direction gets concrete ("weekly newsletter 'The Metric' targeting e-commerce managers" not "write content for your business")

**What to notice:**
- Every `[YOUR_*]` placeholder is replaced with a real value
- The PURPOSE section names the actual business and what it does
- The SCOPE section lists real tools, platforms, and competitors
- The PERSONALITY section hasn't changed — it's role-based, not business-specific

This should take 3-4 minutes. You'll use it as a reference for the rest of this guide.

---

## Minute 5-15: Copy Templates and Fill In Your Business

**Step 1 — Copy templates to your OpenClaw workspace**

```bash
# Create workspace directories for each agent you're deploying
# Start with orchestrator + ops (minimum viable fleet), add more as needed
for role in orchestrator builder writer researcher marketer ops finance; do
  mkdir -p /home/node/.openclaw/agents/$role/workspace/{tasks,memory}
done

# Copy all template files
for role in orchestrator builder writer researcher marketer ops finance; do
  cp agents/$role/SOUL.md /home/node/.openclaw/agents/$role/workspace/
  cp agents/$role/HEARTBEAT.md /home/node/.openclaw/agents/$role/workspace/
  cp agents/$role/TOOLS.md /home/node/.openclaw/agents/$role/workspace/
done
```

**Step 2 — Replace placeholders in each SOUL.md**

Open each agent's SOUL.md and replace these values. Use the MetricFlow example as a reference for how specific to get.

| Placeholder | What to put | Example (MetricFlow) |
|---|---|---|
| `[YOUR_BUSINESS_HOURS]` | Your report window in 24h format | `13:00-17:30` |
| `[YOUR_TIMEZONE]` | IANA timezone | `America/Chicago` |

**Step 3 — Customize the PURPOSE section**

This is the most important customization. Don't leave it generic. Compare:

- Bad: "Run the content engine for your business."
- Good: "Run MetricFlow's content engine. Write the weekly newsletter 'The Metric', LinkedIn posts targeting e-commerce managers, and blog posts on conversion optimization and revenue attribution."

The more specific you are, the better the agent stays in its lane. Spend 1-2 minutes per agent on PURPOSE. Everything else can stay as-is for now.

**Shortcut:** If you use Claude Code, run `/fleet-init` (included in `commands/fleet-init.md`) — it interviews you about your business and auto-generates customized SOUL.md files.

---

## Minute 15-25: Set Up Discord + First Cron Job

**Step 1 — Create Discord channels**

Create one private channel per agent in your Discord server:
```
#orchestrator
#builder
#writer
#researcher
#marketer
#ops
#finance
```

Right-click each channel → "Copy Channel ID" (requires Developer Mode in Discord settings). Paste each ID into the corresponding agent's OpenClaw config.

**Step 2 — Configure OpenClaw routing**

Point each agent to its Discord channel in your OpenClaw config. See [SETUP-GUIDE.md](./SETUP-GUIDE.md) Phase 4 for the exact config format.

**Step 3 — Create your first cron job**

Start with a single heartbeat for the Orchestrator. Copy `cron-patterns/daily-heartbeat.json` and fill in the values:

```json
{
  "id": "heartbeat-orchestrator",
  "label": "Heartbeat - Orchestrator",
  "agentId": "orchestrator",
  "schedule": "0 15,19,23 * * 1-5",
  "task": "Run your domain health checks per HEARTBEAT.md. Do NOT post to Discord. If all checks pass: output HEARTBEAT_OK to workspace. If actionable issue found: fix or route it, log to memory/YYYY-MM-DD.md. Use absolute paths only. Never use ~/. Base path: /home/node/.openclaw/agents/orchestrator/workspace/",
  "timezone": "America/Chicago",
  "channel": "discord",
  "channelId": "YOUR_ORCHESTRATOR_CHANNEL_ID",
  "enabled": true
}
```

Import it:
```bash
openclaw cron create --file heartbeat-orchestrator.json
```

**Do NOT enable all cron jobs at once.** Start with one heartbeat. Get it passing. Then add more.

---

## Minute 25-30: Test Your First Heartbeat

**Step 1 — Trigger manually**

```bash
openclaw cron trigger heartbeat-orchestrator
```

**Step 2 — Verify it ran silently**

Check two things:

1. **No Discord post appeared** — heartbeats are always silent. If you see a Discord message, the agent's SOUL.md silence rule isn't working. Check HEARTBEAT.md for the `SILENT HEARTBEAT RULE`.

2. **Workspace shows HEARTBEAT_OK** — check the agent's memory directory:
```bash
cat /home/node/.openclaw/agents/orchestrator/workspace/memory/$(date +%Y-%m-%d).md
```

You should see a brief note about the heartbeat completing. If the agent found something actionable, it will have logged what it did about it.

**Step 3 — If it worked, you have a fleet**

One agent running one heartbeat is a fleet of one. From here:

1. Add heartbeats for the other agents (one at a time, verify each passes)
2. Once all heartbeats pass, add `cron-patterns/health-checks.json`
3. Then `cron-patterns/content-pipeline.json`
4. Finally `cron-patterns/weekly-reporting.json`

**Step 4 — If it didn't work**

Common issues and fixes:

| Symptom | Fix |
|---|---|
| Agent posted to Discord during heartbeat | Check HEARTBEAT.md has the SILENT HEARTBEAT RULE section |
| No output in workspace at all | Verify agent ID matches exactly in OpenClaw config |
| Agent errored on file paths | Check all paths use `/home/node/...` not `~/` |
| Cron didn't trigger | Verify `openclaw cron list` shows your job as enabled |

---

## What's Next

After your fleet is running heartbeats:

- **Week 1:** Monitor silently. Check Discord once a day. A healthy fleet is a quiet fleet.
- **Week 2:** Review each agent's MEMORY.md. They'll have logged patterns and learnings. Refine SOUL.md based on what you see.
- **Week 3:** Enable content pipeline crons if you're running a content business. Start with Writer → Marketer flow.
- **Ongoing:** The fleet improves itself through MEMORY.md. Your job shifts from "running agents" to "reviewing agent decisions" — which is the whole point.

Read [FLEET-RULES.md](./FLEET-RULES.md) for the full behavioral contract. Read [SETUP-GUIDE.md](./SETUP-GUIDE.md) for the complete deployment reference.
