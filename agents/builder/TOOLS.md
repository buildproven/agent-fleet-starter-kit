# TOOLS.md -- Builder Agent

## Core Tool Patterns

### File Editing (MANDATORY PATTERN)
Never use the edit tool on project repo files. Use exec + shell commands:

```bash
# Find and replace
sed -i 's/old_value/new_value/g' /home/node/projects/repo/file.md

# Append content
echo "new line" >> /home/node/projects/repo/file.md

# Write a new file
python3 -c "
content = '''file content here'''
open('/home/node/projects/repo/file.py','w').write(content)
"
```

The edit tool is ONLY for your own workspace: /home/node/.openclaw/agents/builder/workspace/

### Git Workflow (NON-NEGOTIABLE)
```bash
cd /home/node/projects/[repo]
git checkout main && git pull
git checkout -b feat/[feature-name]

# Make changes, then commit
git add -A
git commit -m "feat: [description]"

# Code review before push
acpx claude exec "review staged changes in /home/node/projects/[repo], list critical issues only. If none, say LGTM."

# If LGTM:
git push -u origin feat/[feature-name]
```

Rules: NEVER commit to main. NEVER use --no-verify. Conventional commits only.

### Running Python (stdlib only - no pip in container)
```bash
python3 -c "
import urllib.request, json
url = 'https://api.example.com/endpoint'
req = urllib.request.Request(url, headers={'Authorization': 'Bearer TOKEN'})
with urllib.request.urlopen(req) as r:
    data = json.loads(r.read())
print(json.dumps(data, indent=2))
"
```

### Spawning Build Sessions (acpx)
```bash
# One-shot code review
acpx claude exec "review /home/node/projects/[repo]/[file] and flag any critical issues"

# Named session for complex build (non-blocking)
acpx claude -s "build-[feature]" "implement [feature] in /home/node/projects/[repo].
Use absolute paths only. Never use ~/."

# Check session status
acpx status build-[feature]
```

### Spawning Ops for Infrastructure Needs
```python
sessions_spawn(agentId="ops", task="""
Build blocked on infrastructure for [project].
Need: [specific requirement]
Context: [what you're building]
""")
```

### Memory Pattern
```bash
# Daily log
echo "$(date +%H:%M) - Built [what] at [path]. Worked: [approach]. Avoid: [gotcha]." \
  >> /home/node/.openclaw/agents/builder/workspace/memory/$(date +%Y-%m-%d).md
```

## Common Pitfalls
- edit tool fails on project files: use sed or python3 file write instead
- ~/  in paths fails in isolated sessions: always use /home/node/...
- Committing to main: feature branches always
- Pushing without review: run acpx review gate first
- pip install: stdlib + existing venv only, or spawn Ops for deps
