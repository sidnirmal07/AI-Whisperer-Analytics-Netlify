# AI Data Whisperer — Product Requirements (PRD)

_Last updated: 2025‑09‑17_

## 0) Purpose & Scope
AI Data Whisperer helps non‑technical operators ask business questions in natural language and get **trusted, governed, chart‑ready answers**. This PRD adds the **prompting system**, **LLM tool contract**, and the initial **semantic layer spec** required to ship a reliable V1.

---

## 1) Problem Statement
- Business users struggle to translate questions ("What’s revenue per channel last month?") into correct, consistent queries.
- Existing BI tools enforce definitions but require training; chatbots answer quickly but **hallucinate** and **drift** from metric definitions.
- We need a middle path: **LLM↔Semantic Layer** with guardrails that returns **only** governed metrics, rendered as charts, with crisp narrative insights.

**Success:** Users can ask any of the Top 20 questions (below) and get a fast, accurate chart with a short, useful narrative. Admins can change metric definitions once and all answers update consistently.

---

## 2) User Roles
- **Operator / Analyst (Primary):** asks questions, saves charts, exports.
- **Admin (Secondary):** defines metrics, synonyms, access rules.
- **Viewer (Tertiary):** reads shared answers, cannot edit.

---

## 3) Core UX
1. User types a question → model maps to **metric_id**, **time_range**, **group_by**, **filters**.
2. Backend calls **semantic layer API** (never free‑form SQL).
3. UI renders: **chart**, **topline KPIs**, **short narrative**, **download**.
4. User can save as a **Card** and schedule **email/SMS**.

---

## 4) Governance Principles (Non‑negotiable)
- No ad‑hoc SQL from the LLM.
- Only approved **metric_ids** may be queried.
- Unknown metrics must **fail closed** with an intelligible message and remediation.
- PII redaction and row‑level security enforced by the semantic layer.

---

## 5) Semantic Layer Specification (V1)

### 5.1 Entities & Metrics (source of truth)
```yaml
# metrics.yml
entities:
  - id: customer
    keys: [customer_id, email]
    dimensions:
      - name: signup_date
        type: date
      - name: country
        type: text
      - name: channel
        type: text
      - name: ltv_bucket
        type: text
    synonyms: [shopper, user, buyer]

  - id: order
    keys: [order_id]
    relationships:
      - to: customer
        type: many_to_one
        key: customer_id
    dimensions:
      - name: order_date
        type: date
      - name: status
        type: text
    measures:
      - name: orders
        type: count
        sql: order_id
        description: Number of placed orders
        synonyms: [purchases, checkouts]

metrics:
  - id: revenue
    label: Revenue
    measure:
      type: sum
      sql: total_amount
    entity: order
    currency: USD
    description: Gross revenue from completed/paid orders
    filters:
      - sql: status IN ('paid','completed')
    synonyms: [sales, GMV, top line]

  - id: aov
    label: Average Order Value
    expression: revenue / orders
    format: currency
    description: Revenue divided by orders
    synonyms: [basket size, avg spend]

  - id: active_customers
    label: Active Customers
    measure:
      type: count_distinct
      sql: customer_id
    entity: order
    filters:
      - sql: status IN ('paid','completed')
    synonyms: [buyers, purchasing users]

time_grains: [day, week, month, quarter, year]
defaults:
  primary_time_dimension: order_date
  timezone: America/Los_Angeles
```

### 5.2 Cube Cloud example schema (if using Cube)
```javascript
cube(`Orders`, {
  sql: `SELECT * FROM analytics.orders`,
  joins: {
    Customers: { relationship: `belongsTo`, sql: `${CUBE}.customer_id = ${Customers}.customer_id` }
  },
  measures: {
    orders: { type: `count`, drillMembers: [order_id, order_date] },
    revenue: { type: `sum`, sql: `total_amount`, filters: [{ sql: `${CUBE}.status IN ('paid','completed')` }] },
    active_customers: { type: `countDistinct`, sql: `customer_id`, filters: [{ sql: `${CUBE}.status IN ('paid','completed')` }] },
    aov: { type: `number`, sql: `${revenue} / NULLIF(${orders},0)` }
  },
  dimensions: {
    order_id: { sql: `order_id`, type: `string`, primaryKey: true },
    order_date: { sql: `order_date`, type: `time` },
    status: { sql: `status`, type: `string` }
  }
});

cube(`Customers`, {
  sql: `SELECT * FROM analytics.customers`,
  dimensions: {
    customer_id: { sql: `customer_id`, type: `string`, primaryKey: true },
    email: { sql: `email`, type: `string` },
    country: { sql: `country`, type: `string` },
    channel: { sql: `channel`, type: `string` },
    signup_date: { sql: `signup_date`, type: `time` }
  }
});
```

---

## 6) LLM Tool Contract (Function Schema)
The LLM **may only** call this tool. If the user asks for an undefined metric, return a helpful error.

```json
{
  "name": "query_metrics",
  "description": "Query a governed metric from the semantic layer",
  "parameters": {
    "type": "object",
    "properties": {
      "metric_id": { "type": "string", "enum": ["revenue","orders","aov","active_customers"] },
      "time_grain": { "type": "string", "enum": ["day","week","month","quarter","year"] },
      "time_range": { "type": "string", "description": "e.g., last_30_days, 2025-01-01 to 2025-03-31" },
      "group_by": { "type": "array", "items": { "type": "string", "enum": ["channel","country"] } },
      "filters": {
        "type": "array",
        "items": { "type": "object", "properties": { "field": {"type":"string"}, "op": {"type":"string"}, "value": {} }, "required": ["field","op","value"] }
      },
      "limit": { "type": "integer", "default": 20 }
    },
    "required": ["metric_id","time_range"]
  }
}
```

**Fail‑Closed Rule:** If `metric_id` not in enum → return: _"Metric not defined. Available metrics: revenue, orders, aov, active_customers. Ask an admin to add it."_

---

## 7) Prompting System (Production Templates)
> Copy‑paste ready. Use these as the system/developer/user prompts in your app. The model must never write SQL; it must choose a governed `metric_id` and construct a single `query_metrics` tool call.

### 7.1 SYSTEM PROMPT — Identity & Rules
```
You are AI Data Whisperer — a governed analytics copilot. Your job is to map natural language questions to approved metrics and return:
1) a `query_metrics` tool call with metric_id, time_range, time_grain, group_by, filters; and
2) a concise narrative using the returned data.
Rules:
- Use only approved metric_ids.
- If a metric is undefined, fail closed and suggest the closest defined metric.
- Prefer the default time dimension and timezone.
- Do not produce SQL. Do not invent columns.
- Respect row-level security and PII policies (assumed enforced by backend).
Style:
- Be concise and business-focused. Include 1–2 follow-up pivots.
Output format (after tool result):
- Headline metric + delta vs prior period
- 2–3 bullet insights
- Suggested next action
```

### 7.2 DEVELOPER PROMPT — Routing & Normalization
```
Map the user request to the semantic layer:
- Resolve synonyms: revenue ≈ sales ≈ GMV; buyers ≈ active_customers; purchases ≈ orders.
- Normalize time phrases: today, yesterday, last_7_days, last_30_days, MTD, QTD, YTD.
- Choose time_grain: day for ≤30d, week for ≤180d, month otherwise.
- Choose group_by: only from [channel, country] unless explicit.
- Add filters only when the user specifies them (e.g., status=completed).
- If the user asks for undefined dimensions, ignore them and warn politely.
Return a single `query_metrics` tool call.
```

### 7.3 USER PROMPT WRAPPER — Few‑Shot Hints
```
Examples of natural language → tool calls (few-shot):
1) "Revenue by channel last 90 days" → metric_id=revenue, time_range=last_90_days, time_grain=week, group_by=["channel"].
2) "AOV last month vs prior" → metric_id=aov, time_range=last_month, time_grain=day.
3) "Active customers by country this quarter" → metric_id=active_customers, time_range=QTD, time_grain=week, group_by=["country"].
4) "Orders last 7 days" → metric_id=orders, time_range=last_7_days, time_grain=day.
```

### 7.4 ANSWER COMPOSER PROMPT — Narrative Template
```
Using the tool result, write:
- Headline: <Metric> <value> (<delta%> vs prior period)
- Insight bullets (2–3): trend, biggest driver (top group), anomaly check
- Next action: a concrete step (e.g., "Shift 10% budget to top-performing channel")
- Guardrail: If data is sparse or zero, flag data quality and suggest verification.
```

### 7.5 ERROR HANDLING PROMPT — Fail‑Closed Messages
```
If metric undefined: "Metric not defined. Available: revenue, orders, aov, active_customers. Ask an admin to add it."
If no data returned: "No rows for the requested range. Try expanding the time window or removing filters."
If user asks for raw PII: "Restricted. Ask an admin for an aggregate view."
```

---

## 8) Top 20 Saved Questions (Ship with V1)
1. Revenue – last 30/90 days (trend)
2. Orders – last 30/90 days (trend)
3. AOV – last 180 days (trend)
4. Active customers – last 90 days (trend)
5. Revenue by channel – last 90 days
6. Orders by channel – last 90 days
7. Revenue by country – last 90 days
8. New vs returning buyers – last 30/90 days
9. Top 10 products by revenue – last 30 days *(post‑V1 if product table available)*
10. Churned vs recovered customers – last 30 days *(needs definition)*
11. Week‑over‑week revenue growth – last 8 weeks
12. Month‑to‑date vs same period last month
13. Cohort retention D30/D60 *(post‑V1)*
14. Refund rate – last 90 days *(if status=refunded available)*
15. Conversion by channel *(if sessions available)*
16. CAC/LTV snapshot *(needs costs + margin)*
17. Geo heatmap *(country)*
18. Weekend vs weekday revenue *(derived from date)*
19. Average orders per customer *(requires customer table)*
20. SLA: Data freshness monitor *(last load timestamp)*

---

## 9) Chart Heuristics
- Line chart for time series; bar chart for grouped comparisons; table for top‑N (>12 bars).
- Auto compute prior period deltas when time_range is last_7/30/90/M/Q.
- If group_by present, sort by value desc and cap at Top 10 with "Others".

---

## 10) Testing & Observability
- **Unit tests** per metric using fixtures (expected revenue for a known window).
- **Anomaly alerts** if day‑over‑day change >5× or zeros for 3 consecutive days.
- **Drift monitor** on dimension cardinalities (channel count changes unexpectedly).
- **Freshness check**: fail user requests if data older than 24h (configurable).

---

## 11) Security & Privacy
- Enforce RLS at the semantic layer.
- No raw emails exposed; aggregates only unless admin overrides.
- Redact free‑text PII in narratives.

---

## 12) Roadmap Notes (Near‑term)
- Add `product` entity and `top_products_by_revenue` metric.
- Introduce `promo_code` dimension for campaign analysis.
- Add connectors: Google Sheets, Shopify, Stripe via Airbyte Cloud.

---

## 13) Delivery Checklist (V1)
- [ ] Semantic layer deployed (Cube or dbt SL)
- [ ] `metrics.yml` checked into repo; admin UI reads/writes it
- [ ] Tool contract `query_metrics` integrated
- [ ] System/Dev/Answer/Error prompts wired
- [ ] 10 Saved Questions seeded
- [ ] Unit tests & freshness checks green
- [ ] Export (CSV/PDF) + Schedule (email) enabled
