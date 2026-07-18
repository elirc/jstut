# Part 9 — SQL Fundamentals

SQL is the language of relational databases — where most application data actually lives. Unlike everything earlier in this tutorial, SQL is **declarative**: you describe *what* data you want, and the database engine figures out *how* to get it. Examples use PostgreSQL syntax (the most common choice for Node stacks); nearly everything transfers to MySQL/SQLite with minor dialect differences.

---

## 56. SELECT: Querying Data (`WHERE`, `ORDER BY`, `LIMIT`)

### Definition

`SELECT` reads rows from tables. The core clauses, in the order the engine applies them: `FROM` (which table) → `WHERE` (filter rows) → `SELECT` (which columns) → `ORDER BY` (sort) → `LIMIT/OFFSET` (page). Mastering `SELECT` is 80% of day-to-day SQL.

### Use case 1: filtering and shaping

```sql
SELECT id, name, price            -- name the columns you need (avoid SELECT *)
FROM products
WHERE price < 100
  AND category = 'electronics'
  AND name ILIKE '%cable%'        -- ILIKE: case-insensitive pattern, % = wildcard
ORDER BY price DESC, name ASC     -- sort by price, ties broken by name
LIMIT 20;
```

**Explanation:** `WHERE` combines conditions with `AND`/`OR` (parenthesize mixed ones — `AND` binds tighter). `LIKE`/`ILIKE` does pattern matching with `%` (any chars) and `_` (one char). In application code, avoid `SELECT *`: it fetches columns you don't need, breaks when columns change, and hides intent — name your columns like you'd name function parameters.

### Use case 2: pagination, dedup, and ranges

```sql
-- Page 3 of results, 20 per page:
SELECT id, name FROM products
ORDER BY created_at DESC, id DESC      -- ORDER BY is REQUIRED for stable pages
LIMIT 20 OFFSET 40;

SELECT DISTINCT category FROM products;            -- unique values

SELECT * FROM orders
WHERE total BETWEEN 50 AND 100                      -- inclusive range
  AND status IN ('paid', 'shipped')                 -- membership list
  AND created_at >= NOW() - INTERVAL '30 days';     -- date math
```

**Explanation:** Without `ORDER BY`, row order is *undefined* — paginated results can repeat or skip rows between requests; always sort by something unique (add `id` as a tiebreaker). `IN` replaces chains of `OR x = ...`. Note `OFFSET` pagination degrades on huge tables (the engine still scans the skipped rows); keyset pagination (`WHERE id < $last_seen ORDER BY id DESC LIMIT 20`) is the scalable alternative.

---

## 57. Schema Design: Tables, Types & Constraints

### Definition

A **table** is a typed grid: columns have data types (`INTEGER`, `TEXT`, `BOOLEAN`, `TIMESTAMPTZ`, `NUMERIC`, ...) and **constraints** — rules the database *enforces* on every write: `NOT NULL`, `UNIQUE`, `CHECK`, `DEFAULT`, `PRIMARY KEY`. Constraints are your last line of defense: application bugs come and go, but the database guards invariants permanently.

### Use case 1: a well-constrained table

```sql
CREATE TABLE users (
  id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email       TEXT NOT NULL UNIQUE,                 -- no dupes, no missing emails
  name        TEXT NOT NULL,
  age         INTEGER CHECK (age >= 0),             -- reject nonsense at the source
  plan        TEXT NOT NULL DEFAULT 'free'
              CHECK (plan IN ('free', 'pro', 'enterprise')),
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

**Explanation:** Every column states its rules: `NOT NULL` unless absence is genuinely meaningful, `UNIQUE` for natural keys like email, `CHECK` for value rules, `DEFAULT` for values the app shouldn't have to supply. The `CHECK (plan IN (...))` is the SQL twin of TypeScript's literal unions (Topic 38) — same idea, enforced at a different layer. An invalid `INSERT` *fails loudly* instead of corrupting data quietly.

### Use case 2: choosing types (the ones that bite)

```sql
CREATE TABLE orders (
  id        BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  total     NUMERIC(10, 2) NOT NULL,   -- ✅ money: exact decimal
  -- total  DOUBLE PRECISION           -- ❌ money: 0.1 + 0.2 ≠ 0.3 (float!)
  placed_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),   -- ✅ timezone-aware
  -- placed_at TIMESTAMP               -- ⚠️ "naive" time — DST/timezone bugs
  notes     TEXT                        -- nullable: notes are genuinely optional
);
```

**Explanation:** Two classic mistakes: floats for money (binary floats can't represent 0.1 exactly — use `NUMERIC`, or store integer cents) and timezone-naive timestamps (use `TIMESTAMPTZ` and store UTC, convert for display). In Postgres, `TEXT` is fine for strings — `VARCHAR(255)` limits are usually cargo cult. Schema decisions are *expensive to change later*; spend the extra five minutes now.

---

## 58. Keys & Relationships (Primary Keys, Foreign Keys)

### Definition

A **primary key** uniquely identifies each row. A **foreign key** is a column that references another table's primary key — creating a relationship the database enforces (no order can point at a nonexistent user). The three relationship shapes: **one-to-many** (a FK column), **one-to-one** (a unique FK), and **many-to-many** (a junction table holding two FKs).

### Use case 1: one-to-many — the workhorse

```sql
CREATE TABLE orders (
  id        BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id   BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  total     NUMERIC(10, 2) NOT NULL,
  status    TEXT NOT NULL DEFAULT 'pending'
);

INSERT INTO orders (user_id, total) VALUES (999999, 50.00);
-- ❌ ERROR: violates foreign key constraint — user 999999 doesn't exist
```

**Explanation:** "One user has many orders" = orders carry a `user_id`. `REFERENCES users(id)` makes dangling pointers impossible. `ON DELETE` decides what happens when the parent goes: `CASCADE` (delete the orders too), `RESTRICT` (refuse to delete a user who has orders — often the safer default), or `SET NULL`. Choose per relationship — cascading the wrong table is how "delete one user" becomes "delete all their invoices."

### Use case 2: many-to-many — the junction table

```sql
CREATE TABLE tags (
  id   BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name TEXT NOT NULL UNIQUE
);

CREATE TABLE product_tags (                    -- the junction
  product_id BIGINT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
  tag_id     BIGINT NOT NULL REFERENCES tags(id)     ON DELETE CASCADE,
  PRIMARY KEY (product_id, tag_id)             -- composite key: no duplicate pairs
);

-- "products tagged 'sale'":
SELECT p.* FROM products p
JOIN product_tags pt ON pt.product_id = p.id
JOIN tags t          ON t.id = pt.tag_id
WHERE t.name = 'sale';
```

**Explanation:** A product has many tags; a tag applies to many products — neither table can hold the other's FK, so a third table holds *pairs*. The composite primary key doubles as a "no duplicate tagging" rule. Whenever you're tempted to store a comma-separated list in a column (`tags TEXT = 'sale,new,featured'`), this is the correct shape instead — lists-in-columns can't be joined, indexed, or constrained.

---

## 59. Writing Data: INSERT, UPDATE, DELETE

### Definition

`INSERT` adds rows, `UPDATE` modifies existing ones, `DELETE` removes them. The two clauses that prevent disasters: `WHERE` on every UPDATE/DELETE (without it, *every row* is affected), and `RETURNING` (Postgres) to get the affected rows back without a second query.

### Use case 1: the three writes, production-style

```sql
INSERT INTO users (email, name)
VALUES ('ada@example.com', 'Ada')
RETURNING id, created_at;            -- get the generated values back immediately

UPDATE orders
SET status = 'shipped', shipped_at = NOW()
WHERE id = 42                        -- ⚠️ forget WHERE → EVERY order ships
RETURNING *;

DELETE FROM sessions
WHERE expires_at < NOW();            -- cleanup job: only expired rows
```

**Explanation:** `RETURNING` is how Node code gets the new row's generated `id` in one round trip. The unqualified-UPDATE horror story is real and common — a habit worth building: write the `WHERE` clause *first*, or run a `SELECT` with the same `WHERE` to preview exactly which rows you're about to change. Many teams require transactions (Topic 63) for manual production writes for exactly this reason.

### Use case 2: upsert — insert or update in one statement

```sql
INSERT INTO user_settings (user_id, key, value)
VALUES (42, 'theme', 'dark')
ON CONFLICT (user_id, key)              -- there's already a row for this pair?
DO UPDATE SET value = EXCLUDED.value;   -- then update it instead

-- ON CONFLICT DO NOTHING;              -- or: silently skip duplicates
```

**Explanation:** "Insert, but if it exists, update" done naively (SELECT then INSERT-or-UPDATE in app code) has a race condition: two simultaneous requests both see "not exists" and both insert. `ON CONFLICT` (MySQL: `ON DUPLICATE KEY UPDATE`) makes it atomic — the database resolves the conflict against a unique constraint. `EXCLUDED` refers to the row you *tried* to insert. Settings, counters, and "create if missing" flows all want this.

---

## 60. JOINs — Combining Tables

### Definition

A **JOIN** combines rows from two tables based on a matching condition (almost always FK = PK). **INNER JOIN** keeps only rows with a match on both sides; **LEFT JOIN** keeps *all* left-side rows, filling missing right-side columns with `NULL`. Since relational design splits data across tables (Topic 58), JOINs are how you reassemble it.

### Use case 1: INNER vs LEFT — the distinction that matters

```sql
-- Orders WITH their customer names (only orders that have a user):
SELECT o.id, o.total, u.name
FROM orders o
JOIN users u ON u.id = o.user_id;         -- JOIN = INNER JOIN

-- ALL users and their order totals — INCLUDING users with no orders:
SELECT u.name, o.id AS order_id, o.total
FROM users u
LEFT JOIN orders o ON o.user_id = u.id;   -- no orders → order_id/total are NULL
```

**Explanation:** Choose by the question: "orders and who placed them" (only matched pairs make sense) → INNER. "All users, with orders if any" (the left side is the universe) → LEFT. Using INNER when you meant LEFT silently *drops* rows — the report that's mysteriously missing customers who never ordered is the classic symptom. Table aliases (`o`, `u`) are conventional and keep multi-table queries readable.

### Use case 2: finding rows WITHOUT a match (anti-join)

```sql
-- Users who have never placed an order:
SELECT u.id, u.name
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE o.id IS NULL;                        -- the NULL-filled rows ARE the answer

-- Equivalent, often clearer:
SELECT id, name FROM users u
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
```

**Explanation:** A LEFT JOIN where the right side came back `NULL` identifies left rows with no match — "customers without orders," "products never sold," "users who skipped onboarding." This anti-join pattern is a constant in analytics and data-quality queries. `NOT EXISTS` expresses the same intent directly and usually optimizes equally well — use whichever reads better.

---

## 61. Aggregation: GROUP BY & HAVING

### Definition

**Aggregate functions** — `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` — collapse many rows into one value. **`GROUP BY`** partitions rows into groups and aggregates *each group* separately ("revenue *per customer*"). **`HAVING`** filters the groups after aggregation (`WHERE` filters rows *before*). This is SQL's version of `reduce` + the grouping pattern from Topic 12.

### Use case 1: per-group metrics

```sql
SELECT
  u.name,
  COUNT(o.id)                AS order_count,
  COALESCE(SUM(o.total), 0)  AS lifetime_value,
  MAX(o.placed_at)           AS last_order
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
GROUP BY u.id, u.name
ORDER BY lifetime_value DESC;
```

**Explanation:** Each output row is one *user*, with their orders collapsed into counts and sums. Rule: every selected column is either aggregated or listed in `GROUP BY` — anything else is ambiguous (which order's `total` would `u.name`'s row show?) and the database rejects it. The LEFT JOIN + `COALESCE` keeps zero-order users in the report with `0` instead of dropping them (Topic 60) or showing `NULL`.

### Use case 2: WHERE vs HAVING

```sql
-- "Customers with 3+ paid orders this year":
SELECT user_id, COUNT(*) AS paid_orders
FROM orders
WHERE status = 'paid'                          -- row filter: BEFORE grouping
  AND placed_at >= '2026-01-01'
GROUP BY user_id
HAVING COUNT(*) >= 3                           -- group filter: AFTER aggregation
ORDER BY paid_orders DESC;
```

**Explanation:** `WHERE` discards non-paid orders before anything is counted; `HAVING` then discards *groups* whose count is too small. You can't put `COUNT(*) >= 3` in `WHERE` (nothing is counted yet) and shouldn't put `status = 'paid'` in `HAVING` (filtering rows late wastes work). The mental order of execution: `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY` — internalize it and every "why can't I use my alias here" confusion resolves.

---

## 62. NULL Semantics

### Definition

`NULL` means *unknown/absent* — and it's not a value, so it follows three-valued logic: any comparison with `NULL` yields neither true nor false but *unknown*, and `WHERE` keeps only definite-true rows. Mishandled NULLs cause silently wrong results rather than errors, which makes them the most dangerous footgun in SQL.

### Use case 1: the traps

```sql
SELECT * FROM users WHERE nickname = NULL;     -- ❌ matches NOTHING, ever
SELECT * FROM users WHERE nickname IS NULL;    -- ✅ the only correct check
SELECT * FROM users WHERE nickname IS NOT NULL;

-- The subtle one: NULL-safe inequality
SELECT * FROM users WHERE plan <> 'pro';
-- ⚠️ rows where plan IS NULL are NOT returned! (NULL <> 'pro' is unknown)
SELECT * FROM users WHERE plan <> 'pro' OR plan IS NULL;   -- ✅ what you meant

SELECT COUNT(*), COUNT(nickname) FROM users;
-- COUNT(*) counts rows; COUNT(nickname) counts only NON-NULL nicknames
```

**Explanation:** `= NULL` is the classic beginner bug (it's never true); `<> 'pro'` silently excluding NULLs is the classic *senior* bug — "everyone not on pro" quietly missed users with no plan at all. Aggregates skip NULLs (`AVG(score)` averages only the non-null scores), which is sometimes what you want and sometimes a silent data error. When a query's numbers look slightly off, audit the NULLs first.

### Use case 2: COALESCE — defaults at query time

```sql
SELECT
  name,
  COALESCE(nickname, name)        AS display_name,   -- first non-NULL argument
  COALESCE(discount, 0) * total   AS discount_amount -- NULL would poison the math
FROM users;
```

**Explanation:** `COALESCE(a, b, c)` returns the first non-NULL argument — SQL's `??` (Topic 3). Essential in arithmetic (`NULL * anything = NULL`, so an uncoalesced discount makes the whole expression NULL), in display fallbacks, and with LEFT JOIN results (Topic 61). The design-time complement: mark columns `NOT NULL` unless absence is genuinely meaningful, and you'll have far fewer of these to handle.

---

## 63. Transactions

### Definition

A **transaction** groups multiple statements into an all-or-nothing unit: `BEGIN` ... `COMMIT` (apply everything) or `ROLLBACK` (as if nothing happened). The classic guarantee set is ACID — for everyday work, the operative idea is **atomicity**: related writes either all succeed or all fail, never half.

### Use case 1: the canonical example — transfers

```sql
BEGIN;

UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

-- if anything failed (constraint, crash, deadlock) → automatic ROLLBACK
COMMIT;
```

**Explanation:** Without the transaction, a crash between the two UPDATEs destroys $100 — debited from one account, never credited to the other. Inside it, the intermediate state is never visible and never durable: other connections see either both changes or neither. Any multi-statement invariant — order + order_items, user + initial settings, deduct stock + create shipment — needs this.

### Use case 2: transactions from Node

```js
// node-postgres (pg) — the standard pattern:
const client = await pool.connect();
try {
  await client.query("BEGIN");

  const { rows: [order] } = await client.query(
    "INSERT INTO orders (user_id, total) VALUES ($1, $2) RETURNING id",
    [userId, total]
  );
  for (const item of items) {
    await client.query(
      "INSERT INTO order_items (order_id, product_id, qty) VALUES ($1, $2, $3)",
      [order.id, item.productId, item.qty]
    );
  }

  await client.query("COMMIT");
  return order.id;
} catch (err) {
  await client.query("ROLLBACK");       // undo EVERYTHING on any failure
  throw err;
} finally {
  client.release();                     // always return the connection to the pool
}
```

**Explanation:** The shape is `try { BEGIN ... COMMIT } catch { ROLLBACK; rethrow } finally { release }` — Topic 20's error-handling discipline applied to data integrity. Two details that matter: all statements must run on the *same client* (a pool hands different connections to different queries otherwise), and the connection must be released even on failure or the pool drains. ORMs and query builders wrap this pattern, but this is what they're doing.

---

## 64. Indexes & Query Performance

### Definition

An **index** is a sorted lookup structure (usually a B-tree) on one or more columns, letting the database find matching rows without scanning the whole table — turning O(n) scans into O(log n) lookups. Indexes cost write speed and storage, so you add them *where queries need them*. `EXPLAIN` shows the query plan — how the database actually executes your SQL.

### Use case 1: adding the index a query needs

```sql
-- This query is slow on a million-row table:
SELECT * FROM orders WHERE user_id = 42 ORDER BY placed_at DESC LIMIT 10;

EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 42;
-- → "Seq Scan on orders ..."        ← reading the ENTIRE table

CREATE INDEX idx_orders_user_placed ON orders (user_id, placed_at DESC);

-- → "Index Scan using idx_orders_user_placed"   ← direct lookup, milliseconds
```

**Explanation:** Primary keys and `UNIQUE` columns are indexed automatically — **foreign keys are not** (in Postgres), and FK columns are exactly what your JOINs and `WHERE user_id = ...` filters hit, making them the first thing to index. The composite index `(user_id, placed_at)` serves both the filter and the sort in one structure. Workflow: find the slow query, `EXPLAIN ANALYZE` it, look for `Seq Scan` on large tables, index the filtered/joined columns, confirm the plan changed.

### Use case 2: why not index everything — and writes that defeat indexes

```sql
-- Every index must be updated on EVERY INSERT/UPDATE/DELETE:
-- 8 indexes on a hot table ⇒ every write does 8 extra structure updates.

-- Patterns that CAN'T use a B-tree index:
SELECT * FROM users WHERE LOWER(email) = 'ada@example.com';   -- function on column
SELECT * FROM products WHERE name LIKE '%cable%';             -- leading wildcard

-- Fixes:
CREATE INDEX idx_users_email_lower ON users (LOWER(email));   -- expression index
-- (for fuzzy text search: a trigram or full-text index — engine-specific)
```

**Explanation:** Indexes trade write cost for read speed — on write-heavy tables, each extra index hurts. And an index on `email` is useless to `WHERE LOWER(email) = ...`: the index stores raw values, not transformed ones; either index the expression itself or normalize on write (store lowercased). Leading-wildcard `LIKE` can't use a sorted structure at all (you can't binary-search for "*contains* cable"). Reading `EXPLAIN` output before and after is the habit that separates guessing from engineering.

---

## 65. SQL from Node: Parameterized Queries & Injection

### Definition

**SQL injection** — attacker-controlled input spliced into query text — has been a top web vulnerability for 25 years. The complete defense is **parameterized queries**: SQL with placeholders (`$1`, `?`) and values sent *separately*, so the database treats input as pure data, never as SQL. Every driver and ORM supports this; string-building queries from user input is never acceptable.

### Use case 1: the vulnerability and the fix

```js
// ❌ INJECTABLE — never do this:
const rows = await pool.query(
  `SELECT * FROM users WHERE email = '${req.body.email}'`
);
// attacker sends:  ' OR '1'='1          → returns EVERY user
// or:              '; DROP TABLE users; --   → far worse

// ✅ parameterized — input can NEVER become SQL:
const { rows } = await pool.query(
  "SELECT * FROM users WHERE email = $1",
  [req.body.email]
);
```

**Explanation:** In the first version the input *is part of the program*. In the second, the query text and the values travel separately — `' OR '1'='1` is just a weird email string that matches nothing. This isn't a sanitization problem to solve with escaping or validation (those help, but miss cases); parameterization is structural and complete. Treat any string-interpolated query in review as a blocking bug.

### Use case 2: the full pattern — pool, helper, typed rows

```js
import pg from "pg";
const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });  // Topic 28

// a thin data-access layer — SQL lives here, not scattered through routes:
export async function findUserByEmail(email) {
  const { rows } = await pool.query(
    "SELECT id, name, email FROM users WHERE email = $1",
    [email]
  );
  return rows[0] ?? null;                      // undefined → explicit null
}

export async function createOrder(userId, total) {
  const { rows: [order] } = await pool.query(
    "INSERT INTO orders (user_id, total) VALUES ($1, $2) RETURNING id, placed_at",
    [userId, total]
  );
  return order;
}

// route handler (Topic 33) stays clean:
app.get("/api/users/by-email/:email", async (req, res) => {
  const user = await findUserByEmail(req.params.email);
  if (!user) return res.status(404).json({ error: "Not found" });
  res.json(user);
});
```

**Explanation:** A connection **pool** reuses connections across requests (opening one per query would crush the database). Wrapping queries in named functions gives routes a clean vocabulary (`findUserByEmail`) and concentrates all SQL in one reviewable layer — the same boundary discipline as Topic 45's schema validation, and where an ORM (Prisma, Drizzle) would slot in if you adopt one. Note dialect differences: Postgres uses `$1, $2`; MySQL/SQLite use `?`.

---

## Where to go from here

This completes the fullstack fundamentals. The stack connects end to end: a React form (48–50) submits to an Express route (32–33), which validates with Zod (45), runs a parameterized query in a transaction (63, 65), and returns JSON (15) that a discriminated-union state (39, 51) renders.

To cement it, **build one project that crosses every layer** — e.g., a task tracker:

1. Postgres schema with users, projects, tasks (57–58), proper indexes (64)
2. Express + TypeScript API with auth middleware, validation, transactions (32–35, 45, 63)
3. React frontend with forms, fetching, context for auth, custom hooks (46–55)

Then level up per layer: **Node** — worker threads, clustering, observability; **TypeScript** — mapped & conditional types, template literal types; **React** — React Query, routers, server components; **SQL** — window functions, CTE recursion, query tuning, migrations.

**Back to:** [Table of Contents](README.md)
