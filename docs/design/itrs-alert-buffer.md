# Design: ITRS Alert Buffer (webhook receiver → REST for Geneos)

A small service on OpenShift that **receives ITRS Analytics webhook
notifications**, keeps the **last 24 h** of them durably on a PVC, and **serves
them back over REST** in the flat-JSON shape the **Geneos REST Extractor**
consumes.

Produced with this repo's skills, following the `system-design` reasoning loop:
`requirements-scoping` → `back-of-the-envelope` → `api-design` →
`data-storage` / `consistency-coordination` → `resilience-failure` →
`observability` → `scaling-evolution`, with the diagram from
`architecture-diagram` ([itrs-alert-buffer-diagram.html](itrs-alert-buffer-diagram.html)).
There is a deployment sketch in [itrs-alert-buffer-openshift.yaml](itrs-alert-buffer-openshift.yaml).

Sources: the ITRS Analytics Notifications 3.13 user guide and its Webhook
integration page, and the Geneos 7.12 REST Extractor page. Facts taken from them
are marked **[doc]**. Assumptions are marked **[assume]**.

---

## 1. Problem & scope

**One sentence:** take ITRS Analytics' push-style notifications and turn them
into a pull-style, filterable, 24-hour alert view that Geneos can sample.

### Functional (core)
1. **Ingest** an ITRS Analytics webhook (`POST`/`PUT`, JSON) for TRIGGERED,
   REMINDER and CLEARED notifications. Store it durably before acknowledging.
2. **Keep 24 h** of notification events, plus a derived **current state per
   alert**. Expire anything older.
3. **Serve REST views** that the REST Extractor can map to dataviews:
   - active alerts (current state)
   - recent events
   - a per-severity summary
4. **Multi-team reads.** Many teams each point their own REST Extractor
   samplers at the service and see **only the alerts relevant to them**. Each
   team has its own credential and a named, centrally defined **view** (a saved
   filter). Teams onboard through config, not code.
5. **Survive pod loss** without losing stored history (PVC), and keep receiving
   while one pod is down (replicas).

### Non-functional
| Constraint | Target | Why |
|---|---|---|
| Ingest volume | 50k notifications / 24 h (also check 10k) | given |
| Burst | ≤ 5k in 1 min (alert storm) **[assume]** | storms, not the average, size the write path |
| Ingest latency | p99 < 200 ms until the 2xx | the sender's retry behaviour is undocumented, so answer fast |
| Read latency | p99 < 1 s, ≪ 60 s extractor timeout **[doc: default 60 s]** | |
| Availability (ingest) | 99.9 % during pod and node loss | **no documented webhook retry [doc: none found]**, so missed deliveries may be lost |
| Durability | No acknowledged notification is lost on a pod restart | the PVC requirement |
| Read pattern | **N teams × their dataviews, each sampled every 30 s** (given) | regular polling, possibly synchronised |
| Consistency | Eventual between replicas, a few seconds of lag, but **each client sees monotonic state** (no cleared alert reappearing between two samples) | a 30 s view a few seconds stale is fine, but a flicker re-fires Geneos rules and actions |
| Isolation | One team's misconfigured sampler can't degrade the others. A team sees only its views. | multi-tenant |
| Security | TLS at the Route, basic auth on ingest **[doc: webhook supports basic only]**, Bearer/Basic on reads **[doc]** | |

### Out of scope
- Notification routing, escalation and paging. ITRS and Geneos already do this.
- Long-term history beyond 24 h, and analytics or search. Use ITRS Analytics itself for those.
- Multi-cluster or multi-region active-active.
- A UI. Geneos is the UI.

### Load-bearing facts from the docs
- **The payload is a template we author** **[doc]**. Placeholders include `${notification.name}`,
  `${severity}`, `${dateTime}` (UTC), `${entity}`, `${dimensions}`,
  `${entity.dimension[x]}`, `${metric.name}`, `${metric.value}`,
  `${metric.threshold}`, `${url}`, `${group}` and the counts.
  Each trigger has its own message **[doc]**, so we can put a **fixed `"type"`
  string** in each one (`"TRIGGERED"`, `"REMINDER"`, `"CLEARED"`).
- **There is no alert or notification ID placeholder** **[doc]**. We must derive
  a key (§5).
- **No retry, batching or dedup is documented** for webhook delivery. The sender
  logs a FAILED state **[doc]**. Design for "a missed delivery may be gone", and
  separately for "duplicates are possible".
- **The REST Extractor** expects a **top-level array of flat objects**. The
  **first column is the row key** and must be unique. Nested JSON collapses to one
  cell. The **default row limit is 200**, adjustable per gateway. The query
  language is **jq**. The default method is GET. The default timeout is 60 s.
  TLS is **not verified by default** **[doc]**.

## 2. Scale estimates (`back-of-the-envelope`, `scripts/botec.py`)

| | 50k / day | 10k / day |
|---|---|---|
| Average ingest | 0.6 /s | 0.1 /s |
| Peak, 100× factor | ~60 /s | ~12 /s |
| Storm assumption (5k/min) | ~85 /s | ~85 /s (storms don't scale with the daily total) |
| Payload, assumed 4 KB | 200 MB / 24 h | 40 MB / 24 h |
| With indexes and current state (~1.5×) | ~300 MB | ~60 MB |
| Read load, 30 teams **[assume]** | 30 teams × 3 dataviews × 2 gateways (hot-standby pair) ÷ 30 s ≈ **6 QPS** | same |
| Read load, 200 teams | 200 × 3 × 2 ÷ 30 s ≈ **40 QPS** | same |
| Worst-case synchronised burst | All 1,200 samplers fire in the same second → **1.2k req in ~1 s** | same |
| Response size per team view | Usually tens of rows, capped at the view's limit (≤ 500 × 300 B ≈ 150 KB) | same |
| Read egress | 40 QPS × ~20 KB ≈ **0.8 MB/s** | same |

**What the numbers force:**
- **Nothing on throughput.** A single SQLite or Postgres node handles about
  1k writes/s, roughly 15× our storm rate. No sharding, queue, cache or broker is
  needed.
- **The whole dataset fits in RAM** (≤ 300 MB). Even a full scan is milliseconds.
- **fsync cost is the one real limit.** One fsync per notification on network
  block storage (Ceph RBD, EBS-backed PVs) takes about 2–10 ms, which caps you at
  roughly 100–500 commits/s. That is only about 2–5× above the storm rate.
  **Group commit** (one transaction per batch, every ≤ 20 ms) takes that to
  thousands per second.
- **The read side, not the write side, shapes the API.** 50k rows, or even 10k,
  cannot go into a dataview whose default limit is 200 rows. The service must
  serve **deduplicated current state and filtered views**, never a raw 24 h dump.
- **Reads now outnumber writes (6–40 QPS against 0.6/s), but they are still
  small.** An indexed SQLite query over ≤ 50k rows takes about 1 ms, so even 40
  QPS is under 5 % of one core. The real read risk is the **synchronised burst**,
  when many samplers start together after a gateway restart. A per-view
  **response cache keyed on the DB write version** handles it: every identical
  poll between two writes gets the same bytes. It is cheap and also helps with
  the hot-standby gateway pairs that double the polling.

### Does 10k vs 50k change the design?
**No, not the architecture.** Both are about 1/1000th of what one node can do,
and both fit in memory. What 10k changes:
- **You could get away with less.** An in-memory map with an append-only JSONL
  file and an hourly compaction would be fine at 10k. At 50k, rewriting 200 MB
  snapshots starts to get wasteful. **SQLite covers both with less custom code**,
  so it is the recommendation either way.
- **PVC size**: 1 Gi is enough at 10k. Use 2 Gi at 50k for headroom, the WAL and
  VACUUM.
- **The dataview constraint is identical.** 10k rows is still 50× the default row
  limit. The filtered or current-state API is needed in both cases.
- **Multi-team reads don't depend on volume.** Read load scales with
  *teams × dataviews ÷ 30 s*, not with alerts per day, so 10k vs 50k makes no
  difference there either.

The numbers that *would* change the design are in §8.

## 3. API (`api-design`)

REST/JSON over HTTPS through an OpenShift Route. All list endpoints return a
**top-level JSON array of flat objects** with a **unique key first**, so the
extractor's jq query is just `.`.

### Ingest
```
POST /v1/webhooks/itrs          (PUT accepted too)
Authorization: Basic …          # ITRS webhook supports basic only [doc]
Content-Type: application/json

→ 200 {"accepted":true,"event_id":"…","duplicate":false}   # only after durable commit
→ 400 invalid JSON / missing required fields (the body is still stored in a reject table for debugging)
→ 401 bad credentials
→ 503 + Retry-After   only if the write queue is full (backpressure; should never trigger at these volumes)
```

**The ITRS payload template we configure.** There is one per trigger, and only
`type` differs between them:
```json
{
  "type": "TRIGGERED",
  "notification": "${notification.name}",
  "severity": "${severity}",
  "dateTime": "${dateTime}",
  "entity": ${entity},
  "dimensions": ${dimensions},
  "metric": "${metric.name}",
  "value": "${metric.value}",
  "threshold": "${metric.threshold}",
  "url": "${url}"
}
```
For **grouped** notifications, swap `entity` and `dimensions` for
`"group": "${group}"` plus the `${criticalCount}` / `${warningCount}` /
`${clearedCount}` counts. The receiver handles both shapes. Raw `entity` and
`dimensions` are stored as JSON and flattened only on output.

### Team attribution (how an alert becomes "pertinent" to a team)
An alert gets its `team` field at ingest, using the first of these that applies:
1. **The target URL path:** `POST /v1/webhooks/itrs/{team}`. Each team's ITRS
   notifications use a webhook target whose URL ends in the team name. This is
   explicit and doesn't depend on entity metadata, but needs one ITRS target per
   team.
2. **A template field:** `"team": "${entity.attribute[team].orElse[unassigned]}"`.
   This works if ITRS entities carry an owning-team attribute, and means one
   shared target for everyone.
3. Otherwise `team = "unassigned"`, which an admin view can see.

**Views** are the read-side contract. They are named filters defined centrally in
a ConfigMap, so teams don't build query strings themselves and their samplers
don't break when internals change. A view can filter on `team`, on notification
name prefix, on any flattened dimension, or on severity. A view can also span
teams, for example a shared-platform view or a NOC view.
```yaml
# ConfigMap alert-buffer-views (hot-reloaded; no restart)
views:
  payments-prod:
    match: {team: [payments], dimension: {env: prod}}
    max_rows: 500
  platform-noc:
    match: {severity: [critical]}          # cross-team
    max_rows: 1000
clients:                                   # token or basic-auth user → allowed views; secrets in a Secret
  payments-geneos: [payments-prod]
  noc-geneos:      [platform-noc, payments-prod]
```

### Read (for Geneos REST Extractor samplers)
| Endpoint | Rows | Typical dataview |
|---|---|---|
| `GET /v1/views/{view}/alerts?state=active` | the view's current state, one row per alert key | **"Active alerts"**: the main dataview for each team |
| `GET /v1/views/{view}/alerts?state=all&since=1h` | the view's current state including cleared | "Recently cleared" |
| `GET /v1/views/{view}/events?since=15m` | the view's raw notification events, newest first | "Recent activity" |
| `GET /v1/views/{view}/summary` | one row per severity or notification, with counts | "Summary" |
| `GET /v1/alerts?…` (ad-hoc filters) | as above, unscoped | admins and the NOC only (a separate role) |
| `GET /v1/events?cursor=…` | cursor-paginated (opaque `(received_at, seq)`), for scripts and tools | not for Geneos (it doesn't paginate) |

**Authorization:** each credential maps to a set of views. A request for a view
outside that set gets `403`, so teams can't see each other's alerts by guessing
a URL. Query parameters can only **narrow** a view, never widen it.

An example row from `/v1/alerts`:
```json
[{"alert_key":"8f3c…","notification":"CPU high","severity":"critical",
  "state":"active","entity":"host=web01,zone=a","metric":"cpu.util",
  "value":"97","threshold":"90","first_seen":"2026-11-26T09:01:12Z",
  "last_seen":"2026-11-26T09:41:12Z","reminders":4,"url":"https://…"}]
```

**Contract rules (from `api-design` stress notes):**
- Always apply a **default and maximum `limit`** (default 200, max 5,000). A
  truncated response says so with a `X-Truncated: true` header and a final
  sentinel row `{"alert_key":"~truncated",…}`, so the dataview shows it.
- **Filters run on the server** (`severity`, `state`, `notification`,
  `entity~=`, `since`). jq can filter too, but filtering on the server keeps
  responses small.
- Keep fields **scalar**. Dimensions are flattened to `k=v,k=v`.
- Version the URI with `/v1`. Changes are additive.
- **Polling-friendly.** Send `ETag` (the view's DB write version) and honour
  `If-None-Match` → `304` for any client that supports it. Serve
  `Cache-Control: max-age=5`. Serve identical polls from the in-process response
  cache (below).
- **Per-client rate limit**, for example 2 req/s sustained with a burst of 20.
  A team that sets its sample interval to 1 s, or points 50 samplers at the
  service, gets `429` instead of degrading everyone else. A rate-limiter failure
  is fail-open, because it is in-process and has no shared store.

### Ops
`GET /healthz` (liveness: process up) · `GET /readyz` (readiness: DB writable
and replication caught up to within N s) · `GET /metrics` (Prometheus) ·
`GET /internal/events?after_seq=N` (peer replication; NetworkPolicy keeps it
internal).

## 4. High-level design

See [itrs-alert-buffer-diagram.html](itrs-alert-buffer-diagram.html).

```
ITRS Analytics ──HTTPS POST /webhooks/itrs[/{team}]──▶ Route (TLS) ──▶ either pod (round-robin)
                                                              │                    │
                                                   ┌──────────▼───┐   pull     ┌───▼──────────┐
                                                   │ alert-buffer-0│◀─────────▶│ alert-buffer-1│
                                                   │ SQLite (WAL)  │ /internal │ SQLite (WAL)  │
                                                   │ PVC-0 (RWO)   │  events   │ PVC-1 (RWO)   │
                                                   └──────────▲───┘            └───▲──────────┘
Team A / B / … Netprobes (REST Extractor, every 30 s) ──HTTPS GET /views/{view}──▶ read Route
                                       (balance=source: each Netprobe is pinned to one pod) ─┘
```

There are **two Routes on the same Service**. The webhook Route uses
round-robin, because ingest doesn't care which pod it lands on. The read Route
uses **source-IP affinity** (`haproxy.router.openshift.io/balance: source`), so
each team's Netprobe keeps reading the same pod. Within that pod the state only
moves forward, so a cleared alert can't reappear because the next sample hit the
lagging replica. Affinity only changes on failover, and then by at most the ~1 s
replication lag.

| Component | Earns its place because |
|---|---|
| **Route + Service** | TLS termination and one stable URL for ITRS and for Geneos. Round-robin across pods, so a dead pod stops receiving traffic within seconds (readiness). |
| **StatefulSet, 2 replicas, anti-affinity** | Webhook redelivery isn't guaranteed, so ingest must stay up through pod or node loss. |
| **One RWO PVC per pod** (`volumeClaimTemplates`) | The durability requirement. RWO block storage is the common default and safe for SQLite. Each pod owns its data. |
| **SQLite (WAL) per pod** | 300 MB, about 85 writes/s at peak, a handful of queries. One embedded file with no extra service to run. |
| **Peer pull replication** | A webhook lands on one pod only. Each pod pulls the other's new events every 1 s, so both converge to the full set. |
| **View registry (ConfigMap) + client→view authz (Secret)** | Many teams, each scoped to its own alerts, onboarded through config. |
| **Per-view response cache + per-client rate limit** | Absorbs synchronised 30 s polling bursts and isolates a noisy team. |
| **In-process retention ticker** | Deletes events older than 24 h every minute. No CronJob needed (`task-scheduling`: same process, idempotent). |

### Request flows
1. **Ingest.** Authenticate, validate, normalise, compute `alert_key` and
   `event_id`, then enqueue to the writer. The **group-commit** writer runs one
   transaction per batch (≤ 20 ms or 500 rows) and
   `INSERT OR IGNORE` events (dedup by `event_id`). It upserts the current state,
   fsyncs, and the HTTP handler then returns 200.
2. **Replication.** Every 1 s, pod A calls
   `GET http://alert-buffer-B.alert-buffer-hl:8080/internal/events?after_seq=<cursor_B>&limit=1000`.
   It applies the rows through the same writer (dedup by `event_id`) and stores
   `cursor_B` in the same transaction. Event rows carry the **origin
   `received_at`**, so retention expires them at the same instant on both pods.
3. **Read.** Authenticate the client and check the view is in its allowed set,
   then apply the rate limit. Look up the cache key
   `(view, normalised query params, db_version)`. On a hit, return the cached
   bytes. On a miss, a single-flight call (one query per key even if 100 polls
   arrive together) runs the view's SQL against local SQLite, flattens it, caps it
   at `max_rows`, and caches the result. `db_version` increments on every commit
   batch, so a cached response is never staler than the last write. Most polls
   in a 30 s window are cache hits, because alerts change less often than teams
   poll.

## 5. Data model (`data-storage`)

**Store:** SQLite 3 in WAL mode, `synchronous=FULL` (per-batch fsync is cheap
with group commit), `busy_timeout=5000`. There is a single writer goroutine or
thread and many readers.

```sql
-- every notification received or replicated (24 h)
CREATE TABLE events (
  seq          INTEGER PRIMARY KEY AUTOINCREMENT,  -- local, used as the replication cursor
  event_id     TEXT NOT NULL UNIQUE,               -- dedup key (see below)
  alert_key    TEXT NOT NULL,
  type         TEXT NOT NULL CHECK (type IN ('TRIGGERED','REMINDER','CLEARED')),
  severity     TEXT,
  event_time   TEXT NOT NULL,      -- ${dateTime}, UTC, 1 s resolution
  received_at  INTEGER NOT NULL,   -- origin pod's clock, epoch ms; used for retention
  origin_pod   TEXT NOT NULL,
  team         TEXT NOT NULL DEFAULT 'unassigned',  -- from URL path or template field
  notification TEXT, entity TEXT, metric TEXT, value TEXT, threshold TEXT, url TEXT,
  payload      TEXT NOT NULL        -- raw JSON as received
);
CREATE INDEX ev_received ON events(received_at);
CREATE INDEX ev_alert    ON events(alert_key, event_time);

-- derived current state, one row per alert (rebuildable from events)
CREATE TABLE alerts (
  alert_key    TEXT PRIMARY KEY,
  state        TEXT NOT NULL,      -- active | cleared
  team         TEXT NOT NULL,
  dims         TEXT,               -- flattened k=v pairs, matched by view filters
  severity     TEXT, notification TEXT, entity TEXT, metric TEXT,
  value TEXT, threshold TEXT, url TEXT,
  first_seen   TEXT, last_seen TEXT, last_event_id TEXT, reminders INTEGER DEFAULT 0
);
CREATE INDEX al_state ON alerts(state, severity, last_seen);
CREATE INDEX al_team  ON alerts(team, state, severity);   -- main per-view access path
CREATE INDEX ev_team  ON events(team, received_at);

CREATE TABLE peer_cursor (peer TEXT PRIMARY KEY, after_seq INTEGER NOT NULL);
```

**Keys (there is no ID from ITRS, so we derive them):**
- `alert_key = sha256(notification_name ‖ canonical_json(dimensions or group))`.
  This identifies "this rule on this entity or group" across TRIGGERED, REMINDER
  and CLEARED.
- `event_id = sha256(alert_key ‖ type ‖ dateTime ‖ severity)`. The same
  notification delivered twice, or replicated back, collapses to one row. Two
  genuinely different notifications in the same second with identical content
  also collapse, which is harmless.
- `team` is **not** part of `alert_key`. If the same rule and entity is delivered
  to two team targets, it stays one alert, tagged with the most recent team. If
  alerts really need to be multi-owner, use views (filters can overlap) rather
  than duplicating rows.

**Query plan for a view:** `team IN (…)` and `state` and `severity` use
`al_team`. Dimension and prefix filters are applied to that small result set.
With ≤ 50k alert rows in total, even an unindexed dimension filter is about
10 ms.

**Current-state rule.** This rule is deterministic and order-independent, so the
two pods converge whichever order events arrive in. For each `alert_key`, the
event with the greatest `(event_time, type_rank, event_id)` wins, with
`type_rank` CLEARED > REMINDER > TRIGGERED for ties. `state` is `cleared` if the
winner is CLEARED, otherwise `active`. Older events never overwrite newer ones,
so an out-of-order replication is a no-op.

**Retention.** Every 60 s, run
`DELETE FROM events WHERE received_at < now-24h` in batches of 5k. Then delete
`alerts` rows that are cleared and older than 24 h. Active alerts are **kept
while active**, even if the TRIGGERED event is older than 24 h; the REMINDER
messages keep refreshing them. The optional `auto_vacuum=INCREMENTAL` keeps the
file from growing without limit.

## 6. Key decisions & trade-offs

| Decision | Solves | Worsens | Change it when |
|---|---|---|---|
| **SQLite per pod on a RWO PVC** | Durable, zero-ops, queries in ms at 300 MB, safe on block storage | Each pod has its own copy, so we have to replicate it ourselves. No ad-hoc access from outside the pod. | More than ~2k writes/s sustained, more than 3 replicas, or other services need to query the data → managed Postgres (CrunchyData/CloudNativePG) with stateless pods |
| **2 replicas, both ingesting, peer pull replication** | Ingest survives pod and node loss, which matters because webhook retry is undocumented. No leader election. Merge is commutative. | A few seconds of replication lag, so a Geneos sample may differ slightly by pod. About 150 lines of replication code. | One pod with roughly 1–5 min of gaps during reschedule is acceptable → use a single replica (below) and delete the replication code |
| **Group commit** | Takes the write ceiling from ~100–500/s (fsync-bound on network PVs) to thousands per second. Covers storms. | Up to 20 ms added ingest latency. A batch failure fails every request in it (each gets a 5xx). | Never at these volumes. It's cheap insurance. |
| **Derived `alert_key` / `event_id` (content hash)** | Dedup and an alert lifecycle without an ITRS ID | Depends on the template staying stable. Changing the notification name or dimensions creates a new key. | ITRS adds an ID placeholder → use it as `event_id` |
| **Serve current state and filtered views, capped at `limit`** | Fits the extractor's 200-row default and flat-JSON contract. Keeps responses small. | Raw 24 h history isn't shown in Geneos except through the capped `/events` view. | Users need full history browsing → point them at ITRS Analytics, or add a UI |
| **Raw payload stored next to the parsed columns** | Template changes and debugging don't lose data. Old rows can be re-parsed. | About 2× storage, which is trivial here | Storage pressure → drop the raw payload after parsing |
| **Named server-side views + per-client authz** (rather than letting each team write its own query string) | Teams see only their alerts. Onboarding is a ConfigMap change. Internals can evolve without breaking samplers. Query cost is bounded. | A central config to own, so onboarding goes through a PR or ticket. Less flexibility per team. | Teams need ad-hoc exploration → give them a narrowing `?filter=`, still bounded by the view |
| **Source-IP affinity on the read Route** | Monotonic state per Netprobe, with no flicker of cleared or reopened alerts that re-fire Geneos actions | Uneven read load if a few Netprobes dominate, which doesn't matter at ≤ 40 QPS. Netprobes behind one NAT IP all land on one pod. | NAT collapses everyone onto one pod, or more than 2 replicas → have reads wait for the replica to catch up (`?min_version=`) or use a shared DB |
| **Per-view response cache (versioned) + single-flight** | Synchronised polling bursts collapse to one query per view per write. Hot-standby gateways double-polling cost nothing. | A little memory (one cached body per view, ≤ 150 KB each), and invalidation logic tied to `db_version` | Views become per-request unique (ad-hoc filters), which defeats the cache → index harder instead |
| **Per-client rate limit, in-process** | One misconfigured team can't starve the others (isolation NFR) | A legitimate burst, such as a team adding many dataviews, can get `429` until the limit is raised. The limit is per pod, not global. | Teams need guaranteed quotas → a per-client limit in the view config (already supported) |
| **No message broker or cache** | Fewer moving parts. The numbers don't justify either. | No replay to other consumers | A second consumer needs the alert stream → add a Kafka/AMQ Streams topic fed by the receiver |

**Rejected options:**
- **RWX PVC (CephFS/NFS) with shared SQLite.** SQLite file locking over network
  filesystems is unreliable, with a real risk of corruption.
- **Single replica (Deployment, `Recreate`).** This is the simplest valid
  option, and fine if gaps are acceptable. But a node failure can hold a RWO
  volume for about 6 min or more (attach/detach timeouts), and webhooks
  delivered in that window may be lost.
- **ITRS sending to two targets (one Route per pod).** This also works, with no
  replication code. It would be worth it if the ITRS team prefers it. But it
  doubles the ITRS configuration and still needs a catch-up path after a pod is
  down, so pull replication is needed anyway.
- **External Redis or Postgres now.** It moves the stateful problem into
  another component that also needs HA, for a 300 MB dataset.

**Breaking point:** about 3 or more replicas (pairwise pull becomes N²), or
sustained writes in the thousands per second. Postgres is the next step in both
cases.

## 7. Failure modes & degradation (`resilience-failure`)

| Failure | What happens | What Geneos and ITRS see |
|---|---|---|
| **Pod crash or restart** | The Service stops routing to it once readiness fails (≤ 10 s). The other pod takes all ingest. On restart, SQLite recovers its WAL and the pod pulls missed events from its peer before it reports ready. | Nothing for ingest. Reads hit the healthy pod. |
| **Node loss (RWO volume stuck)** | The StatefulSet pod can't reschedule until the volume detaches, which can take ≥ 6 min or need manual action. The surviving pod serves everything. | Nothing, as long as one pod is up. Alert on `replicas_ready < 2`. |
| **Both pods down** | Ingest fails. ITRS records FAILED deliveries **[doc]** and may not retry. | Data gap. Mitigations: PodDisruptionBudget `minAvailable: 1`, anti-affinity across nodes or zones, and an alert on the ITRS "Notifications Failed" metric. |
| **PVC corruption or loss on one pod** | Delete the PVC, and the pod starts empty and pulls the full 24 h from its peer (about 200 MB at 50k, under a minute). | None. |
| **Duplicate delivery or replication loop** | `event_id` UNIQUE with `INSERT OR IGNORE`, so it is a no-op. | None. |
| **Out-of-order events** | The current-state rule uses `(event_time, type_rank)`, so a late TRIGGERED never reopens an alert that was cleared later. | None. |
| **Alert storm (thousands per minute)** | Group commit absorbs it. A bounded write queue (e.g. 10k) returns `503 Retry-After` beyond that, so memory never grows without bound. | At most a few hundred ms of latency. |
| **Disk full** | Retention plus a 2 Gi PVC gives about 6× headroom. Alert at 70 %. If full, writes fail with 5xx and readiness fails, so ingest moves to the peer. | Ingest continues on the peer. |
| **Peer unreachable** | Replication retries with backoff and jitter. Each pod keeps serving its own events. `/readyz` only fails on lag if the peer is reachable but we're behind, so a partition doesn't take both pods out. | Some alerts may show on only one pod until the partition heals. |
| **Clock skew between pods** | Retention uses the origin `received_at`, and state uses the ITRS `dateTime`. Skew only shifts expiry by the skew. | Negligible (NTP on nodes). |
| **Template misconfigured (bad JSON or missing type)** | 400 is returned and the body is stored in `rejects` (also capped at 24 h). A metric counts rejects. | Visible immediately in the ITRS logs (FAILED) and in our metrics. |
| **Geneos polling a lagging pod** | Source affinity pins each Netprobe to one pod, so a sampler never goes back in time. After a failover the new pod is at most ~1 s behind. | At worst, one sample shows an alert ~1 s late. No flicker. |
| **Synchronised polling burst** (gateway restart, all samplers aligned) | Single-flight plus the versioned cache answer it with about one query per view. | Nothing. |
| **Noisy or misconfigured team** (1 s interval, 50 dataviews, unfiltered admin query in a loop) | The per-client rate limit returns `429`, and other teams are unaffected. A `client` label on the metrics shows who it is. | That team's dataview shows no data or errors until they fix it. |
| **Views ConfigMap bad or invalid** | It is validated on reload. An invalid config is rejected, the last good config keeps serving, and a metric and log flag the rejection. | Nothing. The new team's onboarding waits for a fix. |
| **Credential leak for one team** | Rotate that team's secret only. The blast radius is that team's views. | Nothing for the other teams. |

**Timeouts.** Peer calls 2 s. HTTP server read and write 10 s. SQLite
`busy_timeout` 5 s. Shutdown: on SIGTERM, fail readiness first, drain for 10 s,
flush the batch, close the DB. `terminationGracePeriodSeconds: 30`.

## 8. Scale evolution (`scaling-evolution`)

- **Current bottleneck:** none on throughput. The operational limit is RWO
  volume reattach time on node failure, and that is why there are 2 replicas.
- **10× (500k/day, ~1k/s storms):** still the same design. Watch commit latency
  and the PVC size (~3 GB). Raise the PVC to 10 Gi.
- **100× (5M/day) or retention → 30 days:** about 150 GB+, with the working set
  no longer in RAM and replication catch-up taking minutes. Move to **Postgres**
  (an operator-managed HA cluster) with stateless receiver pods (any number of
  replicas), and partition `events` by day so retention becomes `DROP PARTITION`.
- **Many more teams (≥ 1k samplers polling per second sustained):** still
  cheap per request, but scale out the read path with more pods. That forces
  the move to a shared store (Postgres) because pairwise replication doesn't
  scale past ~3 pods. Reads then become stateless and the affinity trick isn't
  needed: read from the leader, or check the replica's version.
- **Many consumers of the alert stream:** put a topic (AMQ Streams/Kafka) after
  ingest and keep this service as one consumer.
- **Signals to evolve:** p99 commit latency > 50 ms, replication lag > 30 s
  sustained, DB file > 50 % of the PVC, or rebuild-from-peer time > 5 min.

## 9. Observability (`observability`)

- **RED, ingest:** `webhook_requests_total{code}`, `webhook_latency_seconds`,
  `webhook_rejects_total{reason}`, `webhook_duplicates_total`.
- **Writer:** `commit_batch_size`, `commit_latency_seconds`, `write_queue_depth`.
- **Replication:** `replication_lag_seconds{peer}`,
  `replication_seq_gap{peer}`, `replication_errors_total`.
- **State:** `events_rows`, `alerts_active{severity}`, `db_bytes`, `pvc_used_ratio`.
- **Reads, per tenant:** `read_requests_total{client,view,code}`,
  `read_latency_seconds{view}`, `read_cache_hit_ratio`,
  `rate_limited_total{client}`, `alerts_active_by_team{team}`. The `client`,
  `view` and `team` labels are bounded by config (tens to hundreds), so
  cardinality is safe. Never label by IP or raw query string.
- **Per-team staleness:** `view_last_polled_seconds{view}`. A team whose sampler
  silently stopped polling is visible, and that dashboard is useful to the teams
  themselves.
- **Alerts (PrometheusRule):**
  - ready replicas < 2 for 5 min
  - replication lag > 60 s
  - PVC > 70 %
  - 5xx rate > 1 %
  - **no webhook received for N min** (dead-man's switch; pair it with an ITRS
    heartbeat notification if one is available)
  - ITRS-side "Notifications Failed" > 0
- **Logs:** structured JSON to stdout, collected by OpenShift cluster logging.
  Log `event_id` and `alert_key`, never credentials.

## 10. Security & OpenShift specifics

- **Route:** `reencrypt` (or `edge` if in-cluster plaintext is acceptable) with a
  certificate the org trusts. The REST Extractor **doesn't verify TLS by default**
  **[doc]**. Enable verification with Certificate auth and a TrustStore where
  policy requires it.
- **Ingest auth:** basic auth. Store the credentials in a `Secret`, mounted as
  files and compared in constant time. Allow-list the ITRS egress IPs on the Route
  (`haproxy.router.openshift.io/ip_whitelist`) where possible.
- **Read auth:** **one credential per team (client)**, either a Bearer token
  (needs Netprobe ≥ 7.12.2 **[doc]**) or basic auth for older Netprobes. Teams
  keep it in the Geneos `var`/`stdAES` password fields. Store the credentials
  hashed in a Secret, hot-reloaded. Each credential maps to its allowed views
  (§3), so a leaked credential exposes only that team's alerts.
- **Runs under the `restricted-v2` SCC.** It runs as non-root with an
  arbitrary UID. OpenShift sets `fsGroup` for the PVC. The image root filesystem
  is read-only, and the only writable path is `/data`.
- **NetworkPolicy:** `/internal/*` is only reachable from pods labelled
  `app=alert-buffer`. Ingress on 8080 is allowed only from the router namespace
  and monitoring.
- **Resources:** about 100m CPU and 256 Mi memory request, 512 Mi limit (the
  SQLite page cache plus the 200 MB dataset).

## 11. Geneos REST Extractor configuration (sketch)

This is a template each team copies. Only `{view}` and the credential change.
Sample interval: **30 s**.

| Dataview | Url | Query | Row limit | Columns (first = row key) |
|---|---|---|---|---|
| Active alerts | `https://alert-buffer-read.apps…/v1/views/{view}/alerts?state=active` | `.` | 500 | `alert_key, notification, severity, entity, metric, value, threshold, first_seen, last_seen, reminders` |
| Summary | `…/v1/views/{view}/summary` | `.` | 50 | `key, critical, warning, total_24h` |
| Recent events | `…/v1/views/{view}/events?since=15m` | `.` | 200 | `event_id, type, notification, severity, entity, event_time` |

**Team onboarding runbook:**
1. Add the view and client to the ConfigMap, and the credential to the Secret.
2. Either point the team's ITRS notifications at `/v1/webhooks/itrs/{team}`, or
   confirm their entities carry the `team` attribute.
3. The team adds the three samplers above.
4. Check `view_last_polled_seconds{view}` to confirm they're polling.

Add Geneos rules on the `severity` cell to colour the rows. Define columns
explicitly so that template changes don't reshape the dataview **[doc: undefined
fields are hidden once columns are defined]**.

## 12. Open questions

1. **Does ITRS Analytics retry failed webhooks?** This isn't documented. If it
   retries with backoff, a single replica (§6) becomes much more attractive.
2. **Can a template's `type` be fixed per trigger message?** The docs imply one
   message per enabled trigger. If not, send separate notifications per trigger,
   or infer the type from `${severity}` (OK/none → CLEARED).
3. **Burst profile:** what is the largest real storm? It confirms the 5k/min
   assumption.
4. **Grouped or entity notifications, or both?** This decides the default
   `alert_key` inputs.
5. **How many teams and gateways?** The sample interval is now known (30 s).
   The team count gives the read QPS (30 teams ≈ 6 QPS, 200 ≈ 40 QPS), and both
   are comfortable.
6. **How is an alert's team known?** Is there an owning-team attribute on ITRS
   entities, or should it be one webhook target per team (URL path)? Can one
   alert legitimately belong to several teams?
7. **Do Netprobes reach the Route through a shared NAT/egress IP?** If so,
   source affinity pins every team to one pod (it still works, just unbalanced),
   and a version-wait read may be preferable.
8. **Must teams be prevented from seeing each other's alerts** (security), or
   is scoping just convenience? This decides whether the per-client authz is
   strict `403` or an advisory default view.
9. **Storage class:** RWO block (Ceph RBD, vSphere, EBS)? Confirm, and check its
   detach behaviour on node failure.
10. **Implementation language:** Go (static binary, about 20 MB image, low memory)
   is suggested. Python with FastAPI and `sqlite3` is fine at this scale if the
   team prefers it.

---

## Score & diagnose (`system-design` quality bar, 0–5)

| Dimension | Score | To reach 5 |
|---|---|---|
| Requirements | 4 | Confirm the open questions on retry behaviour and burst size |
| Numbers | 4 | Measure real payload size and fsync latency on the target storage class |
| Building blocks | 5 | |
| Trade-offs | 5 | |
| Failure | 4 | Test node-loss RWO detach time on the actual cluster. Chaos-test both-pods-down. |
| Interfaces | 5 | |
| Multi-tenancy | 4 | Confirm the team-attribution source and whether isolation is a security requirement |
| Collaboration | 4 | Review the template and dataview columns with the ITRS and Geneos owners |

**Second weakest point:** team attribution. If ITRS entities don't carry a
reliable owning-team attribute, routing by URL path per team works but means
more ITRS targets to administer.

**Weakest point:** the unknown ITRS webhook retry semantics. The availability
design (2 replicas plus replication) exists because of that unknown. If ITRS
retries reliably, drop to 1 replica and delete the replication code.

**Coverage sweep:**
- `blob-store`: n/a, since payloads are KB.
- `sequencer`: a local `seq` plus content-hash IDs.
- `dns`: cluster DNS through the headless service for peers.
- `distributed-search`: deferred; SQL filters are enough.
- `distributed-logging`: cluster logging on stdout.
- `task-scheduling`: an in-process retention ticker.
- `caching`: not needed, because the data is in the SQLite page cache.
- `sharded-counters`: n/a.
- `messaging-streaming`: deferred (§8).

### Validation
- [x] Every row in §6 has a non-empty "Worsens" and a breaking point.
- [x] §2 estimates carry units and assumptions.
- [x] §7 names a degradation path for each critical dependency.
- [x] Each component in §4 ties to a requirement or number.
- [x] The coverage sweep ran.
