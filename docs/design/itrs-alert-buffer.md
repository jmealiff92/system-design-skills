# Design: ITRS Alert Buffer (webhook receiver → REST dashboard feed for Geneos)

A small service on OpenShift that **receives ITRS Analytics webhook
notifications**, keeps the **last 24 h** of them durably on a PVC, and **serves
them back over REST**. It returns the flat JSON the **Geneos REST Extractor**
expects, so each application team gets dashboard content for its own
**`APP_ID`**. In Phase 1 the team names its APP_ID in the query, with no tenant
config. Enforced isolation is Phase 2 (§12).

It was produced with this repo's skills, following the `system-design`
reasoning loop:
`requirements-scoping` → `back-of-the-envelope` → `api-design` →
`data-storage` / `consistency-coordination` → `resilience-failure` →
`observability` → `scaling-evolution`. The diagram uses `architecture-diagram`
([itrs-alert-buffer-diagram.html](itrs-alert-buffer-diagram.html)). There is a
deployment sketch in [itrs-alert-buffer-openshift.yaml](itrs-alert-buffer-openshift.yaml).

Sources:
- ITRS Analytics Notifications 3.13 user guide and its Webhook integration page
- ITRS Analytics Dynamic Thresholds user guide and API
- Geneos 7.12: REST Extractor, "Connect Geneos to ITRS Analytics", "Configure
  Geneos data for ITRS Analytics", Managed Entities

Facts taken from these are marked **[doc]**. Assumptions are marked
**[assume]**. Anything still to be checked on a live system is marked
**[verify]**.

---

## 1. Problem & scope

**One sentence:** turn ITRS Analytics' push-style notifications into a
pull-style, per-application, 24 h alert view that each team's Geneos gateways
sample over REST.

### Functional (core)
1. **Ingest.** Accept an ITRS Analytics webhook (`POST`/`PUT`, JSON) for
   **TRIGGERED**, **REMINDER** and **CLEARED** notifications. Store it durably
   before acknowledging. Reminders act as a **lease renewal** (§5), not as
   content.
2. **Keep 24 h.** Store the notification events for 24 h, plus a derived
   **current state per alert**. Expire anything older.
3. **Serve REST views.** Provide active alerts, recent events and a summary in
   a shape the REST Extractor can map to dataviews.
4. **Per-application views (Phase 1).** Alerts are tagged with **`APP_ID`**,
   a mandated Geneos managed-entity attribute, taken **from the payload only**.
   Every read **must** name its APP_ID(s) (`?app_id=`). This is filtering, not
   enforced isolation. There is **no tenant config to maintain**: no client
   list and no mapping table. Enforced isolation is Phase 2 (§12).
5. **Survive pod loss.** No stored history is lost when a pod dies (PVC), and
   ingest keeps working while one pod is down (replicas).

### Non-functional
| Constraint | Target | Why |
|---|---|---|
| Ingest volume | 50k notifications / 24 h (also check 10k) | given |
| Burst | ≤ 5k in 1 min (alert storm) **[assume]** | storms, not the average, size the write path |
| Ingest latency | p99 < 200 ms to the 2xx | the sender's retry behaviour is undocumented, so answer fast |
| Read pattern | Many teams' gateways, several dataviews each, **sampled every 30 s** (given) | regular polling, possibly synchronised |
| Read latency | p99 < 1 s, ≪ 60 s extractor timeout **[doc: default 60 s]** | |
| Availability (ingest) | **No alert loss on a single pod or node failure, or on a release** (given: these are production alerts) | **no documented webhook retry**, so a missed delivery may be lost |
| Durability | No acknowledged notification is lost on a pod restart | the PVC requirement |
| Lifespan | **Temporary workflow, 3–6 months** (given) | optimise for build cost and clean decommissioning, but not at the expense of the availability target above |
| Consistency | Eventual between replicas (≈ 1 s), **monotonic per client** | a 30 s dashboard can be 1 s stale, but a cleared alert must not reappear |
| Isolation | **Phase 1:** reads are scoped by a mandatory `app_id`, with one shared read credential. **Phase 2:** enforced per tenant. One tenant's misconfigured sampler doesn't degrade the others. | zero tenant config for now; isolation later |
| Security | Ingest stays **in-namespace** (ITRS Analytics runs in the same namespace, given), with basic auth **[doc: webhook supports basic only]**. Reads use TLS at the Route and a per-tenant Bearer or Basic credential **[doc]**. | |

### Out of scope
- Notification routing, escalation and paging. ITRS and Geneos already do this.
- History beyond 24 h, analytics and search. ITRS Analytics itself covers these.
- Multi-cluster or multi-region active-active.
- A UI. Geneos is the dashboard.

### Decisions taken in review
- **Reminders on, at a long interval (1 h), used as a lease.** An alert stays
  on the dashboard only while ITRS keeps renewing it. A lost CLEARED therefore
  expires on its own, and a lost TRIGGERED is recreated by the next reminder.
  This replaced an earlier "reminders off + stale state" design: users have
  nothing stale to interpret, and there is no clean-up policy to run.
- **Two replicas, even though it's temporary.** These are production alerts,
  so a release or node failure must not drop any. With no documented webhook
  retry, a second pod that is already receiving is the only thing that
  guarantees this. The lease is the backstop for the rare double failure.
- **Temporary (3–6 months), so everything else is cut back.** No features
  beyond the dashboard feed. Simple ops. Decommissioning means deleting the
  namespace objects and the ITRS notifications (§11).
- **Tenant = `APP_ID`, not gateway.** The docs show Geneos managed-entity
  attributes are published to ITRS Analytics. A gateway attribute isn't
  documented. One app can span gateways, and one gateway can host several apps.
- **Phase 1 has no tenant config.** Users must query with `?app_id=`. There's
  one shared read credential, and APP_ID comes from the payload only (no
  lookup map). Classifications are out of scope for now.
- **All alerts carrying `APP_ID` go through the buffer.** This is one ITRS
  notification per signal source, so onboarding a team is a Geneos config
  change with nothing to set up in ITRS.

### Load-bearing facts from the docs
- **Webhook payload.** It is a template **we author** **[doc]**.
  Placeholders include `${notification.name}`, `${severity}`, `${dateTime}`
  (UTC), `${entity}`, `${dimensions}`, `${entity.dimension[x]}`,
  `${entity.attribute[x]}` (with `.orElse[default]`), `${metric.name}`,
  `${metric.value}` and `${metric.threshold}`. A message is configured **per
  enabled trigger** **[doc]**, so each one can carry a fixed `"type"`.
- **No alert or notification ID** is available as a placeholder **[doc]**,
  so keys are derived (§5).
- **No retry, batching or dedup is documented** for webhook delivery. The
  sender logs FAILED **[doc]**.
- **Cleared notifications are not filtered by signal source** **[doc]**, so
  expect CLEARED messages for alerts we never saw trigger.
- **Geneos to ITRS Analytics:**
  - Entity dimensions are `probe`, `managedEntity`, `sampler`, `type`,
    `dataview` and `row`. There is **no gateway** **[doc]**.
  - **Managed-entity attributes** set in the Gateway Setup Editor are sent as
    `ENTITY_ATTRIBUTE`s on the corresponding ITRS Analytics entities
    **[doc]**.
  - Attributes are inherited from the containing managed-entity group
    **[doc]**.
  - The docs show attributes **only on managed-entity-level entities**, not on
    sampler, dataview or row entities **[doc, by example]**.
- **REST Extractor:**
  - expects a **top-level array of flat objects**;
  - the **first column is the row key**;
  - nested JSON collapses into one cell;
  - the **default row limit is 200** (a gateway override exists);
  - the query language is **jq**, GET is the default, and the timeout is 60 s;
  - it **does not verify TLS by default** **[doc]**.

## 2. Scale estimates (`back-of-the-envelope`, `scripts/botec.py`)

Volume is roughly **2 events per alert episode** (TRIGGERED and CLEARED),
plus re-triggers on severity changes, plus **one REMINDER per active alert per
hour**.

| Active alerts at any time | Reminder events / day (1 h interval) |
|---|---|
| 500 | 12k |
| 2,000 | 48k |
| 5,000 | 120k (raise the interval to 2 h → 60k, or size for it; still < 2/s) |

The sizing below uses 50k/day in total. Even 150k/day is about 2/s on average
and doesn't change the design. Reminders are spread out over time, so they
don't add to storms.

| | 50k / day | 10k / day |
|---|---|---|
| Average ingest | 0.6 /s | 0.1 /s |
| Peak, 100× factor | ~60 /s | ~12 /s |
| Storm (5k/min) | ~85 /s | ~85 /s (storms don't scale with the daily total) |
| Payload at 4 KB | 200 MB / 24 h | 40 MB / 24 h |
| With indexes and current state (~1.5×) | ~300 MB | ~60 MB |
| Read load: 30 gateway pairs × 2 × 3 dataviews ÷ 30 s | **~6 QPS** | same |
| Read load: 200 gateway pairs | **~40 QPS** | same |
| Synchronised burst (every sampler fires at once) | ~1.2k req in ~1 s | same |
| Response per tenant | tens of rows, capped (≤ 500 × 300 B ≈ 150 KB) | same |

**What the numbers force:**
- **Nothing on throughput.** One SQLite or Postgres node handles about 1k
  writes/s, roughly 15× the storm rate. No sharding, broker or external cache
  is needed.
- **Everything fits in RAM**, at ≤ 300 MB.
- **fsync is the real write ceiling.** On network block PVs (Ceph RBD, EBS) each
  fsync takes about 2–10 ms, which allows roughly 100–500 commits/s.
  **Group commit** (one transaction per ≤ 20 ms batch) takes that to thousands.
- **The read side shapes the API.** A 200-row dataview can't show 10k or 50k
  rows, so the service serves **deduplicated current state, scoped per tenant**.
- **Synchronised polling is the read risk, not average QPS.** A **per-scope
  response cache keyed on the DB write version** turns a burst into about one
  query per scope.

### Does 10k vs 50k change the design?
**No.** Both are about 1/1000th of one node's capacity and fit in memory.
- At 10k, an in-memory map with an append-only file would also work. SQLite
  covers both with less custom code.
- The PVC can be 1 Gi at 10k and 2 Gi at 50k.
- The dataview limit and the read load don't depend on alert volume. Read load
  scales with **tenants × dataviews ÷ 30 s**.

The numbers that *would* change the design are in §8.

## 3. API (`api-design`)

Ingest is in-namespace HTTP through the Service. Reads are HTTPS through an
OpenShift Route. Every list endpoint returns a **top-level JSON array of flat
objects, with a unique key first**, so the jq query is `.`.

### Ingest
```
POST http://alert-buffer.<ns>.svc:8080/v1/webhooks/itrs      (PUT accepted)
Authorization: Basic …          # ITRS webhook supports basic only [doc]

→ 200 {"accepted":true,"event_id":"…","duplicate":false}   # only after durable commit
→ 400 invalid JSON or missing fields (body kept in a 24 h rejects table)
→ 401 bad credentials
→ 503 + Retry-After   only if the bounded write queue is full (backpressure)
```

**ITRS payload template.** There is one per enabled trigger, and only `type`
differs:
```json
{
  "type": "TRIGGERED",
  "notification": "${notification.name}",
  "app_id": "${entity.attribute[APP_ID].orElse[]}",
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
`${metric.value}` and `${metric.threshold}` may be empty, for example on some
Dynamic Thresholds signals **[verify]**. They are stored as strings, so empty
values are harmless.

### Read (Geneos REST Extractor)
| Endpoint | Rows | Dataview |
|---|---|---|
| `GET /v1/alerts?app_id=PAY01` (default `state=active`) | current state for the named APP_ID(s), one row per alert | **"Active alerts"** |
| `GET /v1/alerts?app_id=PAY01&state=all&since=1h` | the same, including cleared | "Recently cleared" |
| `GET /v1/events?app_id=PAY01&since=15m` | raw notification events, newest first | "Recent activity" |
| `GET /v1/summary?app_id=PAY01` | counts per severity, notification or state | "Summary" |
| `app_id=PAY01,PAY02` | several APP_IDs in one dataview | optional |
| `&severity=`, `&notification=`, `&managed_entity=` | narrowing filters | optional |
| Admin credential: `app_id=*`, `app_id=_unattributed` | everything, or alerts with no APP_ID | NOC and support |
| `GET /v1/events?cursor=…` | cursor-paginated, for tools | not for Geneos |

Example row:
```json
[{"alert_key":"8f3c…","app_id":"PAY01","notification":"Geneos - severity",
  "severity":"critical","state":"active","managed_entity":"pay-web01",
  "entity":"probe=pay-np1,managedEntity=pay-web01,sampler=CPU,…",
  "metric":"cpu.util","value":"97","threshold":"90",
  "first_seen":"2026-11-26T09:01:12Z","last_seen":"2026-11-26T09:01:12Z",
  "age_min":40}]
```

**Contract rules:**
- **`app_id` is mandatory (Phase 1).** A read without it returns `400 app_id
  required`, so nobody can accidentally poll the whole estate into a dataview.
  Values are exact matches (case-sensitive), with up to 20 per request. `*` and
  `_unattributed` are accepted only with the **admin credential**, otherwise
  `403`.
- **Credentials (Phase 1):** one shared read credential for all teams and one
  admin credential. Both live in the Secret and are set once. There is **no
  per-tenant config**. Any reader can query any APP_ID, so this is scoping for
  convenience, not a security boundary (see §12 for Phase 2).
- **Sampler config.** The sampler definitions are a shared include. Each team
  sets only its APP_ID in the URL, as a Geneos variable.
- **Limits.** The default `limit` is 200 and the maximum is 5,000. A truncated
  response gets an `X-Truncated: true` header and a sentinel row
  `{"alert_key":"~truncated"}`.
- **Scalar fields only.** Dimensions are flattened to `k=v,k=v`.
- **Polling.** Responses carry an `ETag` (the DB write version) and
  support `If-None-Match` → `304`. Responses also set `Cache-Control: max-age=5`.
- **Rate limit per source IP** (Phase 1 has no per-team credential to key on):
  5 req/s with a burst of 50, configurable. It is enforced in-process and fails
  open.
- `/v1` versioning, with additive changes only.

### Ops
- `GET /healthz`: liveness.
- `GET /readyz`: readiness. The DB is writable and caught up with the peer.
- `GET /metrics`: Prometheus metrics.
- `GET /internal/events?after_seq=N`: peer replication. A NetworkPolicy limits
  it to the other replica.

## 4. High-level design

See [itrs-alert-buffer-diagram.html](itrs-alert-buffer-diagram.html).

```
ITRS Analytics (same namespace) ──HTTP POST svc:8080/v1/webhooks/itrs──▶ Service ──▶ either pod
                                                              │                    │
                                                   ┌──────────▼───┐   pull     ┌───▼──────────┐
                                                   │ alert-buffer-0│◀─────────▶│ alert-buffer-1│
                                                   │ SQLite (WAL)  │ /internal │ SQLite (WAL)  │
                                                   │ PVC-0 (RWO)   │  events   │ PVC-1 (RWO)   │
                                                   └──────────▲───┘            └───▲──────────┘
Team gateways' Netprobes (REST Extractor, every 30 s) ──HTTPS GET /v1/alerts──▶ read Route
             (shared credential, ?app_id=…; balance=source: each Netprobe pinned to one pod) ─┘
```

| Component | Earns its place because |
|---|---|
| **Service (in-namespace ingest)** | ITRS Analytics shares the namespace, so there's no ingest Route or external exposure. A not-ready pod drops out within seconds. |
| **Read Route, source-IP affinity** | TLS and one stable URL for external Netprobes. The affinity gives monotonic reads per sampler (no flicker). |
| **StatefulSet, 2 replicas, anti-affinity, PDB** | Webhook redelivery isn't guaranteed, so ingest must survive pod and node loss. |
| **RWO PVC per pod** | The durability requirement. Safe for SQLite. |
| **SQLite (WAL) per pod** | 300 MB, about 85 writes/s at peak, simple queries. Embedded, nothing extra to run. |
| **Peer pull replication (1 s)** | A webhook lands on one pod only, so each pod pulls the other's new events and both converge. |
| **Mandatory `app_id` filter + shared/admin credentials (Secret)** | Per-application dashboard content with zero tenant config (Phase 1). |
| **Versioned response cache + per-IP rate limit** | Absorbs synchronised 30 s polling and isolates a noisy sampler. |
| **In-process sweeper (every 60 s)** | Retention and lease expiry. No CronJob needed. |

### Request flows
1. **Ingest.**
   - Authenticate, validate and normalise the request.
   - Read `app_id` from the payload (§5). Empty means unattributed.
   - Compute `alert_key` and `event_id`, then enqueue to the writer.
   - The **group-commit** writer runs one transaction per batch (≤ 20 ms or
     500 rows). It does an `INSERT OR IGNORE` of the event (dedup), applies
     the state rule, then fsyncs, and only then is 200 returned.
2. **Replication.** Every 1 s, pod A pulls
   `GET http://alert-buffer-B.alert-buffer-hl:8080/internal/events?after_seq=<cursor_B>&limit=1000`.
   It applies the events through the same writer and stores the cursor in the
   same transaction. Events carry the **origin `received_at`**, so retention is
   identical on both pods.
3. **Read.**
   - Authenticate, require and validate `app_id`, then apply the rate limit.
   - The cache key is `(sorted app_ids, normalised params, db_version)`.
   - On a miss, a single-flight call runs one indexed query, flattens and caps
     the result, and caches it.
   - Most 30 s polls are cache hits.

**Ingest connections.** kube-proxy balances per *connection*. If ITRS keeps
connections alive, every webhook may go to one pod, which is fine because
replication copies them. If that pod dies, the reconnect lands on the
survivor.

**Read Route affinity.** `haproxy.router.openshift.io/balance: source` pins each
Netprobe to one pod. Within a pod, state only moves forward, so a cleared alert
can't reappear because the next sample hit a lagging replica. The pinning only
changes on failover, and then by at most the ~1 s replication lag.

## 5. Data model & tenant attribution (`data-storage`)

**Store:** SQLite 3, WAL mode, `synchronous=FULL` (cheap with group commit),
`busy_timeout=5000`, one writer and many readers.

```sql
CREATE TABLE events (                      -- every notification received or replicated (24 h)
  seq          INTEGER PRIMARY KEY AUTOINCREMENT,  -- local; replication cursor
  event_id     TEXT NOT NULL UNIQUE,               -- dedup key
  alert_key    TEXT NOT NULL,
  type         TEXT NOT NULL CHECK (type IN ('TRIGGERED','REMINDER','CLEARED')),
  app_id       TEXT NOT NULL DEFAULT '',           -- from payload; '' = unattributed (admin-only)
  severity     TEXT,
  event_time   TEXT NOT NULL,      -- ${dateTime}, UTC, 1 s resolution
  received_at  INTEGER NOT NULL,   -- origin pod clock, epoch ms; retention
  origin_pod   TEXT NOT NULL,
  probe TEXT, managed_entity TEXT, notification TEXT, entity TEXT,
  metric TEXT, value TEXT, threshold TEXT, url TEXT,
  payload      TEXT NOT NULL       -- raw JSON as received
);
CREATE INDEX ev_received ON events(received_at);
CREATE INDEX ev_alert    ON events(alert_key, event_time);
CREATE INDEX ev_app      ON events(app_id, received_at);

CREATE TABLE alerts (                      -- derived current state; rebuildable from events
  alert_key    TEXT PRIMARY KEY,
  app_id       TEXT NOT NULL,
  state        TEXT NOT NULL,      -- active | cleared
  severity TEXT, notification TEXT, probe TEXT, managed_entity TEXT, entity TEXT,
  dims TEXT, metric TEXT, value TEXT, threshold TEXT, url TEXT,
  first_seen   TEXT, last_seen TEXT, last_event_id TEXT,
  lease_until  INTEGER             -- epoch ms; active alerts expire after this (renewed by TRIGGERED/REMINDER)
);
CREATE INDEX al_app ON alerts(app_id, state, severity);   -- every tenant read

CREATE TABLE peer_cursor   (peer TEXT PRIMARY KEY, after_seq INTEGER NOT NULL);
```

### APP_ID attribution (Phase 1: payload only)
- `app_id` is taken from the payload (`${entity.attribute[APP_ID].orElse[]}`)
  exactly as sent. There is **no lookup table and no config**.
- If it's empty, the alert is stored as **unattributed**. It's only visible
  with the admin credential (`app_id=_unattributed`), and it's counted in
  `alerts_unattributed_total`.
- **The open risk:** the docs show managed-entity attributes only on the
  managed-entity-level entity **[doc, by example]**. If Geneos cell severities
  or Dynamic Thresholds signals fire on row or dataview entities without
  `APP_ID`, those alerts arrive unattributed. The payload capture now running
  answers this **[verify]**. If they do arrive unattributed, the Phase 2
  options are in §12.

### Keys
- `alert_key = sha256(app_id ‖ notification_name ‖ canonical_json(dimensions))`.
  This is one alert per rule and entity within a tenant. Notifications for
  different sources (for example "Geneos - severity" and "DT - cpu") have
  different names, so they stay separate alerts on the same entity.
- `event_id = sha256(alert_key ‖ type ‖ dateTime ‖ severity)`. Duplicate
  deliveries and replication echoes collapse to one row.

### Current-state rule
The rule is deterministic and order-independent, so the replicas converge.
Per `alert_key`, the latest `(event_time, type_rank, event_id)` wins, with
CLEARED > REMINDER > TRIGGERED on ties.
- **TRIGGERED or REMINDER → `active`.** Severity is updated, which covers
  warning → critical escalation, and the lease is renewed:
  `lease_until = event_time + LEASE` (default **2.5 h** = 2.5 × the reminder
  interval). A REMINDER for an unknown key **creates** the alert, so a lost
  TRIGGERED recovers within an hour.
- **CLEARED → `cleared`.** A CLEARED for an unknown key is **ignored** (only
  counted). Clears aren't filtered by source **[doc]**, so these are expected
  and harmless.

### Lease expiry (handles lost CLEARED without a "stale" state)
Every 60 s the sweeper deletes `active` alerts with `lease_until < now`, and
counts them in `alerts_expired_total`.
- **A lost CLEARED:** the reminders stop, the alert disappears within about
  2.5 h, and nothing needs interpreting.
- **A real long-running alert:** ITRS keeps renewing it every hour, so it
  stays visible for as long as it's really firing, even beyond 24 h.
- **Choosing the lease length:** it is ≥ 2 × the reminder interval, so one
  lost reminder doesn't expire a live alert. Shorten both together if 2.5 h of
  zombie is too long.
- **Using `event_time`, not arrival time,** makes expiry identical on both
  replicas.

### Retention
- Every 60 s, run `DELETE FROM events WHERE received_at < now-24h`, in batches.
- Cleared alerts are deleted 24 h after `last_seen`.
- Rejects are deleted after 24 h.
- `auto_vacuum=INCREMENTAL` stops the database file growing without limit.

**Query path:** every read uses `al_app` (`app_id IN (…)`, `state`,
`severity`). Other filters work on that small set. Even an unindexed filter
over 50k rows takes about 10 ms.

## 6. ITRS Analytics & Geneos configuration

### Geneos (per team, once)
- **Mandate `APP_ID`** on every managed-entity **group** in the Gateway Setup.
  Attributes are inherited from the containing group **[doc]**, so this is one
  setting per app.
- Add the shared REST Extractor include (§10), setting the team's APP_ID in the
  sampler URL.

### ITRS Analytics (once, centrally)
1. **Notifications > Targets:** add one **Webhook** target. URL
   `http://alert-buffer:8080/v1/webhooks/itrs`, method POST, JSON, basic auth.
2. **Notifications > Add Notification**, **one per signal source**. The signal
   source can only be set at creation **[doc]**. Separate notifications also
   keep trigger timing per source, and the notification name ends up in
   `alert_key`.

   | Notification name | Signal source |
   |---|---|
   | `Geneos - severity` | Geneos (`itrsgroup.com/geneos`) |
   | `DT - <config group>` | Dynamic Thresholds (`itrsgroup.com/app/signal-generator`) |
   | (optional) Opsview or Forecaster | their namespaces. Without `APP_ID` they are admin-only unless mapped. |

   For each notification:
   - **Filter:** "has `APP_ID`" **only if** the verification below shows the
     attribute is on the entities that alerts fire on. Otherwise leave it
     unfiltered and let the buffer quarantine unattributed alerts. Filter syntax is
     undocumented **[verify]**.
   - **Group by:** leave empty. Grouping turns it into a grouped
     notification, which loses `${entity}` and `${metric.*}`. Grouping by
     `APP_ID` would also silently drop entities that lack the attribute
     **[doc]**.
   - **Triggers:**
     - **Warning / Critical:** on, with a duration. Debounce in one place only:
       either here, or in the Dynamic Thresholds "Alert delay", not both.
     - **Cleared:** on.
     - **Reminders:** **on, every 1 h.** This is the lease renewal; see §5. It
       must stay below `LEASE` / 2.
   - **Messages:** the §3 template, with `"type"` set to `TRIGGERED`,
     `REMINDER` or `CLEARED`.

### Dynamic Thresholds (how it feeds this)
- **How it works.** Dynamic Thresholds learns mean and standard deviation over
  a sliding window (5 min to 60 d). It raises **warning or critical signals**
  when a metric leaves mean ± factor × σ. The defaults are warning 2 and
  critical 3, with factors from 0.25 to 10. It clears when the metric returns
  to the band **[doc]**.
- **Setup:**
  1. Source Metric, with an optional entity filter.
  2. Thresholds: upper and/or lower, warning and critical factors, optional
     min/max limits.
  3. Training Window.
  4. Noise Reduction: None, Rolling window or Alert delay.
  5. Analyse Results (dry run).
  6. Save, with a Name, Group and Signal Categories.
  7. Tick **Enabled**. New configs are disabled by default.
  The API is `POST /dynamic-thresholds/api/v1/config`, or import JSON so the
  configs can be version-controlled **[doc]**.
- **The signal is per matching entity.** Whether that entity carries `APP_ID`
  is **[verify]**. If not, those alerts are unattributed in Phase 1 (§12).

### Verification before go-live **[verify]**
1. Set `APP_ID` on one managed-entity group. Trigger a Geneos cell severity
   and a Dynamic Thresholds breach under it.
2. Use a temporary template that includes `${entity}`, `${dimensions}` and
   `${entity.attribute[APP_ID].orElse[MISSING]}`, and inspect what arrives.
3. Record:
   - which entity level each signal is on;
   - whether `APP_ID` is present;
   - whether the attribute name keeps its case;
   - whether `${metric.value}` and `${metric.threshold}` are populated;
   - whether the notification Filter can test that an attribute exists.

## 7. Key decisions & trade-offs

| Decision | Solves | Worsens | Change it when |
|---|---|---|---|
| **SQLite per pod on a RWO PVC** | Durable, zero-ops, millisecond queries at 300 MB, safe on block storage | Each pod has its own copy, so we replicate ourselves. No external query access. | > ~2k writes/s sustained, > 3 replicas, or other services need the data → Postgres (operator-managed) with stateless pods |
| **2 replicas, both ingesting, peer pull replication** | Ingest survives pod and node loss despite undocumented retries. No leader. Commutative merge. | ~1 s replication lag and about 150 lines of replication code | ITRS retries reliably and 1–5 min gaps are acceptable → 1 replica, delete replication |
| **Group commit** | Write ceiling goes from ~100–500/s (fsync-bound) to thousands, covering storms | ≤ 20 ms added latency. A batch fails together. | Never at these volumes |
| **Tenant = APP_ID (managed-entity attribute)** | The real ownership boundary. Spans gateways. Documented to publish to ITRS Analytics. Self-service onboarding. | Needs a Geneos config standard. May be missing on row and dataview entities (capture will tell; Phase 2 options in §12). | Ownership needs to be finer than an app (per component or environment) → add `APP_ID`+`ENV` or narrowing views |
| **Phase 1: mandatory `?app_id=`, shared credential, payload-only APP_ID** | Zero tenant config. Onboarding is just setting APP_ID in Geneos. The fastest path to a working dashboard feed. | **No enforced isolation:** any reader can query any APP_ID. Alerts without APP_ID in the payload are admin-only, and there's no fallback. | Isolation becomes a security requirement → Phase 2 signed tokens. Capture shows APP_ID missing on alerting entities → Phase 2 attribution options. |
| **Reminders (1 h) as a lease; expire at 2.5 h** | Self-healing both ways: lost CLEARED expires and lost TRIGGERED is recreated. Long-running alerts stay visible. No stale state, no clean-up policy, no orphan handling. | +1 event per active alert per hour (≈ 48k/day at 2,000 active). A zombie can last up to 2.5 h. Correctness depends on ITRS keeping the reminders flowing. | Zombies must clear faster → shorten interval and lease together. Reminder volume gets too high → 2 h interval and 5 h lease. |
| **2 replicas despite the 3–6 month lifespan** | No alert loss on release or node failure, which is required for production alerts | Replication code and a StatefulSet, more than the minimal 1-pod build | ITRS confirms reliable retry with backoff → 1 replica becomes acceptable (the lease covers the rest) |
| **One ITRS notification per signal source, no Group by** | Per-entity placeholders, per-source trigger timing, source visible in `alert_key` | A few notifications to maintain centrally | A source needs per-app timing → split that source's notification by APP_ID filter |
| **Source-IP affinity on the read Route** | Monotonic state per Netprobe, no flicker that re-fires Geneos actions | Uneven read load behind a shared NAT | NAT collapses everyone onto one pod, or > 2 replicas → version-wait reads or a shared DB |
| **Versioned response cache + single-flight** | Synchronised polling collapses to one query per scope per write | ~150 KB memory per cached scope. Invalidation is tied to `db_version`. | Mostly ad-hoc queries (cache misses) → rely on indexes |
| **Per-IP rate limit (in-process)** | A noisy sampler can't starve the others | Legitimate bursts can get `429`. The limit is per pod, not global. | Teams need guaranteed quotas → per-client limits in the registry (supported) |
| **Raw payload stored too** | Template changes or debugging can re-parse old events | ~2× storage, which is trivial | Storage pressure |

**Rejected options:**
- **RWX PVC with shared SQLite.** SQLite locking over CephFS or NFS is unsafe.
- **Single replica with `Recreate`.** The simplest option, but a node failure
  can hold a RWO volume for ≥ 6 min, and webhooks in that window may be lost.
- **ITRS sending to two per-pod targets** through the headless Service. No
  replication code, but double the ITRS config, and catch-up after downtime is
  still needed.
- **Tenant = gateway.** The gateway isn't a published dimension, and the
  attribute that would carry it is undocumented. It's also the wrong boundary
  when apps span gateways.
- **Grouped notifications by APP_ID.** They drop entities without the
  attribute and lose per-alert detail.
- **External Redis or Postgres now.** It moves the stateful problem elsewhere
  for a 300 MB dataset.

**Breaking points:**
- ≥ 3 replicas, because pairwise pull grows as N².
- Sustained writes in the thousands per second.
- Retention measured in weeks.

The next step for all three is Postgres.

## 8. Failure modes & degradation (`resilience-failure`)

| Failure | What happens | What tenants see |
|---|---|---|
| **Pod crash or restart** | Readiness removes it within 10 s and the peer takes all traffic. On restart: WAL recovery, catch-up from the peer, then ready. | Nothing |
| **Node loss (RWO volume stuck ≥ 6 min)** | The survivor serves everything. Alert on ready replicas < 2. | Nothing |
| **Both pods down** (should only happen with a double failure, given the PDB and anti-affinity) | Ingest fails and ITRS logs FAILED **[doc]**. After recovery, the reminders rebuild active state within ≤ 1 h, and leases expire zombies within ≤ 2.5 h. | A bounded gap, which self-heals. Alert on ITRS "Notifications Failed". |
| **PVC lost or corrupt on one pod** | Wipe it. The pod pulls the full 24 h from its peer (~200 MB, < 1 min). | Nothing |
| **Release (rolling update)** | StatefulSet `RollingUpdate` replaces one pod at a time, and the PDB keeps one available. The terminating pod fails readiness, keeps serving for 10 s while endpoints update, flushes, then exits. The new pod catches up from its peer before it reports ready. Only then is the other pod replaced. | **Nothing.** At least one ready pod is receiving throughout. |
| **Lost CLEARED** (double failure, or an ITRS-side drop) | No more reminders arrive, so the lease expires and the alert is removed within ≤ 2.5 h | A zombie row for at most 2.5 h |
| **Lost TRIGGERED** | The next REMINDER (≤ 1 h) creates the alert | The alert appears up to 1 h late |
| **CLEARED for an unknown key** (clears aren't source-filtered) | Ignored and counted | Nothing |
| **APP_ID missing on the alerting entity** | Stored unattributed and visible only with the admin credential. A metric alerts. | That team doesn't see the alert. Fix through Geneos or ITRS config, or Phase 2. |
| **APP_ID missing from a team's Geneos config** | All their alerts are unattributed. The `alerts_unattributed_total{managed_entity}` dashboard names the culprit. | That team sees nothing until fixed. The NOC sees everything. |
| **Wrong APP_ID set in Geneos** | Alerts go to the APP_ID named by the config. The buffer can't detect this. | A config-governance issue. Review APP_ID changes. |
| **Sampler missing `app_id` or with a typo** | Missing returns `400`, so the dataview shows an error. A typo returns an empty array, with `reads_unknown_app_id_total` incremented. | Immediate, visible feedback in Geneos |
| **Duplicate delivery or replication echo** | `event_id` UNIQUE, so it's a no-op | Nothing |
| **Out-of-order events** | The state rule uses `(event_time, type_rank)` | Nothing |
| **Alert storm** | Group commit. A bounded queue returns `503 Retry-After` beyond about 10k queued. | ≤ a few hundred ms of latency |
| **Disk full** | 2 Gi gives about 6× headroom, with an alert at 70 %. If full, readiness fails and ingest moves to the peer. | Nothing while the peer is healthy |
| **Peer unreachable** | Replication retries with backoff and jitter. A partition doesn't fail readiness on both pods. | Some alerts on one pod only until it heals |
| **Synchronised polling burst** | Single-flight plus the versioned cache | Nothing |
| **Noisy sampler** | The per-IP rate limit returns `429` | Only that source is affected |
| **Shared read credential leak** | Rotate it, and every team updates its Geneos `var`. Phase 1 has no per-team blast radius. | All APP_IDs readable until rotated. That's acceptable because Phase 1 isn't a security boundary. |

**Timeouts:**
- Peer calls: 2 s.
- HTTP server: 10 s.
- SQLite busy timeout: 5 s.

**Zero-loss shutdown (releases, drains, node maintenance):**
1. On SIGTERM, `/readyz` starts failing straight away.
2. The pod **keeps accepting webhooks for 10 s** while the Service endpoints
   and kube-proxy rules update. Requests already routed to it still succeed.
3. Flush the write batch, close SQLite and exit. The grace period is 30 s.

The StatefulSet uses `RollingUpdate`, and the next pod is only replaced once
the new one is Ready. Ready means caught up with the peer, so there is always
one complete, receiving pod. **ITRS keep-alive connections** to the
terminating pod are closed once draining finishes. The next webhook opens a
new connection to the ready pod.

## 9. Observability (`observability`)
- **Ingest:** `webhook_requests_total{code}`, `webhook_latency_seconds`,
  `webhook_rejects_total{reason}`, `webhook_duplicates_total`,
  `unknown_clears_total`.
- **Attribution:** `alerts_unattributed_total`, and
  `unattributed_by_managed_entity` (a top-N table, not a label, to keep
  cardinality bounded).
- **Writer:** `commit_batch_size`, `commit_latency_seconds`, `write_queue_depth`.
- **Replication:** `replication_lag_seconds{peer}`, `replication_errors_total`.
- **State:** `alerts{state}` plus a top-N-by-APP_ID table. There's no
  `app_id` label, because with no registry the APP_ID values aren't bounded.
  `alerts_expired_total` (lease expiries; a high rate means lost clears or ITRS reminder problems), `db_bytes`, `pvc_used_ratio`.
- **Reads:** `read_requests_total{code}`, `read_latency_seconds`,
  `read_cache_hit_ratio`, `rate_limited_total`, `reads_missing_app_id_total`,
  `reads_unknown_app_id_total`, and a top-N table of polled APP_IDs with their
  last poll time.
- **Alerts (PrometheusRule):**
  - ready replicas < 2 for 5 min
  - replication lag > 60 s
  - PVC > 70 %
  - 5xx > 1 %
  - unattributed rate > 0 for 15 min
  - lease expiries > N/h (suggests lost clears or stopped reminders)
  - no webhook received for N min (dead-man's switch)
  - ITRS "Notifications Failed" > 0
- **Logs:** JSON to stdout, collected by cluster logging. Log `event_id`,
  `alert_key` and `app_id`, never credentials.

## 10. Security, OpenShift & Geneos sampler config
- **Ingest.**
  - In-namespace only, with no Route. A NetworkPolicy admits only the ITRS
    Analytics pods.
  - Basic auth credentials come from a Secret and are compared in constant
    time.
  - Plain HTTP inside the namespace by default. Service-serving-cert TLS only
    if the ITRS webhook client can trust the service CA, which is undocumented.
  - `/v1/webhooks/*` is rejected on the read Route's Host.
- **Read Route:** `edge` or `reencrypt` TLS. The REST Extractor doesn't verify
  TLS by default **[doc]**. Turn verification on with Certificate auth and a
  TrustStore where policy requires it.
- **Read credentials (Phase 1):** one shared read credential plus one admin
  credential, both in a Secret and set once. Basic works on any Netprobe.
  Bearer needs Netprobe ≥ 7.12.2 **[doc]**. Teams keep it in a Geneos
  `var`/`stdAES` field.
- **Pod security:** `restricted-v2` SCC, non-root, read-only root filesystem.
  `/data` is the only writable path.
- **Resources:** about 100m CPU and 256 Mi memory requested, 512 Mi limit.

**Shared REST Extractor include.** It's identical for every gateway. Each team
sets a Geneos variable `APP_ID` that the URLs reference. Sample every **30 s**.

| Dataview | Url | Query | Row limit | Columns (first = row key) |
|---|---|---|---|---|
| Active alerts | `https://alert-buffer-read.apps…/v1/alerts?app_id=<APP_ID>` | `.` | 500 | `alert_key, app_id, notification, severity, managed_entity, entity, metric, value, threshold, first_seen, last_seen, age_min` |
| Summary | `…/v1/summary?app_id=<APP_ID>` | `.` | 50 | `key, critical, warning, total_24h` |
| Recent events | `…/v1/events?app_id=<APP_ID>&since=15m` | `.` | 200 | `event_id, type, notification, severity, managed_entity, event_time` |

Geneos rules colour by `severity`. Define
the columns explicitly so template changes don't reshape the dataviews
**[doc]**.

**Team onboarding runbook:**
1. Set `APP_ID` on the team's managed-entity group(s).
2. The team adds the shared include, sets its `APP_ID` variable, and uses
   the shared read credential.
3. Check their alerts aren't showing up under `app_id=_unattributed` (admin
   view).

There's nothing to change in the buffer, OpenShift or ITRS.

## 11. Lifespan: temporary (3–6 months) & scale evolution (`scaling-evolution`)

**What being temporary changes**
- **Not built:** the response cache is optional. Add it only if
  `read_latency_seconds` shows synchronised-burst pain, since about 40 QPS of
  indexed reads is trivial.
- **Not built:** no Postgres migration path, no multi-cluster, no UI, no
  history beyond 24 h.
- **Implementation:** a few hundred lines in Go or Python/FastAPI. One
  container, one StatefulSet, one ConfigMap and one Secret.
- **Decommissioning:**
  1. Disable the ITRS notifications.
  2. Remove the teams' REST Extractor include.
  3. Delete the namespace objects and PVCs.
  Nothing else depends on the buffer.

**What being temporary doesn't change:** two replicas, durable ack-after-commit,
zero-loss shutdown and APP_ID isolation. These are production alerts.

**If it outlives its 6 months:**
- **10× (500k/day):** same design, PVC 10 Gi.
- **100× or 30-day retention:** move to Postgres (HA operator) with stateless
  receivers.
- **≥ 1k polls/s:** scale reads out, which also forces Postgres.
- **Signals to evolve:**
  - p99 commit > 50 ms
  - replication lag > 30 s sustained
  - DB > 50 % of the PVC

## 12. Phase 2 (after Phase 1 is proven)
Picked up only if it's needed. None of these need tenant config except where
noted.
- **Enforced isolation without a registry: signed tokens.**
  - The server holds one signing key.
  - A token is `HMAC{app_ids:[…], exp}`, minted once per team
    (`alert-buffer mint-token --app-id PAY01 --expires <end of workflow>`). It
    can also be used as the Basic password for older Netprobes.
  - The server takes the scope from the token, so `?app_id=` can only narrow
    it. Revocation is by expiry or by rotating the key.
- **Aligning with Analytics view segregation.** If your ITRS IAM expression
  filters use an attribute such as `source_gateway`, and the capture shows it
  on alerting entities, the tenant field can be made configurable
  (`TENANT_FIELD=attribute:source_gateway`) so alert scoping matches Analytics.
- **If APP_ID doesn't arrive on row or dataview entities:**
  1. Learn `(probe, managedEntity) → APP_ID` automatically from alerts that do
     carry it, with no config.
  2. Or seed that mapping from an export (that is config).
  3. Classifications were considered but deferred: they set constant values
     per rule and can only be managed in the UI.

## 13. Open questions
1. **Does ITRS retry failed webhooks?** If yes: 1 replica, no replication, and
   lost clears become rare.
2. **Capture results** (§6, capture already running): which entity level each signal is on,
   whether `APP_ID` is present and keeps its case, whether `${metric.*}` is
   populated, and whether the Filter can test an attribute.
3. **Does Phase 2 isolation need to be a security boundary,** and by when?
   That decides signed tokens versus staying with filter-only.
4. **Burst profile:** what is the largest real storm (to confirm 5k/min)?
5. **How many tenants and gateways?** 30 ≈ 6 QPS, 200 ≈ 40 QPS. Both are fine.
6. **Do Netprobes share a NAT IP to the Route?** If so, affinity is unbalanced
   but still correct.
7. **Is a ≤ 2.5 h zombie window (lease) acceptable for a lost clear?** If not,
   shorten the reminder interval and lease together, for example 30 min and
   75 min, at about 2× the reminder volume.
7a. **What replaces this after 3–6 months?** If it's a native ITRS Analytics →
   Geneos path, confirm the date and keep this build minimal.
8. **Storage class:** RWO block? Confirm its detach behaviour on node failure.
9. **Implementation language:** Go is suggested; Python with FastAPI is fine at
   this scale.

---

## Score & diagnose (`system-design` quality bar, 0–5)

| Dimension | Score | To reach 5 |
|---|---|---|
| Requirements | 4 | Confirm ITRS retry behaviour and burst size |
| Numbers | 4 | Measure real payload size and fsync latency on the target storage class |
| Building blocks | 5 | |
| Trade-offs | 5 | |
| Failure | 4 | Test RWO detach time on node loss. Chaos-test both-pods-down. |
| Interfaces | 5 | |
| Multi-tenancy | 3 | Phase 1 is filtering only. Confirm APP_ID on alerting entities from the capture, then do Phase 2 isolation. |
| Collaboration | 5 | Reminders, tenancy key, namespace placement and lifespan were all revised from review |

**Weakest points:**
1. **Undocumented ITRS webhook retry.** This drives the 2-replica design. The
   reminder lease bounds the damage of any loss to ≤ 1 h (missing) or ≤ 2.5 h
   (zombie), but it depends on ITRS reliably sending reminders.
2. **APP_ID on lower-level entities is unverified.** Phase 1 has no
   fallback, so if APP_ID doesn't arrive in the payload, those alerts are
   admin-only until Phase 2. The running capture settles this.
3. **Phase 1 isn't a security boundary.** Any reader can query any APP_ID.
   Accepted for now by decision.

**Coverage sweep:**
- `blob-store`: n/a (KB payloads).
- `sequencer`: a local `seq` plus content-hash IDs.
- `dns`: cluster DNS (Service and headless).
- `distributed-search`: deferred; SQL filters are enough.
- `distributed-logging`: cluster logging.
- `task-scheduling`: an in-process sweeper.
- `caching`: a versioned response cache.
- `sharded-counters`: n/a.
- `messaging-streaming`: deferred (§11).
- `task-scheduling`: lease expiry in the same sweeper.

### Validation
- [x] Every §7 row has a non-empty "Worsens" and a breaking point.
- [x] §2 estimates carry units and assumptions.
- [x] §8 names a degradation path for each critical dependency.
- [x] Each §4 component ties to a requirement or number.
- [x] The coverage sweep ran.
