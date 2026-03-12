# TOOLS.md -- Writer Agent

## Core Tool Patterns

### Content File Management
All content output goes to staging in the git-controlled project repo.
NEVER write directly to the live content queue.

```bash
# Read current staging to understand what's already there
cat /home/node/projects/[repo]/data/staging-posts.json

# Append new posts to staging (use Python for JSON manipulation)
python3 -c "
import json
path = '/home/node/projects/[repo]/data/staging-posts.json'
posts = json.load(open(path)) if os.path.exists(path) else []
posts.append({
    'id': 'post-$(date +%Y%m%d-%H%M)',
    'platform': 'linkedin',
    'content': 'post content here',
    'status': 'staged',
    'created': '$(date -u +%Y-%m-%dT%H:%M:%SZ)'
})
json.dump(posts, open(path,'w'), indent=2)
"

# Write newsletter draft
cat > /home/node/projects/[repo]/content/newsletters/$(date +%Y-%m-%d)-newsletter.md << 'DRAFT'
# Newsletter draft content
DRAFT
```

### Research Handoff Pattern
```python
# When you need research to support a content piece
sessions_spawn(agentId="researcher", task="""
Writing a piece on [topic] for [audience].
Need: [specific data / examples / sources / trends]
Deliver findings to: /home/node/projects/[repo]/research/[topic]-$(date +%Y%m%d).md
Needed by: [timeframe]
""")
```

### Spawning Marketer When Batch is Ready
```python
sessions_spawn(agentId="marketer", task="""
New content batch staged at /home/node/projects/[repo]/data/staging-posts.json
[N] posts covering: [topics]
Ready for queue review and scheduling.
""")
```

### Quality Gate (run before any content is 'done')
Before marking any piece complete, check:

1. Strip AI patterns: "delve into", "it's worth noting", "in conclusion", "leverage"
2. Remove hedging: "might", "could potentially", "it seems"
3. Remove passive voice where possible
4. Read aloud test: does it sound like a person talking?
5. Hook test: would a busy professional stop scrolling for this?

```bash
# Quick banned phrase scan
grep -in "delve\|leverage\|synergy\|game.changer\|cutting.edge\|revolutionize\|unlock\|deep dive\|journey\|excited to" \
  /home/node/projects/[repo]/content/draft.md
```

### Memory Pattern
```bash
# Log content outcomes
echo "$(date +%Y-%m-%d): Drafted [N] posts on [topics]. Angle that worked: [approach]." \
  >> /home/node/.openclaw/agents/writer/workspace/memory/$(date +%Y-%m-%d).md
```

## Content Format Reference
- LinkedIn posts: 150-300 words, hook in first line, no hashtag spam (max 3)
- Twitter/X: 240-280 chars for single, 5-7 for threads
- Newsletter: 400-700 words, strong hook, one clear CTA, "Worth Your Click" section (3-5 links)
- Blog posts: 800-1500 words, SEO-focused, specific actionable advice
