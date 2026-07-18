# General SWE Interview Questions — Fundamentals for CRUD Web Dev Roles

Language-agnostic questions that come up in fullstack/web interviews regardless of stack, with strong answer sketches. Treat the answers as scripts to *adapt*, not recite — interviewers probe follow-ups, so understand the why behind each. Cross-references point to tutorial parts where a topic is taught in depth.

---

## 1. HTTP & The Web (asked in nearly every web interview)

**Q: What happens when you type a URL and hit enter?**
The layered answer, brief at each layer: DNS resolves the hostname to an IP (cached at browser/OS/resolver levels) → TCP connection opens (TLS handshake if HTTPS — certificates verify the server's identity, then traffic is encrypted) → browser sends an HTTP request (method, path, headers) → server responds (status, headers, body) → browser parses HTML, discovers more resources (CSS/JS/images), fetches them, builds the DOM, runs JS, renders. Depth on any one layer is a follow-up; the skill is naming the layers in order without drowning in one.

**Q: Explain the main HTTP methods and when you'd use each.**
GET (read, no body, cacheable, *safe* — no side effects), POST (create / non-idempotent actions), PUT (full replace, idempotent), PATCH (partial update), DELETE (idempotent — deleting twice = same result). The follow-up they want: **idempotency** — same request repeated has the same effect. Matters because networks retry: a retried PUT is safe, a retried POST can double-charge, which is why payment APIs use idempotency keys.

**Q: Status codes — which ones do you actually use?**
200 OK · 201 Created (with a Location header) · 204 No Content (successful DELETE) · 400 Bad Request (validation) · 401 Unauthorized (who are you?) vs **403 Forbidden (I know who you are; you may not)** · 404 Not Found · 409 Conflict (duplicate/version clash) · 422 (semantic validation, some APIs) · 429 Too Many Requests (rate limit) · 500 (our fault) · 503 (temporarily down). The 401-vs-403 distinction is the classic checkpoint.

**Q: What makes an API "RESTful"? Design endpoints for a blog.**
Resources as nouns, methods as verbs, statelessness (each request self-contained):
`GET /posts` (list, with `?page=&limit=&sort=`) · `POST /posts` · `GET /posts/42` · `PATCH /posts/42` · `DELETE /posts/42` · nested: `GET /posts/42/comments`. Filtering/search via query params, plural nouns, no verbs in paths (`POST /posts/42/publish` is an acceptable pragmatic exception for true actions). Mention versioning (`/v1/`) and consistent error bodies — that's the senior layer.

**Q: Cookies vs localStorage vs sessionStorage — where do you put an auth token?**
Cookies: sent automatically with requests, can be `httpOnly` (JS can't read → XSS can't steal), `Secure`, `SameSite` (CSRF defense). localStorage: persistent, JS-readable (XSS-stealable), never auto-sent. The defensible answer: **httpOnly cookie for the session/refresh token; short-lived access token in memory** — and acknowledge the trade-off (cookies need CSRF thinking; localStorage needs XSS to be impossible, which you can't promise). (Part 15, Topic 91.)

**Q: What is CORS, really?**
A *browser* protection (same-origin policy) that the *server* selectively relaxes via headers. It protects users from malicious sites riding their credentials — it does not protect your API (curl ignores it; auth does that job). A "CORS error" is fixed in server config, never with browser hacks. Preflight OPTIONS requests happen for non-simple requests. (Topic 92 — the most misunderstood topic in web interviews.)

---

## 2. Databases & Data Modeling (the heart of CRUD roles)

**Q: What is normalization and when would you denormalize?**
Normalization = structuring tables so each fact lives once (no update anomalies): roughly, no repeating groups (1NF), non-key columns depend on the whole key (2NF) and on nothing *but* the key (3NF). Practical translation: "don't store the customer's name on every order row — reference the customer." Denormalize deliberately when read performance demands it (reporting tables, counter caches) and you accept the synchronization cost. The phrase to say: *normalize until it hurts, denormalize until it works — with evidence.* (Parts 9/18.)

**Q: SQL vs NoSQL — how do you choose?**
Default to relational for CRUD business data: ACID transactions, constraints enforcing invariants, ad-hoc querying, joins. Reach for NoSQL with a *specific* reason: document stores for genuinely flexible/nested shapes, key-value for cache-shaped access, wide-column/streams for massive write throughput. Red-flag answer to avoid: "NoSQL because it scales" — Postgres scales further than most products ever need. The senior note: the hard part of NoSQL is you must know your query patterns *up front* (you model around access, not around entities).

**Q: What's a transaction? What does ACID mean in practice?**
All-or-nothing grouping of statements. **A**tomic (all or none — the money transfer example), **C**onsistent (constraints hold before and after), **I**solated (concurrent transactions don't see each other's half-done work — isolation levels tune how strictly), **D**urable (committed = survives a crash). Have the transfer example and the Node/C# `try { BEGIN…COMMIT } catch { ROLLBACK }` shape ready. (Topics 63, 109.)

**Q: How do indexes work and what do they cost?**
A sorted structure (B-tree) on chosen columns: lookups go from full-table scan O(n) to O(log n). Costs: every write updates every index, plus storage. You index what you filter/join/sort on (FKs first — they're not auto-indexed in Postgres); you verify with `EXPLAIN`. Know why `LIKE '%term%'` and functions-on-columns defeat them. (Topics 64, 108.)

**Q: What's the N+1 problem?**
One query for N rows, then one more query *per row* for related data — 1+N round trips that an ORM's lazy loading hides. Detection: the same query repeated with different params in logs. Fixes: join/eager-load (`Include`, Prisma `include`), or batch with `IN` + reassemble in memory. Probably the single highest-yield database question in CRUD interviews. (Topics 108, 142.)

**Q: How do you paginate correctly?**
Offset pagination (`LIMIT 20 OFFSET 40`) is simple but degrades on deep pages and skips/duplicates rows when data changes mid-browse; always with a stable `ORDER BY` (unique tiebreaker). Keyset/cursor pagination (`WHERE id < $last ORDER BY id DESC LIMIT 20`) is stable and fast at any depth — the answer for infinite scroll and big tables. (Topic 56.)

**Q: A user reports a slow page. Walk me through your process.**
Reproduce → measure before guessing: is the time in the browser (devtools waterfall), the API (tracing/logs with timings), or the DB (slow-query log, `EXPLAIN`)? The usual suspects in order: N+1, missing index, fetching too much (no pagination/projection), then app code. Fix the measured thing, verify with the same measurement, add the missing monitoring. The discipline — measure, don't guess — *is* the answer. (Topics 108, 140.)

---

## 3. Security (every web role gets at least two of these)

**Q: Top web vulnerabilities you actively defend against?**
- **SQL injection** — parameterized queries, always; string-built SQL is a blocking review issue (Topic 65).
- **XSS** — never inject untrusted input as HTML (`textContent`/framework escaping; CSP as a backstop) (Topic 25).
- **CSRF** — SameSite cookies + anti-forgery tokens for cookie-auth'd state changes.
- **Broken auth/IDOR** — *authorization on every request*: `GET /orders/17` must check the order belongs to the caller, not just that they're logged in. IDOR is the most common real-world finding in CRUD apps.
- **Mass assignment** — bind/validate an allowlisted DTO, never spread raw request bodies into DB writes (Topic 92).
- **Secrets hygiene** — env/vault, never in code or logs.

**Q: How do you store passwords?**
Never encrypted (reversible) and never fast-hashed (SHA-256 — GPUs brute-force billions/sec). Slow, salted, adaptive hashing: bcrypt/argon2 with a tuned cost factor. Salts make identical passwords hash differently and kill rainbow tables. Compare on login with the library's compare function (constant-time). (Topic 91.)

**Q: Explain authentication vs authorization.**
AuthN: who are you (credentials → session/JWT). AuthZ: what may you do (roles/policies/ownership checks). Different failures: 401 vs 403. Systems commonly get AuthN right and AuthZ wrong (the IDOR point above).

**Q: How does HTTPS/TLS protect traffic — one level deep?**
Certificate proves server identity (signed by a CA the client trusts); handshake establishes a shared symmetric key (asymmetric crypto bootstraps it); traffic is then encrypted and tamper-evident. Defends against eavesdropping and man-in-the-middle. You don't need the cipher details — you need "identity, key exchange, then symmetric encryption."

---

## 4. Data Structures, Algorithms & Complexity (web-role calibrated)

**Q: Explain Big-O like I'm a junior — and why it matters in CRUD work.**
How cost grows with input size, worst-case, constants dropped. The web-job examples beat textbook ones: `array.includes` in a loop = O(n²) — a Set makes it O(n) (real PR feedback); a missing index = O(n) table scan vs O(log n) B-tree; N+1 = O(n) round trips where O(1) suffices. You rarely need exotic algorithms; you constantly need to *notice accidental quadratics*.

**Q: Hash map — how does it work, and what makes a good key?**
Hash the key → bucket index → resolve collisions (chaining) → average O(1) get/set, degrading if hashing is poor or load is high. Good key: stable, immutable, equality consistent with hash (mutate a key after insert and the entry is lost — the same contract as C#'s GetHashCode, Topic 124).

**Q: When would you use a queue vs a stack vs a set in real work?**
Queue: order-preserving work buffering (job queues, BFS, rate limiters). Stack: undo history, parsing/matching brackets, DFS, the call stack itself. Set: membership/dedup at O(1) (seen-IDs, permissions). Map ties them all: lookup tables by id (the keyBy pattern). Real-usage framing beats textbook definitions.

**Q: Typical live-coding exercises at this level (practice these shapes):**
- Frequency counting with a map (top-K words, anagram check)
- Two-pointer / sliding window on arrays-strings (dedupe sorted, longest substring)
- Group/aggregate a list of objects (groupBy — you've built it twice in the workbooks)
- Flatten/walk a nested structure (recursion — file tree totals, Topic 74)
- Implement debounce / memoize / a tiny event emitter (JS roles — Workbook 30)
- FizzBuzz-tier warmups exist; treat them as a chance to show clean naming + tests.
The grading bar at CRUD-role level is correct, readable, and *talks through trade-offs* — not leetcode-hard tricks.

---

## 5. Design Principles & Code Quality

**Q: Explain SOLID without buzzwording.**
- **S**ingle responsibility: a class/module has one reason to change ("parses config" and "sends email" don't share a file).
- **O**pen/closed: extend without modifying — the Catalog that takes any `ILibraryItem` (Workbook 36) never changes when Magazine arrives.
- **L**iskov: a subtype must honor the base's promises (if `Square extends Rectangle` breaks `setWidth`, the hierarchy is wrong).
- **I**nterface segregation: small focused interfaces beat one fat one (don't force a read-only consumer to see `Delete`).
- **D**ependency inversion: depend on abstractions; high-level policy doesn't import low-level detail — the entire DI story (Topic 129).
Tie each to something you've built; reciting definitions scores zero.

**Q: DRY — and when is repetition fine?**
Don't repeat *knowledge* (a business rule in two places will diverge). But duplication is cheaper than the wrong abstraction: two similar-looking code blocks that change for different reasons should stay separate. "Wait for the third occurrence before abstracting" is a defensible heuristic.

**Q: What makes code reviewable/maintainable to you?**
Names that say intent; functions that fit in your head; the unhappy paths handled visibly; tests that document behavior; no cleverness where boring works. And the process answer: small PRs — a 2,000-line PR gets rubber-stamped, a 200-line one gets reviewed.

**Q: Composition over inheritance — why is it the default advice?**
Inheritance couples you to a parent's every implementation detail and forces one rigid tree; composition assembles capabilities and swaps them freely (test fakes!). Inheritance earns its place for true is-a with shared workflow (template method) — rare. (Topics 81, 117.)

---

## 6. Architecture & System Design (CRUD-scale, not FAANG-scale)

**Q: Monolith vs microservices?**
The honest default: a **well-modularized monolith** — one deploy, in-process calls, one database with transactions, radically simpler ops. Microservices buy *independent deployment and scaling per team/domain* at the price of network failure modes, distributed data consistency, and observability overhead. Split when an actual pain (team contention, divergent scaling) demands it, along business-domain seams. "We'd start modular-monolith with clean module boundaries so extraction stays possible" is a strong answer.

**Q: Design a URL shortener / paste-bin (the classic warm-up).**
Walk the checklist: requirements & scale guess (reads ≫ writes) → API (`POST /links` → code, `GET /{code}` → 301) → data model (code, target, created, owner; code = base62 of an ID or random-with-collision-retry) → the read path is cache-friendly (cache code→URL; CDN even) → talk about hot keys, analytics as async events, expiry. They're grading structure and trade-off talk, not a perfect answer.

**Q: How would you add caching to a slow endpoint — and what goes wrong?**
Layers: HTTP caching (ETag/Cache-Control — the cheapest), CDN for anonymous content, app-level cache-aside (check → miss → load → store with TTL → *delete on write*). What goes wrong: **invalidation** (stale data after writes — hence delete-on-write), **stampedes** (hot key expires, everyone hits the DB — dedupe in-flight loads or stagger TTLs), and caching personalized data publicly (an incident classic). (Topics 94, 140.)

**Q: How do you make an endpoint handle 10× traffic?**
In order of leverage: measure first → fix the queries (indexes, N+1) → cache reads → make the app **stateless** and scale horizontally behind a load balancer (sessions/state to Redis — Topic 93) → queue the slow/async work (email, PDFs) instead of doing it in-request → only then talk about sharding/exotics. The ordering *is* the answer.

**Q: What is a message queue good for in a CRUD app?**
Decoupling (order service doesn't call email service), buffering spikes (queue absorbs bursts the DB can't), retries with dead-lettering for flaky steps, and fan-out (N consumers of one event). Costs: eventual consistency, duplicate delivery → **idempotent consumers**, harder debugging → correlation IDs. (Part 39 §3 if you did the Azure prep; the concepts are vendor-neutral.)

**Q: Stateless vs stateful services — why does everyone insist on stateless?**
Any instance can serve any request → trivial horizontal scaling, rolling deploys, crash-resilience. The litmus test: "does this work if the next request lands on a different machine?" In-memory sessions, local file uploads, and instance caches all fail it; Redis/object storage/shared DB fix it. (Topic 93.)

---

## 7. Testing & Quality (process depth, not framework trivia)

**Q: Describe your testing strategy for a typical web feature.**
The pyramid with reasons: many fast **unit** tests on pure logic (no I/O — milliseconds, run on every save); a solid layer of **integration** tests hitting the real route + real database (where binding/SQL/constraint bugs live — the layer with the best bug-per-test ratio for CRUD); a few **end-to-end** happy paths. Mock only what you don't own (email, payments) — never your own database in integration tests. (Topics 95, 105, 144–146.)

**Q: What makes a test good or bad?**
Good: tests *behavior* through the public surface, one logical assertion-idea, deterministic, fails with a readable message, survives refactors. Bad: asserts internals/implementation (breaks on every refactor), depends on test order or real time, sleeps, mocks so much it tests the mocks. "Tests are documentation that can't lie" is the framing.

**Q: A bug reached production despite tests. What do you do?**
Fix forward or roll back first (user impact decides) → **write the failing test that would have caught it** before/with the fix → root-cause beyond the line of code: was it a missing test layer, a gap in review, bad requirements? → small postmortem, blameless. Interviewers are listening for the regression-test reflex and the no-blame systems view.

**Q: What is TDD and do you practice it?**
Red-green-refactor: failing test → minimal pass → clean up. Honest, strong answer if you don't strictly: "test-*first* for bugfixes (the failing repro) and for pure logic with clear contracts; test-*alongside* for exploratory UI work — what's non-negotiable is that the tests exist and gate the merge."

---

## 8. Git & Collaboration

**Q: Your feature branch conflicts with main. Walk me through resolving it.**
Pull latest main → rebase (or merge) it into the branch → conflicts mark both versions; resolve by *understanding both changes* (not picking blindly) → run the tests → force-push-with-lease (rebase) or push (merge). Know your team's convention; explain rebase = replay commits for linear history vs merge = truthful but knotty graph.

**Q: merge vs rebase vs squash?**
Merge: preserves history exactly, adds merge commits. Rebase: rewrites your commits onto new base — linear, clean; never rebase shared branches. Squash-merge: PR becomes one commit on main — most teams' default because main reads as a feature changelog. Having a *preference with reasons* beats reciting all three.

**Q: A teammate's PR works but is hard to read. What do you do?**
Comment with questions, not verdicts ("what happens if items is empty?" beats "this is wrong"); distinguish blocking issues (correctness, security, tests) from preferences (style — which the linter should own anyway); suggest, don't demand, naming; approve with nits rather than gatekeeping perfection. They're testing whether you'll be pleasant *and* rigorous.

---

## 9. Debugging & Operations (the "production support" muscle)

**Q: An endpoint that worked yesterday returns 500s today. Go.**
What changed? — deploys, config, dependency versions, data shape, certificate/key expiry (the classics) → logs/error tracker for the actual exception (this is why structured logging and correlation IDs were worth it) → reproduce in staging if possible → if a recent deploy correlates, roll back first, diagnose after (user impact beats engineer curiosity) → fix + the regression test + the missing alert. Naming "what changed?" as the first question is the experienced move.

**Q: How do you debug something you can't reproduce locally?**
Widen the evidence: exact request payloads/headers from logs, the affected user/data characteristics (often it's *their data* — nulls, unicode, sheer size), environment diffs (prod config, data volume, concurrency). Add targeted structured logging around the suspect path and redeploy if needed. Race conditions and data-dependent bugs are the usual culprits for "works on my machine."

**Q: What do you monitor on a web app, minimally?**
The four golden-ish signals: error rate (5xxs, exceptions), latency (p95/p99, not averages — averages hide misery), traffic (requests/sec), saturation (CPU/memory/DB connections/queue depth). Plus uptime checks and *alerts tied to user impact*, not noise. Logs you can query (structured), traces across services if there are services.

---

## 10. Behavioral & Judgment (asked everywhere; prepare, don't improvise)

Have a 60–90-second STAR story for each — written down, said out loud once:

1. **Hardest bug you've fixed** — pick one with a real root cause and a prevention step.
2. **Disagreed with a technical decision** — show you argued with evidence, committed gracefully when overruled, and (ideally) the outcome taught something.
3. **A deadline at risk** — scope cut transparently, stakeholders told *early*; they hire for honesty under pressure, not heroics.
4. **Something you shipped that you later improved** — self-awareness about tech debt and the judgment of when to pay it down.
5. **Learned a technology quickly** — your method (build a small real thing, read the source/docs, find the load-bearing concepts), not just "I'm a fast learner."
6. **A mistake you made in production** — own it cleanly, what changed in your process after. Refusing to name one is a red flag; a thoughtful one is a green flag.

**Judgment one-liners worth having ready:**
- "When would you NOT write a test?" — throwaway spikes; but anything merged gets tests.
- "Perfect code or shipped code?" — shipped, with the risks named and the cleanup ticketed; perfection is a budget decision.
- "How do you estimate?" — break it down until pieces are 1–2 days, sum, add integration/unknowns buffer, and re-communicate when reality diverges — *early*.
- "What would you do in your first month here?" — read the code and the runbooks, ship something small end-to-end early, pair widely, write down what confused me (it's documentation gold while I'm still allowed to be confused).

---

## How to drill this file

1. **Out loud, not in your head** — answers that exist only as recognition collapse under follow-ups. One pass: read the Q, answer aloud, *then* read the sketch.
2. Mark the ones where your answer had no concrete example — attach one from your history or from the workbooks (Parts 30/32/34/36/38 gave you real artifacts to cite: "I built a cache with TTL and injectable time, so testing it meant time-traveling a fake clock…").
3. The five highest-frequency items across all CRUD interviews, if you drill nothing else: **N+1 (§2) · auth vs authz + password storage (§3) · the testing pyramid with reasons (§7) · "walk me through debugging a 500" (§9) · idempotency (§1/§6).**

*Companion files: [39](39-interview-prep-dotnet-react-azure.md) for the stack-specific JD prep; drills 29/31/33/35/37 for language-level rapid fire.*
