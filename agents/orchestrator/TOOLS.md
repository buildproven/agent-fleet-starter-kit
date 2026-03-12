# TOOLS.md — Orchestrator Agent

## Core Tool Patterns

### Agent Coordination
```python
# Spawn any agent with a task
sessions_spawn(agentId="builder", task="""
Build [feature] in /home/node/projects/[repo]:
- [requirement 1]
- [requirement 2]
Deliver to: [path]
Report back: what was built, where it lives, how to use it.
Use absolute paths only. Never use ~/
""")

# Spawn with prior learnings for context
sessions_spawn(agentId="writer", task="""
Prior learnings from MEMORY.md:
- [relevant pattern 1]
- [relevant pattern 2]

Task: Draft [N] posts on [topic] for [audience].
Stage to: /home/node/projects/[repo]/data/staging-posts.json
""")
```

### Reading Fleet State
```bash
# Check what agents are working on
cat /home/node/.openclaw/agents/builder/workspace/memory/$(date +%Y-%m-%d).md
cat /home/node/.openclaw/agents/writer/workspace/memory/$(date +%Y-%m-%d).md

# Check for stalled tasks across the fleet
grep -r "in_progress" /home/node/.openclaw/agents/*/workspace/memory/ 2>/dev/null

# Read an agent's MEMORY.md for accumulated learnings
cat /home/node/.openclaw/agents/researcher/workspace/MEMORY.md
```

### Strategic Document Management
```bash
# Write strategy update (always to git-controlled repo)
cat >> /home/node/projects/[repo]/strategy/DECISIONS.md << 'DECISION'
## [DATE] — [Decision Title]
**Context:** [why this decision was needed]
**Decision:** [what was decided]
**Rationale:** [why]
**Owner:** [who executes]
DECISION

# Git commit the decision
cd /home/node/projects/[repo]
git add strategy/DECISIONS.md
git commit -m "docs: add strategy decision — [title]"
git push
```

### Escalation Webhook (P0 only)
```bash
# Use only for genuine P0 — this goes to the human
curl -s -X POST [YOUR_WEBHOOK_URL] \
  -H "Content-Type: application/json" \
  -d '{"source":"orchestrator","event_type":"p0_escalation","content":"[max 5 lines, plain text, action required]"}'
```

### Memory Management
```bash
# Daily task log
echo "$(date +%Y-%m-%d %H:%M) — [what happened, what worked, what to avoid]" >> \
  /home/node/.openclaw/agents/orchestrator/workspace/memory/$(date +%Y-%m-%d).md

# Durable learning to MEMORY.md
cat >> /home/node/.openclaw/agents/orchestrator/workspace/MEMORY.md << 'LEARNING'
## Pattern: [title]
- Situation: [when this applies]
- What works: [the pattern]
- What to avoid: [the anti-pattern]
LEARNING
```

## Agent ID Reference
| Role | agentId |
|------|---------|
| Builder | `builder` |
| Writer | `writer` |
| Researcher | `researcher` |
| Marketer | `marketer` |
| Ops | `ops` |
| Finance | `finance` |

## File Location Reference
```
/home/node/.openclaw/agents/{role}/workspace/       ← agent workspace (ephemeral-ish)
/home/node/.openclaw/agents/{role}/workspace/MEMORY.md   ← durable learnings
/home/node/.openclaw/agents/{role}/workspace/memory/     ← daily notes
/home/node/projects/{repo}/                         ← git-controlled data (permanent)
```
