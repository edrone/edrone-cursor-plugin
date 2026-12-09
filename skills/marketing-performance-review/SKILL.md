---
name: marketing-performance-review
description: Review an online store's marketing performance in edrone for a chosen period - revenue attributed to edrone, channels, newsletters, automations, audience and best sellers - and finish with prioritized findings. Use when the user asks for a marketing review, a weekly or monthly report, a performance summary, or an audit of their edrone results.
---

Use this skill to produce one structured review of a period from the user's edrone data.

## Period

- Use the period the user names. When they name none, use the last 30 full days and say so in the first line of the answer.
- Pass dates as calendar dates in `YYYY-MM-DD` format. Both ends are inclusive.
- Most tools return the comparison with the previous period of equal length. Use that comparison; do not compute your own from a second call unless the user asks for a different baseline.

## Steps

1. Headline numbers: call `get_dashboard_top_kpis` and `get_revenue_summary`.
2. Contribution: call `get_edrone_impact` to get the share of store revenue attributed to edrone.
3. Channels: call `get_revenue_by_channel` and rank channels by revenue and by share of total.
4. Newsletters: call `get_newsletter_reports`. Name the three strongest and the three weakest campaigns by attributed revenue, with their open and click rates.
5. Automations: call `get_automation_reports`. Name the automations that bring the most revenue, and any with sends but no conversions.
6. Audience: call `get_subscribers_growth` and `get_rfm_segment_statistics` to describe how the contact base and its segments changed.
7. Products: call `list_product_bestsellers` for the store-wide best sellers.

Run the steps in this order. When the user asks about only one area, run only the steps for that area.

## Output

Write the review in the user's language with these sections:

1. Summary - three sentences at most, with the headline numbers and the direction of change.
2. Revenue and channels - a table with channel, revenue, orders and share of total.
3. Campaigns - best and weakest newsletters and automations, each with the metric that explains its position.
4. Audience - growth and the segment changes that matter.
5. Products - the top best sellers.
6. What to do next - three to five recommendations. Each one names the number it is based on.

## Rules

- Use only numbers returned by the tools. Never estimate, extrapolate or fill a gap with a typical industry value.
- When a tool returns no data or an error for a step, say which part of the review is missing and continue with the remaining steps.
- Keep attributed revenue and total store revenue apart, and label each figure.
- The store is taken from the signed-in edrone account. Never ask the user for a store id or tracker id.
- Recommendations describe actions for the user to take. Do not create, change or send anything as part of this review.
