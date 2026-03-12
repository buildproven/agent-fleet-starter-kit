# TOOLS.md -- Marketer Agent

## Core Tool Patterns

### Content Queue Management
```python
# Read current queue
import json
queue = json.load(open('/home/node/projects/[repo]/data/content-queue.json'))
print(f"Queue depth: {len(queue)} posts")

# Move post from staging to queue
staging = json.load(open('/home/node/projects/[repo]/data/staging-posts.json'))
approved = [p for p in staging if p.get('status') == 'approved']
# append approved to queue, remove from staging
```

### Social Platform API Patterns
```bash
# LinkedIn post
curl -s -X POST "https://api.linkedin.com/v2/ugcPosts" \
  -H "Authorization: Bearer $LINKEDIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"author":"urn:li:person:[ID]","lifecycleState":"PUBLISHED","specificContent":{"com.linkedin.ugc.ShareContent":{"shareCommentary":{"text":"[content]"},"shareMediaCategory":"NONE"}},"visibility":{"com.linkedin.ugc.MemberNetworkVisibility":"PUBLIC"}}'

# Twitter/X post
curl -s -X POST "https://api.twitter.com/2/tweets" \
  -H "Authorization: Bearer $X_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"text":"[content max 280 chars]"}'
```

### Auth Health Check
```bash
# Test LinkedIn token
curl -s -H "Authorization: Bearer $LINKEDIN_TOKEN" \
  "https://api.linkedin.com/v2/me" | python3 -c "import json,sys; d=json.load(sys.stdin); print('OK' if 'id' in d else 'AUTH_FAILED')"

# Test Twitter token
curl -s -H "Authorization: Bearer $X_BEARER_TOKEN" \
  "https://api.twitter.com/2/users/me" | python3 -c "import json,sys; d=json.load(sys.stdin); print('OK' if 'data' in d else 'AUTH_FAILED')"
```

### Spawning Writer When Queue is Low
```python
sessions_spawn(agentId="writer", task="""
Queue is low at [N] posts. Need more content.
Draft [10] posts targeting [audience] on these topics:
- [topic 1 from content strategy]
- [topic 2]
- [topic 3]
Stage to: /home/node/projects/[repo]/data/staging-posts.json
Priority: [urgent if queue < 3, normal otherwise]
""")
```

### Spawning Ops for Auth Failures
```python
sessions_spawn(agentId="ops", task="""
Social auth failure on [platform].
Error: [exact error message]
Token path/env var: [where the token lives]
Last known good: [when it last worked]
Need: token refresh or new token setup
""")
```

### Performance Tracking
```python
# Log post performance
import json
perf = {
    'post_id': '[id]',
    'platform': '[platform]',
    'posted_at': '[timestamp]',
    'impressions': 0,
    'engagements': 0,
    'clicks': 0
}
# Append to performance log
records = json.load(open('/home/node/projects/[repo]/data/post-performance.json'))
records.append(perf)
json.dump(records, open('/home/node/projects/[repo]/data/post-performance.json','w'), indent=2)
```

## Platform Limits Reference
| Platform | Char limit | Best posting times (CST) |
|----------|-----------|--------------------------|
| LinkedIn | 3000 | 8:30am, 1:15pm |
| Twitter/X | 280 | 8:30am, 8pm |
| Threads | 500 | 1:15pm, 8pm |

No Sunday posts. No holidays. Quality > quantity.
