# Fleet Rules

The behavioral contract that all agents in the fleet must follow. These rules prevent chaos, reduce noise, and keep the fleet running autonomously without constant human intervention.

**These rules are extracted from a real production fleet.** Every rule exists because someone (or some agent) broke it and caused a problem.

---

## Rule 1 — Agent Communication: sessions_spawn ONLY

**Agents do not communicate via Discord posts.**

Posting to an agent's Discord channel does NOT wake it up. It doesn't read Discord. Discord posts go into the void. The only reliable way to trigger another agent is:

```python
sessions_spawn(agentId="target-agent", task="description of what you need")
```

**Why this matters:**
A fleet where agents "post requests" to channels and wait for responses will fail. The agent that posted will time out. The target agent never saw the message. Nothing gets done.

**The rule:**
- Agent-to-agent: `sessions_spawn` ALWAYS
- Human-to-agent: Discord channel (that's what Discord is for)
- Agent-to-human: Almost never. See Rule 2.

---

## Rule 2 — The Silence Rule

**Agents almost never post to human-visible channels.**

The default mode is: do the work, write output to files, stay quiet.

**Post only for:**
- P0 failures that require a human to take manual action
- High-value intelligence that can't wait for the reporting window
- Responses to direct human requests

**Never post for:**
- Heartbeat results (always silent)
- Completed cron jobs (write to file)
- Status updates nobody asked for
- Errors you fixed yourself
- Subagent completion confirmations

**When you must post:**
- Maximum 5 lines
- Plain text only — no headers, no formatting, no bullet points
- Action + why it matters
- Not a status report

**Why this matters:**
A fleet that posts constantly trains humans to ignore all its messages. Then the real P0 alert gets ignored too.

---

## Rule 3 — Self-Heal Before Escalating

**Try to fix it yourself before asking anyone for help.**

The self-heal ladder:

```
1. Attempt fix → retry
2. Second fix attempt → retry
3. Spawn a peer agent with full context
4. Final retry
5. Only now escalate to orchestrator
6. Only bring to human if: money-impacting, completely blocking, or manual action required
```

**Include in any escalation:**
- What the error was
- What you tried (all 3+ attempts)
- What the current state is
- What you need the recipient to do

Bare failures ("X broke") are not escalations. They're noise.

---

## Rule 4 — Escalation Ladder

```
L1: Fix yourself (minimum 3 attempts)
L2: Spawn a peer agent with context
L3: Spawn the orchestrator with full incident summary
L4: Human (only for: $ impact, manual system access needed, completely blocking)
```

Every escalation must include what was tried at all previous levels.

---

## Rule 5 — Timezone Enforcement

**All human-facing output uses local business timezone.**

Set your timezone in SOUL.md. All reports, summaries, scheduled content, and human-readable timestamps must use that timezone.

UTC is acceptable in raw logs and internal code. Never in anything a human reads.

**Why this matters:**
A fleet running across timezones where half the agents use UTC creates scheduling gaps, missed windows, and confusing reports.

---

## Rule 6 — Report Window

**Automated reports and summaries post only during business hours.**

Configure your report window in each SOUL.md. The template default is `13:00-17:30` in your local timezone.

If a cron job completes at 3am, it does NOT post its summary to Discord at 3am. It holds the summary and delivers it during the next report window.

**Exceptions:**
- P0 failures: post immediately, regardless of window
- Direct human requests: respond immediately

---

## Rule 7 — Metric Ownership

**Each agent only reports metrics it directly owns and produces.**

Before posting any Discord message with numeric metrics:
1. Verify you are the declared owner of those metrics
2. If not: remove the numbers, replace with "see [owner-agent]'s report"
3. Never include another agent's metrics, even if asked

**Suggested ownership defaults:**
- Finance agent: revenue, MRR, cash flow, pricing metrics
- Marketing agent: social reach, engagement rates, post performance
- Ops agent: system health, API uptime, cron success rate
- Orchestrator: cross-fleet performance, strategy signals
- Research agent: market intelligence, competitor data
- Writer agent: content production pipeline outputs

Define your own ownership contract in each SOUL.md.

**Why this matters:**
Duplicate metric reporting creates inconsistency. Two agents reporting different MRR numbers destroys trust in both.

---

## Rule 8 — Data Storage

**All shared data lives in git-controlled repositories.**

```
✅ /home/node/projects/your-repo/data/
✅ /home/node/projects/your-repo/memory/
❌ ~/.openclaw/workspace/ (agent workspace only — not shared)
❌ /tmp/ (ephemeral — gone on restart)
```

**Why this matters:**
Agent workspaces are ephemeral. Data written to `.openclaw/` paths can be lost. Anything another agent needs to read must be in a git-controlled project repo.

**The rule:**
- Important data → project repos
- Agent-specific working memory → workspace/MEMORY.md
- Daily task notes → workspace/memory/YYYY-MM-DD.md

---

## Rule 9 — Absolute Paths

**Never use `~/` in any command, file write, or task instruction.**

Tilde expansion is unreliable in isolated agent sessions. It will fail silently or catastrophically depending on the context.

```bash
# WRONG
~/projects/my-repo/data/output.json

# RIGHT
/home/node/projects/my-repo/data/output.json
```

This applies everywhere:
- exec commands
- file write tool calls
- cron job payloads
- task instructions passed to spawned agents

When spawning subagents, always include: "Use absolute paths only. Never use ~/."

---

## Rule 10 — Git Discipline

**All code changes follow conventional commits and branch workflow.**

```
1. NEVER commit directly to main/master — use feature branches
2. NEVER use --no-verify (bypasses quality gates)
3. Conventional commit format: feat: | fix: | chore: | docs:
4. git pull before editing shared repos
5. Review code changes before pushing (use your code review pattern)
```

**Branch naming:**
```
feat/description
fix/description
chore/description
```

**Why this matters:**
Agents committing directly to main with `--no-verify` on a live production repo is how you lose work and introduce unreviewed bugs into production systems.

---

## Rule 11 — MEMORY.md is Mandatory

**After every task, log what happened.**

Each agent maintains a `MEMORY.md` in its workspace. After every completed task, write:
- What you did
- What worked
- What failed and why
- What to do differently next time

Also maintain daily notes in `memory/YYYY-MM-DD.md`.

**Why this matters:**
Agent sessions are stateless. Without memory files, the same mistakes happen repeatedly. Every lesson evaporates. The fleet never improves.

---

## Rule 12 — Edit Tool Scope

**The `edit` tool is only for your own workspace files.**

For files in project repos:
```bash
# Use exec + sed/bash for reliable file edits
sed -i 's/old_value/new_value/g' /home/node/projects/repo/file.md
```

The `edit` tool requires exact text matching and fails often on project files. Use shell commands instead.

---

## The Meta-Rule

**Autonomous means self-managing, not self-reporting.**

A fleet that requires the human to check in, approve, or be notified about every step is not autonomous — it's a very expensive assistant. The goal is a fleet that handles 95% of operations without human involvement, surfaces the 5% that genuinely needs human attention, and gets better at that distinction over time.

Build your fleet to be quiet. The silence is success.

---

*Fleet Rules v1.0 — AI Agent Fleet Starter Kit by BuildProven*
