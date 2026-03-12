# TOOLS.md -- Ops Agent

## Core Tool Patterns

### Cron Management
```bash
# List all registered cron jobs
openclaw cron list

# Check a specific cron's last run
openclaw cron status [cron-id]

# Trigger a cron manually (for testing or recovery)
openclaw cron trigger [cron-id]

# Create a new cron job
openclaw cron create --file /home/node/projects/[repo]/cron-patterns/[pattern].json

# Disable a broken cron temporarily
openclaw cron disable [cron-id]
```

### Token Management
```bash
# Check token expiry (example pattern)
python3 -c "
import json, os
from datetime import datetime
tokens_file = '/home/node/projects/[repo]/config/tokens.json'
tokens = json.load(open(tokens_file))
for name, meta in tokens.items():
    exp = datetime.fromisoformat(meta.get('expires_at', '2099-01-01'))
    days_left = (exp - datetime.now()).days
    if days_left < 7:
        print(f'WARNING: {name} expires in {days_left} days')
    else:
        print(f'OK: {name} ({days_left}d remaining)')
"

# Refresh a token (platform-specific — add your patterns here)
# LinkedIn: POST https://www.linkedin.com/oauth/v2/accessToken with refresh_token
# Twitter/X: most tokens don't expire; if they do, need OAuth 2.0 flow
```

### Incident Logging
```bash
# Log an infrastructure incident
python3 -c "
import json
from datetime import datetime
incident = {
    'timestamp': datetime.utcnow().isoformat(),
    'severity': 'P1',
    'component': '[what broke]',
    'error': '[exact error message]',
    'root_cause': '[why it broke]',
    'fix_applied': '[what fixed it]',
    'prevention': '[how to catch this earlier next time]',
    'status': 'resolved'
}
incidents = []
try:
    incidents = json.load(open('/home/node/projects/[repo]/ops/incidents.json'))
except:
    pass
incidents.append(incident)
json.dump(incidents, open('/home/node/projects/[repo]/ops/incidents.json','w'), indent=2)
print('Incident logged')
"
```

### System Health Checks
```bash
# Disk usage check
df -h /home/node/projects/ | awk 'NR>1 {print $5, $6}'

# Process health
ps aux | grep openclaw

# Gateway status
openclaw gateway status

# Check error logs (last 50 lines)
tail -50 /var/log/openclaw/gateway.log 2>/dev/null || echo "Log not found"
```

### P0 Escalation (use sparingly)
```bash
# Only when: token expired that requires human to buy/renew, or system down > 30min
curl -s -X POST [YOUR_WEBHOOK_URL] \
  -H "Content-Type: application/json" \
  -d '{
    "source": "ops",
    "event_type": "p0_escalation",
    "content": "[5 lines max. What broke. What was tried. What human needs to do.]"
  }'
```

## Secret Handling Rules
- NEVER log API keys or tokens
- Mask secrets in output: `token[:8]...` at most
- Store secrets in environment variables, not files
- If a secret is accidentally logged, rotate it immediately
