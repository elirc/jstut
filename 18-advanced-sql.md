# Part 18 — Advanced SQL

Companion to [Part 9](09-sql-fundamentals.md). The querying and operational skills that mark a mid-senior backend engineer: subqueries and CTEs, window functions, the N+1 problem, concurrency, and schema migrations.

---

## 106. Subqueries & CTEs (including Recursive)

### Definition

A **subquery** is a query nested inside another — in `WHERE` (filtering by another query's result), `FROM` (a derived table), or `SELECT`. A **CTE** (Common Table Expression, `WITH name AS (...)`) names a subquery so complex logic reads top-to-bottom like variables in code. **Recursive CTEs** traverse hierarchies (org charts, category trees, threaded comments) — SQL's answer to Topic 74's recursion.

### Use case 1: subqueries → CTEs for readable analytics

```sql
-- "Customers whose lifetime spend is above average" — subquery version:
SELECT u.name, totals.spend
FROM users u
JOIN (
  SELECT user_id, SUM(total) AS spend
  FROM orders GROUP BY user_id
) totals ON totals.user_id = u.id
WHERE totals.spend > (SELECT AVG(spend) FROM
  (SELECT SUM(total) AS spend FROM orders GROUP BY user_id) s);

-- Same logic as CTEs — each step named, testable in isolation:
WITH spend_per_user AS (
  SELECT user_id, SUM(total) AS spend
  FROM orders
  GROUP BY user_id
),
avg_spend AS (
  SELECT AVG(spend) AS value FROM spend_per_user
)
SELECT u.name, s.spend
FROM spend_per_user s
JOIN users u ON u.id = s.user_id
WHERE s.spend > (SELECT value FROM avg_spend)
ORDER BY s.spend DESC;
```

**Explanation:** Both are equivalent; the CTE version reads like a script — compute spend per user, compute the average, compare — and each CTE can be run alone while debugging. This refactor (nested subqueries → named CTEs) is to SQL what extracting functions is to JS (Topic 73): same behavior, maintainable shape. Interview-ready detail: in modern Postgres CTEs are usually inlined by the planner (no performance penalty), so prefer them for readability.

### Use case 2: recursive CTE — walking a hierarchy

```sql
-- employees(id, name, manager_id) — find EVERYONE under manager 3, any depth:
WITH RECURSIVE reports AS (
  SELECT id, name, manager_id, 1 AS depth        -- base case: direct reports
  FROM employees
  WHERE manager_id = 3

  UNION ALL

  SELECT e.id, e.name, e.manager_id, r.depth + 1  -- recursive step: their reports
  FROM employees e
  JOIN reports r ON e.manager_id = r.id           -- joins against rows found so far
)
SELECT * FROM reports ORDER BY depth, name;
```

**Explanation:** The shape mirrors recursion in code (Topic 74): a base case, then a step that joins the table against the rows accumulated so far, repeating until no new rows appear. The same pattern handles category trees, bill-of-materials, threaded comments, and graph reachability — and "query an org chart of unknown depth" is *the* canonical advanced SQL interview question. The `depth` counter is both useful output and a safety lever (`WHERE depth < 10` guards against cycles).

---

## 107. Window Functions

### Definition

A **window function** computes a value across a set of related rows (the "window") **without collapsing them** — unlike `GROUP BY`, every row survives, gaining an extra computed column. Syntax: `fn() OVER (PARTITION BY ... ORDER BY ...)`. The headline functions: `ROW_NUMBER`/`RANK` (ranking), `LAG`/`LEAD` (neighboring rows), `SUM/AVG OVER` (running totals). The single most-asked advanced SQL interview topic.

### Use case 1: top-N per group — the classic

```sql
-- "Each user's 3 most recent orders" — GROUP BY can't do this; windows can:
SELECT * FROM (
  SELECT
    o.*,
    ROW_NUMBER() OVER (
      PARTITION BY user_id            -- restart numbering for each user
      ORDER BY placed_at DESC         -- newest = 1
    ) AS rn
  FROM orders o
) ranked
WHERE rn <= 3;

-- RANK vs ROW_NUMBER vs DENSE_RANK (a favorite interview probe), on scores 95,95,90:
-- ROW_NUMBER: 1,2,3 (arbitrary tiebreak) · RANK: 1,1,3 (gap) · DENSE_RANK: 1,1,2
```

**Explanation:** `PARTITION BY` is like `GROUP BY` except rows aren't merged — each keeps its data plus the window result. The number-then-filter-in-an-outer-query pattern is required because window functions can't appear in `WHERE` (they're computed after it — recall Topic 61's clause order). "Top N per group" — latest order per customer, highest-paid per department, most recent event per device — is the question this exists to answer.

### Use case 2: running totals and row-to-row comparison

```sql
SELECT
  day,
  revenue,
  SUM(revenue)  OVER (ORDER BY day)                         AS running_total,
  LAG(revenue)  OVER (ORDER BY day)                         AS prev_day,
  revenue - LAG(revenue) OVER (ORDER BY day)                AS day_over_day,
  AVG(revenue)  OVER (ORDER BY day ROWS BETWEEN 6 PRECEDING
                                   AND CURRENT ROW)          AS week_moving_avg
FROM daily_revenue
ORDER BY day;
```

**Explanation:** One scan of the table produces the report a dashboard wants: cumulative revenue (`SUM OVER` with `ORDER BY` makes it running, not total), change vs yesterday (`LAG` reaches into the previous row — no self-join needed), and a 7-day moving average (the `ROWS BETWEEN` frame defines a sliding window). Before window functions, each column required a self-join or app-side loop; recognizing "this is a window function problem" — comparisons *between rows* of an ordered set — is the skill being tested.

---

## 108. The N+1 Problem & Query Optimization

### Definition

**N+1** is the most common database performance bug in application code: fetch N rows, then run one more query *per row* for related data — 1 + N round trips where 1–2 would do. It hides easily behind ORMs and loops of `await`. The fix is always the same: batch — join, `IN`-list, or eager loading.

### Use case 1: spotting and fixing N+1 in Node

```js
// ❌ N+1 — looks innocent, melts under load:
const orders = await db.query("SELECT * FROM orders WHERE status = 'pending'");
for (const order of orders.rows) {
  const user = await db.query("SELECT * FROM users WHERE id = $1", [order.user_id]);
  order.userName = user.rows[0].name;            // 100 orders = 101 queries
}

// ✅ fix 1 — JOIN (Topic 60): one query
const { rows } = await db.query(`
  SELECT o.*, u.name AS user_name
  FROM orders o JOIN users u ON u.id = o.user_id
  WHERE o.status = 'pending'
`);

// ✅ fix 2 — batch with ANY/IN, then join in JS (when a JOIN doesn't fit):
const userIds = [...new Set(orders.rows.map(o => o.user_id))];        // Topic 14
const users = await db.query("SELECT id, name FROM users WHERE id = ANY($1)", [userIds]);
const byId = Object.fromEntries(users.rows.map(u => [u.id, u]));      // Topic 78
orders.rows.forEach(o => (o.userName = byId[o.user_id].name));        // 2 queries total
```

**Explanation:** Each round trip costs network latency regardless of query speed — 101 × 2ms ≈ 200ms of pure overhead, scaling with data size. The symptom in logs: the same query shape repeated with different parameters. The `IN`/`ANY` + keyBy pattern matters because ORMs cause N+1 *by default* through lazy relation loading — knowing your ORM's eager-loading API (Prisma `include`, Sequelize `include`, TypeORM `relations`) is the practical fix. "What's N+1 and how do you fix it?" is near-guaranteed in backend interviews.

### Use case 2: a disciplined optimization workflow

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT o.*, u.name
FROM orders o JOIN users u ON u.id = o.user_id
WHERE o.status = 'pending' AND o.placed_at > NOW() - INTERVAL '7 days'
ORDER BY o.placed_at DESC LIMIT 50;
```

```text
What to look for, in order:
1. Seq Scan on a big table where rows are filtered → missing index (Topic 64).
2. "Rows Removed by Filter: 980000" → the index isn't selective / wrong columns.
3. estimated rows wildly ≠ actual rows → stale statistics (run ANALYZE).
4. Sort node spilling ("external merge Disk") → index matching the ORDER BY.
5. Nested Loop with a huge inner count → join column unindexed.

Fix candidates, cheapest first: add/adjust an index (often a composite or
partial one: CREATE INDEX ... ON orders (placed_at DESC) WHERE status = 'pending')
→ rewrite the query (SELECT fewer columns, filter earlier) → denormalize/cache
(Topic 94) only with evidence.
```

**Explanation:** `EXPLAIN ANALYZE` runs the query and reports the *actual* plan with real timings — the difference between guessing and knowing. The partial index shown is a senior-level tool: it indexes only pending orders (tiny, hot subset) instead of the whole table. The ordering of fixes is the discipline interviews probe for: measure, index, rewrite, and only then reach for structural changes.

---

## 109. Concurrency: Isolation Levels & Locking

### Definition

Many transactions run at once; **isolation levels** define what they may see of each other's in-flight work — from `READ COMMITTED` (default in Postgres; each statement sees the latest committed data) to `SERIALIZABLE` (as if transactions ran one at a time). Explicit **row locks** (`SELECT ... FOR UPDATE`) serialize access to specific rows. This is where "works on my machine" data bugs — double-spends, lost updates, duplicate signups — come from.

### Use case 1: the lost update, and `FOR UPDATE`

```sql
-- ❌ read-modify-write race: two requests buy the last item simultaneously —
-- both SELECT stock=1, both pass the check, both decrement → stock = -1.

-- ✅ lock the row for the duration of the transaction:
BEGIN;
SELECT stock FROM products WHERE id = 7 FOR UPDATE;   -- 2nd transaction WAITS here
-- check in app code: stock >= quantity?
UPDATE products SET stock = stock - 1 WHERE id = 7;
COMMIT;                                                -- waiter proceeds, sees stock=0, rejects

-- ✅ or skip the read entirely — atomic conditional update:
UPDATE products SET stock = stock - 1
WHERE id = 7 AND stock >= 1
RETURNING stock;        -- zero rows returned = out of stock; no lock dance needed
```

**Explanation:** Any read-then-write based on the read is a race under concurrency. `FOR UPDATE` makes the read *claim* the row — competitors block until you commit, then see your result. The atomic single-statement version is better when it fits: the `WHERE stock >= 1` check and the decrement happen indivisibly, and "did it return a row?" tells you the outcome. The same family solves seat booking, balance deduction, and coupon redemption — all interview classics. (For job queues: `FOR UPDATE SKIP LOCKED` lets N workers each grab different rows without blocking — worth name-dropping.)

### Use case 2: choosing isolation levels & surviving deadlocks

```sql
BEGIN ISOLATION LEVEL SERIALIZABLE;
-- complex invariant spanning multiple reads/writes, e.g.:
-- "total booked hours for this room must not exceed availability"
COMMIT;   -- may fail with serialization_failure (SQLSTATE 40001) → RETRY it
```

```js
// Retry wrapper for serialization failures / deadlocks (Topic 23's retry):
async function withRetry(txFn, attempts = 3) {
  for (let i = 0; ; i++) {
    try { return await txFn(); }
    catch (err) {
      if (!["40001", "40P01"].includes(err.code) || i === attempts - 1) throw err;
    } // 40001 = serialization failure, 40P01 = deadlock — both safe to retry
  }
}
```

**Explanation:** The pragmatic ladder: default `READ COMMITTED` + targeted `FOR UPDATE`/atomic updates covers most needs; `SERIALIZABLE` for invariants that span multiple rows/queries where manual locking is error-prone — at the cost that the DB may abort a transaction *by design*, so retry logic is mandatory, and therefore transactions must be **idempotent or safely re-runnable**. Deadlocks (two transactions each holding what the other wants) are the other retryable error; prevention is ordering — always lock rows in a consistent order (e.g., lower account ID first in a transfer). Naming that prevention rule is the senior tell in interviews.

---

## 110. Migrations & Zero-Downtime Schema Changes

### Definition

**Migrations** are versioned, ordered scripts that evolve the schema — checked into git, applied identically in every environment, replacing "I ran some SQL in prod" with reviewable history. The advanced layer is **zero-downtime technique**: the app runs *during* the migration, old and new code overlap during deploys, so changes must be staged to keep both working.

### Use case 1: migrations as code

```js
// migrations/0007_add_user_plan.js  (node-pg-migrate style; Prisma/Drizzle/Knex similar)
export async function up(pgm) {
  pgm.addColumn("users", {
    plan: { type: "text", notNull: true, default: "free" },
  });
  pgm.addConstraint("users", "users_plan_check",
    "CHECK (plan IN ('free', 'pro', 'enterprise'))");
  pgm.createIndex("users", "plan");
}

export async function down(pgm) {        // the undo — write it while context is fresh
  pgm.dropIndex("users", "plan");
  pgm.dropConstraint("users", "users_plan_check");
  pgm.dropColumn("users", "plan");
}
```

**Explanation:** The tool tracks which migrations have run (a metadata table) and applies pending ones in order — every environment converges on the same schema, and the diff is code-reviewable like any other change. Rules that keep teams sane: migrations are *immutable once merged* (fix with a new migration, never edit an applied one), every `up` ships a `down`, and schema changes deploy *separately from* the code that depends on them — which is what makes use case 2 possible.

### Use case 2: the expand–migrate–contract pattern

```text
Task: rename users.fullname → users.display_name, with zero downtime.
A direct RENAME breaks every running instance of the old code instantly.

EXPAND     1. Migration: ADD COLUMN display_name TEXT;        (nothing breaks)
           2. Deploy code that WRITES BOTH columns, READS the old one.
MIGRATE    3. Backfill in batches:
              UPDATE users SET display_name = fullname
              WHERE display_name IS NULL AND id BETWEEN $1 AND $2;
              -- batched (e.g. 10k rows/loop) — one giant UPDATE locks the table
           4. Deploy code that READS the new column (still writing both).
CONTRACT   5. Deploy code that stops touching fullname.
           6. Migration: DROP COLUMN fullname;                (nothing misses it)
```

```sql
-- Two operational gotchas worth knowing by name:
ALTER TABLE users ADD COLUMN bio TEXT;                  -- ✅ instant (metadata only)
ALTER TABLE users ADD COLUMN bio TEXT NOT NULL;         -- ⚠️ without a DEFAULT:
                                                        -- rewrites/validates the table
CREATE INDEX CONCURRENTLY idx_users_plan ON users (plan);  -- ✅ no write-blocking
-- (plain CREATE INDEX blocks writes for the duration — minutes on big tables)
```

**Explanation:** The insight: during a deploy, old and new code run *simultaneously*, so every schema state must support both versions adjacent to it — hence expand (add the new thing), migrate (move data and readers over, in steps), contract (remove the old thing) across multiple small deploys. The same choreography handles type changes, table splits, and constraint additions. `CONCURRENTLY` for indexes and batched backfills are the operational details that separate "knows SQL" from "has run SQL in production" — exactly the distinction senior interviews are calibrated to find.

---

## End of the JS/fullstack track

The path so far: 25 JavaScript fundamentals → the fullstack layers (Node, TypeScript, React, SQL) → the advanced track (Parts 10–18). If you can implement `bind`, `memoize`, and `Promise.all` cold; explain sessions vs JWT, N+1, and the event loop's microtask ordering; model state with discriminated unions; and stage a zero-downtime migration — you're interviewing at a solid mid-senior level.

**Next:** [Part 19 — C# Fundamentals](19-csharp-fundamentals.md) begins the C#/.NET track. · **Back to:** [Table of Contents](README.md)
