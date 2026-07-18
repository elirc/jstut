# Part 15 — Advanced Node.js

Companion to [Part 6](06-node-fundamentals.md). The backend topics every mid-senior interview touches: auth, security, scaling, caching, and testing.

---

## 91. Authentication: Sessions vs JWT

### Definition

Two dominant models for "who is making this request?". **Server sessions**: login creates a server-side session record; the client holds only an opaque session ID in a cookie. **JWT (JSON Web Token)**: login issues a signed token containing the user's claims; the server verifies the *signature* on each request — no session storage. Passwords are never stored — only slow, salted hashes (bcrypt/argon2). "Sessions vs JWT — trade-offs?" is a top-five backend interview question.

### Use case 1: password handling and login (the part everyone gets asked)

```js
import bcrypt from "bcrypt";
import jwt from "jsonwebtoken";

// Registration — hash, never store the password:
app.post("/api/register", async (req, res) => {
  const hash = await bcrypt.hash(req.body.password, 12);   // 12 = cost factor (slow!)
  const user = await createUser(req.body.email, hash);
  res.status(201).json({ id: user.id });
});

// Login — compare against the hash, issue credentials:
app.post("/api/login", async (req, res) => {
  const user = await findUserByEmail(req.body.email);
  const ok = user && await bcrypt.compare(req.body.password, user.password_hash);
  if (!ok) return res.status(401).json({ error: "Invalid credentials" });  // same
                                              // message for both cases — don't
                                              // reveal whether the email exists
  const token = jwt.sign(
    { sub: user.id, role: user.role },        // claims — NEVER secrets, it's
    process.env.JWT_SECRET,                   // base64-encoded, not encrypted!
    { expiresIn: "15m" }
  );
  res.json({ token });
});
```

**Explanation:** bcrypt is deliberately slow and salted — brute-forcing a leaked hash table becomes impractical, and identical passwords get different hashes. Fast hashes (SHA-256) are *wrong* for passwords; saying why (GPUs hash billions/sec) is the interview point. A JWT's payload is readable by anyone (`atob` it) — the signature proves *integrity*, not secrecy. Short expiry limits the damage of a stolen token.

### Use case 2: protecting routes, and the trade-off discussion

```js
function requireAuth(req, res, next) {                 // Topic 33's middleware
  const token = req.headers.authorization?.replace("Bearer ", "");
  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);  // throws if invalid/expired
    next();
  } catch {
    res.status(401).json({ error: "Invalid or expired token" });
  }
}
app.get("/api/me", requireAuth, (req, res) => res.json({ id: req.user.sub }));
```

```text
The trade-off table interviewers want:

Sessions: revocable instantly (delete the record) · server lookup per request
          · needs shared session store across instances (Redis)
JWT:      stateless, scales horizontally for free · CANNOT be revoked before
          expiry · token theft is worse · payload size rides every request

Standard production compromise: short-lived JWT access token (≈15 min)
+ long-lived refresh token stored in an httpOnly, Secure, SameSite cookie
(JS can't read it → XSS can't steal it). Refresh endpoint rotates tokens.
```

**Explanation:** Neither model "wins" — sessions trade a per-request store lookup for instant revocation; JWTs trade revocation for statelessness. The access+refresh hybrid is what real systems deploy and what a senior answer describes unprompted: the short window bounds stolen-token damage, the httpOnly cookie keeps the refresh token out of JavaScript's (and therefore XSS's) reach, and rotation detects reuse.

---

## 92. API Security Essentials

### Definition

The baseline checklist for any exposed API: **CORS** configured deliberately (not `*` with credentials), **rate limiting** (brute force / abuse), **input validation on every boundary** (Topic 45), security headers (helmet), and parameterized queries (Topic 65). Interviewers probe these via "how would you secure this endpoint?" — they expect the checklist plus an explanation of *what attack* each item stops.

### Use case 1: CORS — what it is and isn't

```js
import cors from "cors";

app.use(cors({
  origin: ["https://app.example.com"],     // exactly who may call from a browser
  credentials: true,                       // allow cookies — incompatible with "*"
}));
```

```text
What CORS actually is (the interview understanding):
- Browsers BLOCK reading cross-origin responses by default (same-origin policy).
- CORS headers are the SERVER granting exceptions to browsers.
- It protects USERS (their cookies being ridden by evil sites),
  not your API — curl ignores CORS entirely. Auth protects the API.
- "CORS error" in the console = the SERVER didn't grant your origin;
  the fix is server config, never a browser hack.
- Non-simple requests (JSON POST, auth headers) trigger an OPTIONS
  "preflight" first — that's the mystery OPTIONS in your access logs.
```

**Explanation:** CORS is the most-misunderstood topic in frontend/backend interviews. The key reframe: it's a *browser* enforcement that the *server* relaxes — not a security wall around your API (attackers don't use browsers). `origin: "*"` is fine for a public read-only API but forbidden with `credentials: true` — the browser itself refuses that combination because it would let any site ride users' cookies.

### Use case 2: rate limiting, headers, and validation in one stack

```js
import helmet from "helmet";
import rateLimit from "express-rate-limit";

app.use(helmet());                          // sane security headers in one line

app.use("/api/login", rateLimit({           // tightest where attacks aim:
  windowMs: 15 * 60 * 1000,
  limit: 10,                                // 10 attempts / 15 min / IP
  message: { error: "Too many attempts, try later" },
}));

app.post("/api/users", (req, res) => {
  const parsed = CreateUserSchema.safeParse(req.body);   // Zod (Topic 45)
  if (!parsed.success) {
    return res.status(400).json({ error: parsed.error.flatten() });
  }
  // parsed.data is now typed AND validated — mass-assignment safe:
  createUser(parsed.data);                  // only schema fields pass through —
});                                         // req.body.role = "admin" is dropped
```

**Explanation:** Each line answers an attack: helmet's headers mitigate clickjacking/MIME-sniffing classes; rate limiting on auth endpoints blunts credential stuffing; schema validation stops both garbage data and **mass assignment** (an attacker adding `"role": "admin"` to the JSON body — if you spread `req.body` into your DB call, you just promoted them). The principle to state in interviews: *validate allowlists at every trust boundary; never pass raw client input onward.* (In production, rate-limit state lives in Redis so it works across instances — see Topic 93.)

---

## 93. Scaling Node: Cluster, Worker Threads & Statelessness

### Definition

One Node process uses one CPU core (Topic 21). Scaling has two axes: **cluster mode** (run N processes, one per core, sharing the port) for *throughput*, and **worker_threads** for *CPU-bound tasks inside* a process. Both — and load-balanced multi-machine deployment — only work if the app is **stateless**: no user data held in process memory. This is the standard "how does Node scale if it's single-threaded?" interview question.

### Use case 1: clustering — all the cores

```js
import cluster from "node:cluster";
import os from "node:os";

if (cluster.isPrimary) {
  for (let i = 0; i < os.availableParallelism(); i++) cluster.fork();
  cluster.on("exit", (worker) => {
    console.error(`Worker ${worker.process.pid} died — restarting`);
    cluster.fork();                          // self-healing
  });
} else {
  startExpressServer();                      // each worker = full server, shared port
}
// In practice: PM2 (`pm2 start app.js -i max`) or container orchestration
// (one process per container, k8s scales replicas) does this for you.
```

**Explanation:** The primary process forks workers that *share the listening socket*; the OS distributes connections. An 8-core box goes from ~12% utilization to full. The auto-restart on `exit` doubles as crash resilience. The crucial consequence: workers share **nothing** — which forces the statelessness discussed in use case 2, and is why the modern answer is often "one process per container, scale replicas" — same model, orchestrated differently.

### Use case 2: statelessness — the rule that makes scaling possible

```js
// ❌ in-memory state breaks the moment there are 2 processes:
const sessions = new Map();                  // user logs in on worker 1…
const rateLimits = new Map();                // …next request hits worker 3: logged out
let cachedReport = null;                     // 8 workers = 8 stale copies

// ✅ shared state lives OUTSIDE the process:
import { Redis } from "ioredis";
const redis = new Redis(process.env.REDIS_URL);

await redis.set(`session:${sid}`, JSON.stringify(data), "EX", 3600);
const hits = await redis.incr(`rl:${ip}`);            // atomic across ALL workers
if (hits === 1) await redis.expire(`rl:${ip}`, 900);

// CPU-heavy work inside a request — worker_threads, not the event loop:
import { Worker } from "node:worker_threads";
const result = await runInWorker("./pdf-worker.js", reportData);
```

**Explanation:** Every `Map`, variable, or singleton holding per-user data is a bug at >1 process: requests load-balance across workers that don't share memory. Sessions, rate limits, caches, locks → Redis (or the database); uploaded files → object storage; sticky sessions are a crutch, not a fix. The litmus question to ask of any design: *"does this still work if the next request lands on a different machine?"* Worker threads remain the answer for CPU-bound work (Topic 34) — cluster scales request handling, threads offload computation; they solve different problems.

---

## 94. Caching Strategies

### Definition

Caching trades freshness for speed and load at three layers: **in-process** (a Map — fastest, per-instance, evaporates on restart), **distributed** (Redis — shared across instances), and **HTTP** (the client/CDN caches the response — your server isn't hit at all). The two famous hard problems: cache *invalidation* (when to evict) and cache *stampedes* (everyone misses at once).

### Use case 1: cache-aside with Redis — the standard pattern

```js
async function getProduct(id) {
  const key = `product:${id}`;

  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);              // hit — skip the DB

  const product = await db.getProduct(id);            // miss — load…
  await redis.set(key, JSON.stringify(product), "EX", 300);   // …store with TTL
  return product;
}

async function updateProduct(id, changes) {
  const product = await db.updateProduct(id, changes);
  await redis.del(`product:${id}`);                   // INVALIDATE on write
  return product;
}
```

**Explanation:** Cache-aside (lazy loading) is the default pattern: read-through on miss, TTL as a safety net, explicit deletion on write so updates appear immediately. Delete rather than update the cache on writes — it's simpler and avoids races between concurrent writers. Interview follow-ups to be ready for: the **stampede** (a hot key expires, 500 requests miss simultaneously and all hit the DB — fix with in-flight deduplication, Topic 87, or staggered TTLs) and *what's cacheable* (read-heavy, tolerates staleness: product pages yes, account balances no).

### Use case 2: HTTP caching — the cache you don't operate

```js
// Immutable assets (hashed filenames): cache forever
app.use("/assets", express.static("dist/assets", {
  immutable: true, maxAge: "1y",       // Cache-Control: max-age=31536000, immutable
}));

// API responses: validate with ETag
app.get("/api/products/:id", async (req, res) => {
  const product = await getProduct(req.params.id);
  const etag = `"v${product.version}"`;

  if (req.headers["if-none-match"] === etag) {
    return res.status(304).end();      // unchanged — empty response, client
  }                                    // uses its cached copy
  res.set({ ETag: etag, "Cache-Control": "private, max-age=0, must-revalidate" });
  res.json(product);
});
```

**Explanation:** The best request is one your server barely processes. The two regimes: *fingerprinted static assets* (the filename changes when content changes, so cache forever — every bundler does this) and *validated API responses* (client always asks, but an ETag match returns a body-less 304). Know the `Cache-Control` vocabulary for interviews: `public`/`private` (may a CDN store it?), `max-age`, `no-cache` (store but revalidate) vs `no-store` (never store — sensitive data).

---

## 95. Testing Node Services

### Definition

The backend testing pyramid: **unit tests** for pure logic (fast, no I/O), **integration tests** for routes + database together (the highest-value layer for APIs), and a few **end-to-end** flows. Key tools/ideas: `supertest` (drive Express in-process — no port needed), test isolation via per-test transactions or truncation, and mocking *external* services only — not your own database.

### Use case 1: route tests with supertest

```js
import request from "supertest";
import { test, before, after } from "node:test";
import assert from "node:assert/strict";
import { app } from "../src/app.js";        // export the app WITHOUT .listen()

test("POST /api/users creates a user", async () => {
  const res = await request(app)
    .post("/api/users")
    .send({ email: "ada@example.com", name: "Ada" })
    .expect(201);

  assert.equal(res.body.email, "ada@example.com");
  assert.ok(res.body.id);
});

test("POST /api/users rejects bad input", async () => {
  const res = await request(app).post("/api/users").send({ email: "nope" }).expect(400);
  assert.match(res.body.error, /email/i);
});

test("GET /api/me requires auth", async () => {
  await request(app).get("/api/me").expect(401);
});
```

**Explanation:** `supertest` invokes the Express app directly — full middleware chain, routing, validation, and serialization tested together, no server process. Structural prerequisite: export `app` separately from the `listen()` call so tests can import it. The three tests shown are the minimum trio per endpoint: happy path, validation failure, auth failure — the cases interviewers ask you to enumerate.

### Use case 2: isolation and mocking the right things

```js
import { beforeEach, mock } from "node:test";

// DB isolation — every test starts clean:
beforeEach(async () => {
  await db.query("TRUNCATE users, orders RESTART IDENTITY CASCADE");
  await seedTestData();
});
// (faster alternative: BEGIN before each test, ROLLBACK after — Topic 63)

// Mock EXTERNAL services — never let tests email people or charge cards:
test("signup sends a welcome email", async (t) => {
  const sendEmail = mock.method(emailService, "send", async () => ({ ok: true }));

  await request(app).post("/api/signup").send(validUser).expect(201);

  assert.equal(sendEmail.mock.callCount(), 1);
  assert.equal(sendEmail.mock.calls[0].arguments[0].template, "welcome");
});
```

**Explanation:** Tests that depend on leftover state from earlier tests pass alone and fail in suites — truncate-or-rollback per test eliminates the ordering dependency. The mocking boundary is the judgment call interviews probe: mock what you don't own or can't run locally (email, payments, third-party APIs) and assert *how it was called*; do **not** mock your own database in integration tests — a real (containerized) Postgres catches the SQL, constraint, and serialization bugs that mocks happily wave through, which is precisely the point of the integration layer.

---

**Next:** [Part 16 — Advanced TypeScript](16-advanced-typescript.md) · **Back to:** [Table of Contents](README.md)
