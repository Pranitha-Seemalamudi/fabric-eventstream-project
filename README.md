# Real-Time Order Event Streaming with Microsoft Fabric

![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-Real--Time%20Intelligence-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Azure Event Hub](https://img.shields.io/badge/Azure%20Event%20Hub-Compatible-0089D6?style=for-the-badge&logo=microsoftazure&logoColor=white)
![KQL](https://img.shields.io/badge/KQL-Kusto%20Query%20Language-00B4D8?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A **production-style real-time event streaming pipeline** built entirely inside **Microsoft Fabric** using **Eventstream**, **Eventhouse**, and **KQL**. Simulates a live e-commerce order lifecycle and delivers instant analytics on a Power BI real-time dashboard.

---

## What This Project Does

This project streams simulated e-commerce order events through Microsoft Fabric's native Real-Time Intelligence stack — from a Fabric Notebook producer all the way to live KQL dashboards — with no external infrastructure required.

```
Fabric Notebook (Producer)
       │  azure-eventhub SDK
       ▼
┌─────────────────────────────────────────────┐
│              EVENTSTREAM                    │
│                                             │
│  Source   →  Custom App Endpoint            │
│                                             │
│  Transforms:                                │
│    • Filter  — high-value orders (>R$500)   │
│    • Derived — SLA breach flag              │
│    • Aggregate — tumbling 1-min window      │
│                                             │
│  Destinations:                              │
│    ├── Eventhouse / KQL Database            │
│    └── Lakehouse (Delta table)              │
└─────────────────────────────────────────────┘
       │                    │
       ▼                    ▼
  KQL Database          Lakehouse
  (real-time)           (historical)
       │
       ▼
  Power BI Real-Time Dashboard
```

---

## Order Lifecycle Events

Each event captures one stage of an order's journey:

```
order_placed  →  payment_confirmed  →  shipped  →  out_for_delivery  →  delivered
```

### Event Schema (JSON)

```json
{
  "event_id":         "uuid",
  "event_type":       "order_placed | payment_confirmed | shipped | out_for_delivery | delivered",
  "order_id":         "ORD-12345",
  "customer_state":   "SP",
  "product_category": "electronics",
  "payment_type":     "credit_card | boleto | voucher | debit_card",
  "payment_value":    249.90,
  "review_score":     5,
  "is_high_value":    false,
  "event_timestamp":  "2026-05-28T10:00:00Z"
}
```

---

## Tech Stack

| Component | Role |
|---|---|
| **Microsoft Fabric Eventstream** | Real-time event ingestion, transformation, routing |
| **Microsoft Fabric Eventhouse** | KQL Database — stores and serves streaming data |
| **KQL (Kusto Query Language)** | Real-time analytics and dashboard queries |
| **Microsoft Fabric Lakehouse** | Delta table destination for historical storage |
| **Fabric Notebook** | Python event producer (runs inside Fabric) |
| **azure-eventhub SDK** | Event Hub-compatible client to push events |
| **Power BI** | Real-time streaming dashboard |

---

## Project Structure

```
fabric-eventstream-project/
│
├── notebooks/
│   ├── 01_event_producer.ipynb     # Streams Olist-style order events into Eventstream
│   └── 02_kql_queries.ipynb        # All KQL queries with explanations
│
├── kql/
│   ├── 01_create_table.kql         # DDL: create OrderEvents table in Eventhouse
│   ├── 02_ingestion_mapping.kql    # JSON-to-KQL column mapping for Eventstream
│   └── 03_realtime_queries.kql     # Dashboard queries: funnel, revenue, alerts
│
├── .env.example                    # Connection string template
├── requirements.txt                # Python dependencies
├── LICENSE
└── README.md
```

---

## Quickstart

### Prerequisites
- A **Microsoft Fabric workspace** with Real-Time Intelligence workload enabled
- Python 3.11+ (only needed if running the producer locally instead of in a Fabric Notebook)

---

### Step 1 — Create the Eventhouse

1. In your Fabric workspace → **+ New item** → **Eventhouse**
2. Name it `olist-eventhouse` → **Create**
3. Open the auto-created **KQL Database**
4. Click **Explore your data** → open a KQL Queryset
5. Run [`kql/01_create_table.kql`](kql/01_create_table.kql) to create the `OrderEvents` table
6. Run [`kql/02_ingestion_mapping.kql`](kql/02_ingestion_mapping.kql) to set up the JSON mapping

---

### Step 2 — Create the Eventstream

1. In your workspace → **+ New item** → **Eventstream**
2. Name it `olist-order-stream` → **Create**
3. On the canvas: **Add source** → **Custom App**
4. Click on the **CustomEndpoint-Source** node → **Keys** tab → copy **Connection string - primary key** and the **Event Hub name**
5. Click **Associate event schema** → select **JSON** → upload or paste the schema fields from the Event Schema above
6. Click **Add destination** → **Eventhouse** → select your KQL Database → table: `OrderEvents` → mapping: `OrderEventsMapping`
7. (Optional) Add a second destination → **Lakehouse** → table: `order_events_raw`
8. Click **Publish**

---

### Step 3 — Configure the Producer Notebook

1. Upload [`notebooks/01_event_producer.ipynb`](notebooks/01_event_producer.ipynb) to your Fabric workspace
2. Open it → in **Cell 2**, paste your connection string and Event Hub name:

```python
CONNECTION_STR = "Endpoint=sb://..."   # from Step 2, Keys tab
EVENTHUB_NAME  = "olist-order-stream"  # from Step 2, Keys tab
```

3. **Run all cells** — events start flowing immediately

---

### Step 4 — Add Eventstream Transformations (no-code)

In the Eventstream canvas, use the **Transform events** menu to add:

| Transform | Purpose |
|---|---|
| **Filter** | Pass only `is_high_value == true` to an alert stream |
| **Aggregate** | Count orders per state in a 1-minute tumbling window |
| **Derived column** | Add `sla_breached` flag based on delivery latency |

---

### Step 5 — Query Live Data

Open your KQL Database → **Explore your data** → paste queries from [`kql/03_realtime_queries.kql`](kql/03_realtime_queries.kql):

```kql
// Events per minute — real-time time chart
OrderEvents
| where event_timestamp > ago(30m)
| summarize event_count = count() by bin(event_timestamp, 1m), event_type
| render timechart
```

```kql
// Top states by revenue
OrderEvents
| where event_type == "order_placed"
| summarize total_revenue = sum(payment_value) by customer_state
| top 10 by total_revenue desc
| render barchart
```

```kql
// High-value order alerts (last 5 minutes)
OrderEvents
| where event_timestamp > ago(5m)
| where is_high_value == true
| project event_timestamp, order_id, customer_state, payment_value
| sort by payment_value desc
```

---

### Step 6 — Build a Power BI Real-Time Dashboard

1. In your KQL Database → **Build Power BI report**
2. Pin the timechart and bar chart visuals to a new dashboard
3. Set auto-refresh to **30 seconds**
4. Watch the dashboard update live as the notebook streams events

---

## KQL Queries Reference

| Query | What it shows |
|---|---|
| Events per minute | Throughput by event type over time |
| Revenue by state | Top 10 states by total order value |
| Revenue by category | Category share (pie chart) |
| High-value alerts | Orders >R$500 in the last 5 minutes |
| Order funnel | Conversion counts across all lifecycle stages |
| Payment method split | Count and average value per payment type |
| Review scores | Average satisfaction by product category |
| Tumbling window | 5-minute order buckets over 2 hours |

All queries are in [`kql/03_realtime_queries.kql`](kql/03_realtime_queries.kql) and [`notebooks/02_kql_queries.ipynb`](notebooks/02_kql_queries.ipynb).

---

## Related Project

This project is part of a broader **Microsoft Fabric + AI** portfolio:

**[fabric-langgraph-agent](https://github.com/Pranitha-Seemalamudi/fabric-langgraph-agent)** — A multi-agent LangGraph AI system that answers natural language business questions over a Fabric Lakehouse using Claude (Anthropic), with a Medallion architecture (Bronze → Silver → Gold) on the Olist Brazilian E-Commerce dataset.

---

## License

MIT — see [LICENSE](LICENSE)
