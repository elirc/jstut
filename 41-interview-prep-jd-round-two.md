# Interview Prep, Round Two — Same JD, Other Angles

Second pass over the .NET/C#/React/Azure-serverless JD, deliberately repeating [file 39](39-interview-prep-dotnet-react-azure.md) in different formats: **spoken model answers** (memorize the shape, not the words), a **flashcard deck**, **whiteboard scenarios**, **spot-the-flaw drills**, and a **cram card** for the night before.

---

## 1. Spoken Model Answers (60–90 seconds each, first person — say them out loud)

These are scripts for the questions this JD makes near-certain. Practice until you can deliver each naturally with your own examples swapped in.

### "Walk me through a fullstack feature you'd build with this stack."

> "Say the feature is order submission. On the React side I'd build a controlled form with client-side validation, posting to the API through a small typed fetch wrapper — loading, success, and error modeled as explicit states so the UI can't show impossible combinations. The API is ASP.NET Core: a minimal endpoint that validates the DTO, writes the order inside a transaction, and — this is the key architectural choice — *publishes* an order-placed message to Service Bus rather than doing everything inline. The user gets their 201 immediately. Payment, inventory, and the confirmation email are each their own Azure Function consuming that message, with independent retries and a dead-letter queue for poison messages. Each consumer is idempotent because Service Bus is at-least-once delivery. Tests at three levels: unit tests on the domain rules, integration tests through WebApplicationFactory with a real database, and Testing Library tests on the form. The whole thing ships through a pipeline that gates merge on build plus tests."

*Why this answer works: it touches every JD line — React, .NET, serverless, event-driven, testing — in one coherent story, and it volunteers the two senior keywords (idempotency, dead-lettering) before being asked.*

### "Why event-driven? Sell me on it — then tell me the catch."

> "Two reasons: latency and resilience. The user only waits for the essential write — everything slow or flaky happens async with its own retry policy, so an email provider outage doesn't fail checkouts. And queues absorb spikes — Black Friday traffic buffers instead of timing out. The catch is real, though: you trade simplicity for it. Debugging now spans hops, so correlation IDs and distributed tracing aren't optional. Consumers run at-least-once, so every handler must be idempotent. And the business has to accept eventual consistency — the confirmation email arrives seconds after the order, and someone has to explain to the product owner why that's fine. I'd only introduce a queue where there's an actual async-shaped problem; a queue between two things that need a synchronous answer is just added failure modes."

### "Azure Functions vs an App Service API — when each?"

> "Functions when the work is event-shaped or spiky: queue consumers, timers, blob-triggered processing, webhooks — things that scale to zero between bursts and where per-execution billing wins. A regular ASP.NET Core API on App Service when I have a cohesive REST surface with steady traffic — the pipeline, middleware, and local dev story are smoother, and there are no cold starts. In practice this JD's architecture is both: the API fronts the React app, Functions consume the events behind it. If an HTTP Function is latency-sensitive, I'd flag cold starts and either go Premium plan or accept App Service."

### "How do the React app and the API actually talk, securely?"

> "JSON over HTTPS, with three things configured deliberately. CORS: the API allows exactly the SPA's origin — and I'd mention CORS protects the *user's browser session*, not the API; auth does that. Auth: short-lived JWT access tokens, with the refresh token in an httpOnly SameSite cookie so XSS can't read it — not localStorage. And on every request the API does authorization, not just authentication: `GET /orders/17` checks the order *belongs to the caller*. On the React side the fetch wrapper handles 401-refresh-retry once, attaches the token, and surfaces errors as typed results the components can render."

### "A Function keeps failing in production. What happens, and what do you do?"

> "Mechanically: Service Bus redelivers — by default about ten attempts — and then moves the message to the dead-letter queue, which is exactly what should happen; a poison message must not block the queue. My response: App Insights first — the exception, which messages, when it started, and what changed around then, because 'what changed' is usually the answer. If it's a bad deploy, roll back first, diagnose after. If it's a data-shaped poison message, fix the handler's handling of that shape, add the regression test, then *replay the dead-lettered messages* — that's the whole point of the DLQ. And afterwards: an alert on DLQ depth if we didn't have one, because users shouldn't be the monitoring."

### "What does your CI/CD look like, end to end?"

> "Short-lived branches off main, PR with required review plus a pipeline gate: restore, build, unit and integration tests for the API; npm ci, tests, and build for the React app. Squash-merge keeps main readable, and main is always deployable. The release stages deploy to staging automatically, prod behind an environment approval. Zero-downtime via deployment slots — deploy to the staging slot, warm it, swap. Database changes ride separately as migrations, written backward-compatible — expand, migrate, contract — so old and new code coexist during the deploy. Secrets come from Key Vault through managed identity; nothing sensitive in YAML."

### "How do you use Copilot — really?"

> "It's a velocity tool with a review obligation. It's genuinely fast for boilerplate — DTOs, test scaffolds, pipeline YAML, KQL queries I'd otherwise look up. My rule is that I write the contract first — signature and a sentence of intent — let it draft, and then I write the edge-case tests myself, because if I can't write the test I didn't understand the code well enough to accept it. I don't trust it unreviewed on security-sensitive or concurrent code; it produces confident, silently-wrong code in exactly the places that matter most. Net effect honestly: it makes the cheap parts cheaper, which leaves more budget for the parts that need a human."

### "Tell me about translating a vague requirement." *(have YOUR story; this is the shape)*

> "[Situation: the ask, in its original vague form.] My first move was concrete examples — I asked the SME to walk me through last week's actual worst case, which surfaced two requirements nobody had said out loud. I wrote those up as acceptance criteria and got a yes on the *words* before writing code. Then I demoed an ugly version inside the first week — the feedback changed the design while it was still cheap to change. [Result, with a number.] The habit I took away: the spec isn't what's written, it's what the example walkthrough reveals."

---

## 2. Flashcard Deck — Azure, Serverless, Pipeline Facts

Cover the right column. These are the facts §1's stories rest on.

**Serverless / Functions**

| Q | A |
|---|---|
| What starts a Function? | Its single **trigger**: HTTP, queue/topic, timer (cron), blob, Event Grid… |
| Trigger vs binding? | Trigger fires the function (one per function); input/output **bindings** declaratively wire data in/out (return-to-queue, blob-as-parameter) |
| Cold start — what and when it hurts? | First spin-up after idle (hundreds of ms–seconds, Consumption plan); irrelevant for queue work, painful for latency-sensitive HTTP |
| The three hosting plans? | Consumption (scale-to-zero, per-execution billing, cold starts) · Premium (pre-warmed, VNet) · Dedicated/App Service (always-on) |
| Why must Functions be stateless? | Instances scale out and die at will — state lives in Storage/Cosmos/Redis, never in memory |
| Why must queue consumers be idempotent? | At-least-once delivery — duplicates WILL happen; design so a repeat is harmless (upsert by message id) |
| Failing queue-triggered function — sequence? | Retry (≈10 attempts default) → message moves to **dead-letter queue** → inspect, fix, replay |
| Durable Functions solve…? | Multi-step stateful workflows serverlessly: fan-out/fan-in, waits, sagas; orchestrator code must be deterministic (it replays) |
| Logic Apps vs Functions? | Low-code connector workflows (SaaS glue, approvals) vs real code; they compose — neither replaces the other |
| Where do secrets live? | Key Vault, accessed via **Managed Identity** — no credentials in config at all |

**Messaging**

| Q | A |
|---|---|
| Service Bus is for…? | **Commands/work** — queues (one consumer) and topics (pub-sub), ordering, transactions, DLQ; someone must process it |
| Event Grid is for…? | **Facts/notifications** — lightweight push routing, native Azure resource events; zero-or-many reactors |
| Event Hubs is for…? | **Streams** — telemetry firehose, partitioned log, replay by offset (Kafka-shaped) |
| One-line chooser? | Command → Service Bus · fact → Event Grid · stream → Event Hubs |
| Queue vs topic? | Queue: each message to ONE consumer (work distribution). Topic: each message to EVERY subscription (fan-out) |
| What's backpressure in this picture? | The queue absorbing producer bursts faster than consumers drain — the buffer is the feature |
| Eventual consistency — the sentence for a PM? | "The order is guaranteed; the email follows seconds later — we traded instant side-effects for never losing one" |

**Pipeline / DevOps**

| Q | A |
|---|---|
| CI vs CD in one line each? | CI: every push builds + tests automatically. CD: deployment is an automated pipeline (delivery = push-button, deployment = automatic) |
| The PR gate contains? | Build + unit/integration tests + lint, required reviewer(s) — enforced by branch policy |
| Zero-downtime deploy on Azure? | Deployment slots: deploy to staging slot, warm, **swap**; DB changes expand–migrate–contract so both code versions coexist |
| Where do pipeline secrets come from? | Variable groups backed by Key Vault / workload identity — never literals in YAML |
| Squash-merge — why default? | Main reads as one commit per feature; clean changelog, easy reverts |
| App Insights gives you? | Requests/failures/durations, auto-instrumented dependencies, exceptions, custom events, **distributed tracing**, KQL queries |
| The four signals to monitor? | Error rate, latency (p95/p99!), traffic, saturation — alert on user impact |

---

## 3. Whiteboard Scenarios (talk through these against a wall or a friend)

### Scenario A — "Design the order flow" (the JD's architecture as an exercise)

Draw and narrate, in this order:
1. **Boxes:** React SPA → API (App Service) → SQL. Then the upgrade: API also → Service Bus queue → three Functions (payment, inventory, email), email Function → SendGrid; everything → App Insights.
2. **Walk one request through:** validate → transaction: insert order + outbox row → 201 → dispatcher publishes → consumers fire independently.
3. **Volunteer the failure modes before being asked:** payment Function dies → retries → DLQ → alert + replay; duplicate delivery → idempotent by order id; spike → queue depth grows, consumers scale out; tracing → correlation id from the SPA's request flows through every hop.
4. **Name the trade-off you accepted:** the email is eventually consistent; the *order itself* is not — the transactional outbox is what guarantees the message isn't lost between the DB write and the publish.

### Scenario B — "The page is slow" (their stack, your diagnosis)

Narrate the descent: App Insights → which operation, is the time in dependencies or code? → If SQL: the two usual CRUD suspects — N+1 from lazy navigation (fix: `Include`/projection) or a missing index (verify with the query plan; FKs aren't auto-indexed). → If the API is fine but the page is slow: React profiler — unkeyed lists re-rendering, an unmemoized context, or simply fetching too much (paginate). → State the discipline: *measure at each layer before touching code; fix the measured thing; re-measure.*

### Scenario C — "Two teams, one frontend" (the micro-frontend probe)

Position first: "below several teams, a modular single React app with route-based code splitting gets the benefits without the costs." Then show you know the real thing: route-level split behind a shell (simplest), or module federation for runtime composition — with the costs named: design-system discipline, duplicated dependencies, shared auth via the shell, integration testing across boundaries. Close with the criterion: *independent deployment per team is the only reason strong enough.*

---

## 4. Spot the Flaw — JD-Stack Edition

Find the problem, then check. (Answers below.)

```text
① The checkout endpoint: validate → charge payment via HTTP → insert order
   → publish event → send email → return 201.  (~4s p95)

② A queue-triggered Function inserts a row per message.
   Duplicate rows appear in production, maybe one in a thousand messages.

③ An HTTP Function backing a search box. Users complain the FIRST search
   of the morning takes 6 seconds; the rest are instant.

④ The team's pipeline: build → deploy to prod → run tests.

⑤ appsettings.json, committed: "ServiceBus": "Endpoint=sb://...;SharedAccessKey=tH3s3cr3t..."

⑥ A Function App stores a "processed message IDs" HashSet in a static field
   to dedupe deliveries.

⑦ React: the SPA stores the JWT in localStorage "so it survives refresh,"
   reads it in a fetch wrapper.

⑧ After a deploy, orders write fine but the confirmation Functions never fire.
   The dispatcher BackgroundService logged one exception at startup, then nothing.
```

**Answers:**
① Everything is serial and in-request — payment and email belong behind the queue; the user should wait only for validate + insert (+ outbox). This is the JD's architecture stated as a bug.
② At-least-once delivery; the consumer isn't idempotent. Upsert keyed by message/order id (or a processed-ids table with a unique constraint).
③ Cold start on the Consumption plan after overnight idle. Premium plan / pre-warmed instances, or front it with the always-on API.
④ Tests after prod deploy = prod is the test environment. Tests gate the *merge*; staging precedes prod; prod sits behind approval.
⑤ A live secret in source control — rotate it *now* (it's in git history forever), move to Key Vault + Managed Identity.
⑥ Static state on serverless: instances scale out (each has its own HashSet) and recycle (it vanishes). Dedup state must be external — and the unique-constraint upsert is simpler anyway.
⑦ localStorage is XSS-readable. Refresh token in an httpOnly cookie; access token in memory; survive refresh via the refresh flow, not persistence.
⑧ The background loop died silently — an escaped exception ends `ExecuteAsync` and nothing restarts it. Catch-log-continue inside the loop; alert on outbox depth so silence is visible.

---

## 5. The Cram Card (night before — one screen)

```text
THE STORY YOU'RE SELLING
  React (typed states, controlled forms) → ASP.NET Core API (validate,
  transact, publish) → Service Bus → idempotent Functions w/ retries + DLQ
  → App Insights tracing end to end. Shipped via PR-gated pipeline,
  slots for zero-downtime, Key Vault for secrets.

SAY UNPROMPTED (the senior markers)
  idempotent consumers · dead-letter + replay · correlation IDs ·
  cold starts & plan choice · transactional outbox · expand–migrate–contract ·
  measure before optimizing · authorization on every request (not just authn)

THE FIVE DISCRIMINATOR FACTS
  1. At-least-once ⇒ duplicates are normal ⇒ handlers idempotent
  2. Command→Service Bus · fact→Event Grid · stream→Event Hubs
  3. Singleton/Scoped/Transient + captive dependency (DbContext is scoped)
  4. .Result blocks threads ⇒ async all the way; WhenAll for parallel
  5. React: new reference or no re-render; keys = identity; effects clean up

YOUR FIVE STORIES (one line each to jog memory)
  vague requirement → ______ · prod incident → ______ · review that
  mattered → ______ · trade-off decision → ______ · deadline scope-cut → ______

ASK THEM
  event backbone + its pain point? · PR-to-prod path and duration? ·
  how are the micro-apps split and what has it cost? · what's on-call like? ·
  where has Copilot helped vs created review burden?
```

---

## 6. Self-Test — Ten Questions, No Notes

Answer aloud; each should take under a minute. Re-study anything that stalls.

1. Why does the checkout endpoint publish to a queue instead of sending the email itself? *(three distinct reasons)*
2. A message is delivered twice. Why is that normal, and what makes it harmless?
3. Walk the lifecycle of a message whose handler always throws.
4. When is a cold start acceptable and when isn't it — and what are the two fixes?
5. Service Bus vs Event Grid in two sentences.
6. What gates a PR, and what happens between merge and production?
7. How do schema changes deploy without downtime?
8. Where does the React app keep its tokens, and why not localStorage?
9. One user action spans the SPA, the API, a queue, and two Functions. How do you see its whole journey?
10. What's your Copilot rule, in one sentence?

*(Every answer is in §1–§2 of this file and §2–5 of [file 39](39-interview-prep-dotnet-react-azure.md). If #1–3 aren't automatic yet, they're the ones to drill — idempotency and the DLQ lifecycle are this JD's favorite follow-up chain.)*

---

*Round one: [39-interview-prep-dotnet-react-azure.md](39-interview-prep-dotnet-react-azure.md) (gap analysis, teaching, question bank, 7-day plan). General fundamentals: [40](40-general-swe-interview-questions.md). Language rapid-fire: drills 33/35/37.*
