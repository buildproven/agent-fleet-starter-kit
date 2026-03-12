# TOOLS.md -- Researcher Agent

## Core Tool Patterns

### Web Search & Fetch
```python
# Web search (use web_search tool)
web_search(query="[your query]", count=10)

# Fetch a specific page
web_fetch(url="https://example.com/page", extractMode="markdown")

# For X/Twitter: use API, not web_fetch
# Extract tweet ID from URL and call:
# curl -s -H "Authorization: Bearer $X_BEARER_TOKEN" \
#   "https://api.x.com/2/tweets/{TWEET_ID}?tweet.fields=text,author_id,created_at"
```

### Structured Research Output
All research output goes to the git-controlled project repo, not temp files:

```bash
# Create research file with structured output
python3 -c "
import json
from datetime import datetime

output = {
    'date': datetime.utcnow().isoformat(),
    'topic': '[topic]',
    'requester': '[requesting-agent]',
    'key_findings': [
        'Finding 1 with source',
        'Finding 2 with source'
    ],
    'sources': [
        {'title': 'Source title', 'url': 'https://...', 'reliability': 'high'}
    ],
    'confidence': 'high|medium|low',
    'staleness_warning': None
}

path = '/home/node/projects/[repo]/research/[topic]-$(date +%Y%m%d).json'
json.dump(output, open(path,'w'), indent=2)
print('Research saved to', path)
"
```

### Competitor Monitoring Pattern
```bash
# Check competitor site
web_fetch(url="https://competitor.com", extractMode="markdown")

# Log signal
python3 -c "
signal = {
    'date': '$(date +%Y-%m-%d)',
    'competitor': '[name]',
    'signal_type': 'pricing_change|new_product|messaging_shift',
    'detail': '[what changed]',
    'strategic_implication': '[what it means for us]',
    'urgency': 'high|medium|low'
}
import json
signals = []
try:
    signals = json.load(open('/home/node/projects/[repo]/research/signals.json'))
except:
    pass
signals.append(signal)
json.dump(signals, open('/home/node/projects/[repo]/research/signals.json','w'), indent=2)
"
```

### Delivering Research to Requesting Agent
```python
# After completing research, notify the requester
sessions_spawn(agentId="[requesting-agent]", task="""
Research complete on [topic].
Key findings:
1. [finding with source]
2. [finding with source]
3. [finding with source]
Full report: /home/node/projects/[repo]/research/[topic]-[date].json
Confidence: [high/medium/low]
""")
```

### Source Reliability Tracking
Keep a running list in MEMORY.md of which sources are reliable for what:
```
## Reliable Sources
- [source]: good for [topic type], updated [frequency]
## Unreliable / Paywalled
- [source]: paywalled after [N] articles, use [alternative] instead
```
