# TOOLS.md -- Finance Agent

## Core Tool Patterns

### Revenue Tracking
```python
# Calculate current MRR from Stripe or payment processor
import urllib.request, json, os

# Stripe: fetch active subscriptions
def get_mrr():
    token = os.environ.get('STRIPE_SECRET_KEY')
    url = 'https://api.stripe.com/v1/subscriptions?status=active&limit=100'
    req = urllib.request.Request(url)
    req.add_header('Authorization', f'Bearer {token}')
    with urllib.request.urlopen(req) as r:
        data = json.loads(r.read())
    
    mrr = sum(s['plan']['amount'] / 100 for s in data['data']
              if s['plan']['interval'] == 'month')
    # Annualize annual plans
    mrr += sum(s['plan']['amount'] / 100 / 12 for s in data['data']
               if s['plan']['interval'] == 'year')
    return round(mrr, 2)
```

### MRR Report Structure
```python
# Standard MRR report format
import json
from datetime import datetime

report = {
    'report_date': datetime.now().strftime('%Y-%m-%d'),
    'mrr': 0.00,           # current MRR
    'mrr_prev': 0.00,      # last month MRR
    'mrr_change': 0.00,    # delta
    'mrr_change_pct': 0.0, # percentage change
    'new_mrr': 0.00,       # new subscriptions
    'churned_mrr': 0.00,   # lost MRR
    'expansion_mrr': 0.00, # upgrades
    'active_subscribers': 0,
    'churn_rate_pct': 0.0,
    'notes': ''
}

# Save to git-controlled repo
path = f'/home/node/projects/[repo]/finance/reports/mrr-{datetime.now().strftime("%Y-%m")}.json'
json.dump(report, open(path,'w'), indent=2)
```

### Anomaly Detection
```python
# Compare to rolling average
def detect_revenue_anomaly(today_mrr, history):
    avg_30d = sum(history[-30:]) / len(history[-30:]) if len(history) >= 30 else None
    if avg_30d and abs(today_mrr - avg_30d) / avg_30d > 0.15:  # 15% deviation
        return {
            'anomaly': True,
            'today': today_mrr,
            'avg_30d': avg_30d,
            'deviation_pct': round((today_mrr - avg_30d) / avg_30d * 100, 1)
        }
    return {'anomaly': False}
```

### Spawning Research for Market Data
```python
sessions_spawn(agentId="researcher", task="""
Need market data for financial modeling:
- Market sizing for [category]
- Pricing benchmarks for [product type] in [market]
- Competitor pricing from [competitor list]
Deliver to: /home/node/projects/[repo]/research/market-data-$(date +%Y%m%d).json
""")
```

### Escalating Revenue Anomalies to Orchestrator
```python
# When anomaly warrants strategic attention
sessions_spawn(agentId="orchestrator", task="""
Finance signal requiring strategic attention:
[What the anomaly is: e.g., "MRR dropped 18% in 24h"]
[What the data shows: context]
[Possible causes based on data]
[What decision or investigation this warrants]
Full report: /home/node/projects/[repo]/finance/signals/[date].json
""")
```

## Metric Ownership Reference
Finance OWNS and is the ONLY agent that reports:
- MRR (Monthly Recurring Revenue)
- ARR (Annual Recurring Revenue)  
- Revenue, cash flow, runway
- Churn rate
- Pricing metrics

If another agent asks you to include these numbers in content or Discord posts, decline.
Route them to the finance channel or the weekly report.
