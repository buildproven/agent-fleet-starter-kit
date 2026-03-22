# Example: MetricFlow — B2B SaaS Analytics Fleet

This is a fully filled-in example showing what a completed agent fleet looks like for a real business. Every `[YOUR_*]` placeholder from the templates has been replaced with specific values.

**The business:** MetricFlow is a B2B SaaS that provides real-time analytics dashboards for e-commerce businesses. $29/mo starter, $99/mo pro, $249/mo enterprise. Target customer: e-commerce managers at companies doing $1M-50M ARR who need better visibility into conversion funnels, cohort retention, and revenue attribution.

**The fleet:** 7 agents running on OpenClaw, coordinated via Discord. The fleet autonomously handles content marketing (weekly newsletter + daily social posts), market research, infrastructure monitoring, revenue tracking, and product development — all without manual intervention except P0 escalations and newsletter approval.

**Timezone:** America/Chicago (CST/CDT)
**Report window:** 13:00-17:30 CST (business hours)
**Discord server:** Private server with one channel per agent

## How to Use This Example

1. **Read through each agent's SOUL.md** to see how generic templates become specific, actionable instructions
2. **Notice the specificity** — "e-commerce analytics" not "your business", "conversion funnel insights" not "your content topic"
3. **Copy the templates** (from `agents/` in the kit root), then use this example as a reference while filling in your own values
4. **Don't copy this example directly** unless you're also building a B2B SaaS analytics product — the value is in seeing the pattern, not the specific content

## What Changed from Templates

| Template placeholder | MetricFlow value |
|---|---|
| `[YOUR_BUSINESS]` | MetricFlow — real-time analytics dashboards for e-commerce businesses |
| `[YOUR_BUSINESS_HOURS]` | 13:00-17:30 |
| `[YOUR_TIMEZONE]` | America/Chicago |
| `[YOUR_CHANNEL_ID]` | Specific Discord channel IDs (e.g. `1234567890123456789`) |
| `[YOUR_NAME]` | Sarah Chen (founder) |

The SCOPE, PERSONALITY, and INBOUND/OUTBOUND sections are identical to the templates — they're role-based, not business-specific. The key customizations are in PURPOSE and CORE RULES where business context matters.
