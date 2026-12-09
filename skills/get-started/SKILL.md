---
name: get-started
description: Set up and verify the edrone connection, then show what the store's edrone data can answer. Use right after installing the edrone plugin, or when the user asks how to start, what they can do with edrone here, or whether the connection works.
---

Use this skill to confirm that the edrone connection works and to give the user a first useful result from their own store data.

## Steps

1. Call `get_dashboard_top_kpis` for the last 30 full days. Pass the range as calendar dates in `YYYY-MM-DD` format; both ends are inclusive.
2. If the call succeeds, tell the user the connection works and summarize the result in three or four lines: impact rate, total revenue, average order value and how each compares with the previous period.
3. Offer three follow-up questions that fit the numbers you just saw. Pick from these areas:
   - Campaigns: `get_newsletter_reports` and `get_automation_reports`.
   - Revenue: `get_revenue_by_channel` and `get_edrone_impact`.
   - Audience: `get_subscribers_growth` and `get_rfm_segment_statistics`.
   - Products: `list_product_bestsellers`.
   - How edrone works: `search_help_center`, then `get_help_center_article` for the article that fits.
4. Mention that a full review of a period is available by asking for a marketing performance review.

## If the connection does not work

- When a tool reports that authorization is missing or expired, ask the user to reconnect edrone in the plugin settings and sign in with their edrone account.
- When a tool returns an error, quote the error message and stop. Do not retry more than once and do not describe data you did not receive.

## Rules

- The store is taken from the signed-in edrone account. Never ask the user for a store id, tracker id or API key.
- Report only numbers returned by the tools. When a value is missing, say that it is missing.
- Keep the first answer short. The goal is a working connection and one clear next step.
- Only read data in this skill. Do not import contacts and do not prepare or confirm any change to the account here.
