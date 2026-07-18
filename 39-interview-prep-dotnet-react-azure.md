# Interview Prep — Fullstack .NET/React Engineer with Azure Serverless

Targeted prep for this job description: **.NET Core/C# + React fullstack, Azure cloud-native (serverless, event-driven), CI/CD, Agile, AI-assisted development, micro-frontends (preferred).** This file maps the JD to what you've already studied, teaches the gaps, and arms you with likely questions, strong answers, and stories.

---

## 1. JD Decoded — What Each Line Means They'll Ask About

| JD line | What the interview will actually probe | Where you've prepped it |
|---|---|---|
| "full stack applications using .NET Core, C#, and React" | C# language depth, ASP.NET Core API design, React state/hooks, how the two halves talk (JSON, CORS, auth) | Parts 8/17 (React), 19–22 (C#/.NET), 23 |
| "Agile sprint cycles" | Ceremonies vocabulary, estimating, working with incomplete requirements, definition of done | §6 below |
| "cloud-native solutions on Azure… serverless and event-driven" | Azure Functions (triggers/bindings), Service Bus vs Event Grid, durable workflows, cold starts, idempotency | §2–3 below — **the main gap, study hardest** |
| "GitHub Copilot or equivalent AI tools" | Your actual workflow with AI tools, where they help/fail, how you verify output | §7 below |
| "Translate business requirements… with subject matter experts" | A story where you turned vague asks into shipped software; clarifying-question instincts | §8 (behavioral) |
| "peer code review, technical documentation (ADRs, API specs)" | What you look for in review; have you written an ADR/OpenAPI spec | §6 + Topic 150 (OpenAPI) |
| "testing, performance monitoring, production issue resolution" | Test pyramid, App Insights/observability, a war story with a root cause | Parts 15/23 tests, Topic 140, §5 |
| "CI/CD pipelines, Git, Azure DevOps" | Pipeline stages, build vs release, branching strategy, PR flow | §4 below |
| Preferred: "micro-frontend architecture" | Do you know what it is, trade-offs, when *not* to | §9 below |

**Priority order for your remaining study time:** Azure serverless (§2–3) → CI/CD (§4) → monitoring (§5) → everything else is reinforcement of parts you've done.

---

## 2. Azure Functions — The Serverless Core (the biggest gap)

### The mental model

An Azure Function is **an event handler you deploy without a server**: you write the handler, Azure runs it when its **trigger** fires (HTTP request, queue message, timer, blob upload), scales it from 0 to N instances automatically, and bills per execution (Consumption plan). It's the `app.MapPost` handler with the web server, scaling, and ops outsourced.

```csharp
// HTTP-triggered function (isolated worker model — the current default):
public class CreateOrderFunction(IOrderService orders, ILogger<CreateOrderFunction> log)
{
    [Function("CreateOrder")]
    public async Task<HttpResponseData> Run(
        [HttpTrigger(AuthorizationLevel.Function, "post", Route = "orders")]
        HttpRequestData req)
    {
        var dto = await req.ReadFromJsonAsync<CreateOrder>();
        if (dto is null || string.IsNullOrWhiteSpace(dto.ProductId))
        {
            var bad = req.CreateResponse(HttpStatusCode.BadRequest);
            await bad.WriteAsJsonAsync(new { error = "ProductId required" });
            return bad;
        }

        var order = await orders.CreateAsync(dto);
        log.LogInformation("Order {OrderId} created", order.Id);     // structured (Topic 133)

        var res = req.CreateResponse(HttpStatusCode.Created);
        await res.WriteAsJsonAsync(order);
        return res;
    }
}

// Queue-triggered function — the event-driven workhorse:
public class ProcessOrderFunction(IFulfillment fulfillment)
{
    [Function("ProcessOrder")]
    public async Task Run(
        [ServiceBusTrigger("orders", Connection = "ServiceBus")] OrderMessage msg)
    {
        await fulfillment.ProcessAsync(msg);    // throw ⇒ retry ⇒ eventually dead-letter
    }
}

// Timer-triggered (cron) — replaces BackgroundService for scheduled work:
[Function("NightlyCleanup")]
public Task Cleanup([TimerTrigger("0 0 3 * * *")] TimerInfo t) => PurgeExpiredAsync();
```

**What transfers from your .NET study:** DI works the same (`Program.cs` with `HostBuilder`, constructor injection — Topic 129), `ILogger` is the same, config comes from app settings (env vars — Topic 130), async rules identical. A Function app is "ASP.NET Core minus the pipeline, plus triggers."

### The concepts interviews check

- **Triggers vs bindings:** the *trigger* starts the function (one per function); *input/output bindings* declaratively connect data sources (write to a queue by returning a value, read a blob as a parameter) — less plumbing code.
- **Hosting plans:** **Consumption** (scale to zero, pay per use, ~cold starts), **Premium** (pre-warmed instances, VNet, no cold start), **Dedicated/App Service** (always on). The trade-off question: *"What's a cold start and when does it matter?"* — first invocation after idle spins up a worker (hundreds of ms to seconds); fine for queue processing, painful for latency-sensitive HTTP → Premium plan or keep-warm.
- **Statelessness is mandatory:** instances scale out and die — no in-memory session (Topic 93's rule, enforced by the platform). State goes to Storage/Cosmos/Redis.
- **Idempotency is mandatory:** queue triggers are **at-least-once** delivery — your handler *will* occasionally run twice for one message. Design so a duplicate is harmless (upsert by message id, check-before-act, idempotency keys). This is *the* senior answer they're listening for.
- **Retries & dead-lettering:** a throwing queue-triggered function retries (Service Bus default ~10×), then the message moves to the **dead-letter queue** for inspection/replay. Poison messages must not block the queue.
- **Durable Functions:** orchestrations for multi-step workflows in code (fan-out/fan-in, human-approval waits, sagas) — the answer to "how would you run a 5-step process serverlessly without losing progress?" Orchestrator replays from history, so orchestrator code must be deterministic.
- **Logic Apps vs Functions:** Logic Apps = low-code visual workflows with 400+ connectors (SaaS integrations, approvals — great for "when an email arrives, post to Teams and write a row"); Functions = real code. The interview answer: *Logic Apps for connector-heavy integration glue, Functions for logic with substance; they call each other freely.*

---

## 3. Event-Driven Architecture on Azure

### The three messaging services (a guaranteed question: "when would you use which?")

```text
SERVICE BUS  — enterprise MESSAGING (commands, work to be done)
  queues (one consumer) + topics/subscriptions (pub-sub)
  ordering (sessions), transactions, dead-lettering, at-least-once
  → "process this order" — someone MUST handle it, exactly once-ish

EVENT GRID   — reactive EVENTS (facts, things that happened)
  push-based routing of lightweight events at huge scale, per-event billing
  native events from Azure itself (blob created, resource changed)
  → "an order was placed" — zero or many subscribers MAY react

EVENT HUBS   — STREAMING (telemetry firehose)
  millions of events/sec, partitioned log, consumers replay by offset (Kafka-shaped)
  → clickstreams, IoT, logs → analytics

Rule of thumb: command → Service Bus · notification/fact → Event Grid · stream → Event Hubs
```

### The pattern they describe in the JD, drawn

```text
React SPA ──HTTP──▶ API (ASP.NET Core or HTTP Function)
                      │  validates, persists, then PUBLISHES instead of doing everything:
                      ├──▶ Service Bus "orders" queue
                      │         │
                      │         ├──▶ Function: charge payment   (retry + DLQ)
                      │         ├──▶ Function: update inventory
                      │         └──▶ Function: send confirmation email
                      └──▶ 201 returned to the user IMMEDIATELY

Why: the user waits only for the essential write; slow/flaky steps happen
asynchronously with independent retries; spikes buffer in the queue instead
of timing out; each step scales independently.
```

**What transfers:** this is Topic 30's EventEmitter decoupling and Topic 139's outbox dispatcher, with Azure infrastructure replacing in-process events. The vocabulary upgrades to say in interviews: **producer/consumer, pub-sub, at-least-once ⇒ idempotent consumers, dead-letter queue, backpressure (the queue *is* the buffer), eventual consistency** (the email arrives seconds after the 201 — and you must be able to explain why that's a feature).

**The trap question:** *"What's hard about event-driven systems?"* Honest answer: debugging across hops (need correlation IDs — Topic 147 — and distributed tracing), eventual consistency surprising product owners, duplicate delivery, message versioning over time, and the discipline that each handler must be small, idempotent, and independently deployable. Naming the costs is what makes the answer senior.

### Other Azure services to recognize (one line each)

App Service (PaaS web hosting — where the React app or API often lives) · Azure SQL (managed SQL Server — your Part 9/18 SQL applies wholesale) · Cosmos DB (global NoSQL; know RU pricing exists and partition keys matter) · Blob Storage (files; SAS tokens for direct upload) · Key Vault (secrets — *"how do you handle connection strings?"* → Key Vault + **Managed Identity**, never config files) · API Management (gateway: rate limiting, keys, versioning) · Application Insights (§5) · Azure Static Web Apps (React hosting + Functions API + CI built in — a likely host for this stack).

---

## 4. CI/CD with Azure DevOps (and GitHub Actions)

### The pipeline they expect you to describe

```yaml
# azure-pipelines.yml — a realistic .NET + React pipeline:
trigger:
  branches: { include: [main] }

stages:
- stage: Build
  jobs:
  - job: API
    steps:
    - task: UseDotNet@2
      inputs: { version: '8.x' }
    - script: dotnet restore
    - script: dotnet build -c Release --no-restore
    - script: dotnet test -c Release --no-build --logger trx   # gate: tests must pass
    - script: dotnet publish src/Api -c Release -o $(Build.ArtifactStagingDirectory)/api
    - publish: $(Build.ArtifactStagingDirectory)/api
      artifact: api
  - job: Web
    steps:
    - script: npm ci          # lockfile-exact install (Topic 27)
      workingDirectory: web
    - script: npm test -- --run
      workingDirectory: web
    - script: npm run build
      workingDirectory: web
    - publish: web/dist
      artifact: web

- stage: DeployStaging
  dependsOn: Build
  jobs:
  - deployment: Staging
    environment: staging               # approvals/checks attach to environments
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureWebApp@1
            inputs: { appName: 'myapp-staging', package: '$(Pipeline.Workspace)/api' }

- stage: DeployProd
  dependsOn: DeployStaging             # gated by environment approval
  # same shape, prod target
```

### The vocabulary and the questions

- **CI vs CD:** CI = every push builds + tests automatically (broken main is detected in minutes); CD = deployment is an automated, repeatable pipeline (continuous *delivery* = push-button to prod; continuous *deployment* = automatic). 
- **Branching:** the modern default answer is **trunk-based-ish GitHub Flow**: short-lived feature branches → PR with review + CI gate → squash-merge to main → main is always deployable. (Contrast GitFlow as the heavyweight legacy alternative; knowing both names is enough.)
- **The PR gate:** build + unit tests + lint must pass before merge (branch policies in Azure DevOps); reviewers required. This connects to the JD's "peer code review."
- **Environments & approvals:** staging deploys automatically; prod requires an approval check — separation that auditors and sane teams want.
- **Secrets in pipelines:** variable groups backed by Key Vault, or workload identity — never literals in YAML. (Same boundary discipline as Topic 28/130.)
- **Likely deeper question:** *"How do you deploy without downtime?"* → deployment slots on App Service (deploy to staging slot, warm it, **slot swap**), or rolling/blue-green; plus backward-compatible DB migrations (Topic 110's expand–migrate–contract — you already know the hard part).
- **GitHub Actions equivalence:** same concepts — workflow YAML, jobs, runners, environments with approvals. If asked, say the concepts transfer and name `actions/checkout`, `dotnet`/`node` setup actions.

**Agile delivery tools line:** Azure DevOps Boards / Jira = work items (epics → features → stories → tasks), sprint boards, linking PRs to work items so the board reflects code reality. One sentence of fluency suffices.

---

## 5. Monitoring & Production Issues (the "stability" line)

### Application Insights — the Azure observability default

- **What it gives you with one SDK/agent:** request rates/durations/failures, dependency calls (SQL, HTTP — auto-instrumented), exceptions with stack traces, custom events/metrics, **distributed tracing** across your API → Service Bus → Functions (the correlation-ID story from Topic 147, productized), and **KQL** (Kusto) to query it all.
- **The workflow to narrate:** alert fires (or user reports) → Application Insights *Failures* blade: which operation, which exception, when did it start → correlate with the deploy timeline → drill into one trace: was the time in *your* code, the database, or a downstream call? → fix, deploy, watch the metric recover → **post-incident: add the missing alert/test, write the brief postmortem.**
- A KQL line to casually know: `requests | where success == false | summarize count() by name, resultCode, bin(timestamp, 5m)`.

### The production-issue story (prepare one — they *will* ask)

Shape it as: **symptom → triage (what you looked at first) → root cause → fix → prevention.** Your studied material supplies credible root causes if you need to anchor a story: an N+1 under production data volume (Topics 108/142), a missing index found via `EXPLAIN` (64), thread-pool starvation from sync-over-async (128), a captive-dependency `ObjectDisposedException` (129), a race producing duplicate rows fixed with a unique constraint + idempotent upsert (57/59), stale-response race in the React UI fixed with AbortController (24/51).

**The testing answer** (rehearse this paragraph): *"Unit tests for domain logic — fast, no I/O, xUnit Theories on the boundaries. Integration tests through WebApplicationFactory against a real database in a container — that's where binding, DI, SQL, and constraint bugs live. A few end-to-end happy paths on the React side with Testing Library + MSW. Mock only what we don't own. In CI all of it gates the merge."* (Parts 15/23/17 — you've built all of this.)

---

## 6. Agile & Collaboration (quick fluency)

- **The cadence:** sprint planning (commit to scope from a refined backlog) → daily standup (blockers, not status theater) → review/demo (show working software to SMEs) → retrospective (process improvements). **Refinement** happens mid-sprint for the *next* sprint — where the JD's "partnership with SMEs" mostly lives.
- **Your SME-translation answer:** ask for *concrete examples* ("walk me through last Tuesday's worst case"), restate requirements as acceptance criteria, demo early and ugly, keep a visible decision log. Have one real story here (§8).
- **Code review — what you look for, in order:** correctness on the unhappy paths (nulls, empties, concurrency) → security (input validation, parameterized queries, secrets) → readability/naming → tests exist and test the right layer → *then* style, and style belongs to the linter anyway. Tone: questions, not verdicts ("what happens if this is empty?").
- **ADRs (architecture decision records):** a one-page format — context, options considered, decision, consequences — committed next to the code. If you've never written one, write one for a past decision *before the interview* so "yes, for example…" is true.
- **API specs:** OpenAPI generated from the typed endpoints (Topic 150) + reviewed as part of the PR. Contract-first when a separate frontend team consumes it.

---

## 7. The AI-Tooling Question (they put it in the JD — prepare a real answer)

They want neither "AI writes my code" nor skepticism. The strong shape:

- **Where it accelerates you:** boilerplate (DTOs, mappers, test scaffolds), unfamiliar-API recall (writing KQL, a YAML pipeline, a Bicep snippet), first drafts of unit tests from a function signature, explaining legacy code, and *reducing technical debt* — the JD's phrase — by making test-writing and refactoring cheap enough to actually do.
- **Where you don't trust it:** security-sensitive code, concurrency, anything whose failure mode is silent (it confidently produces the `||`-instead-of-`??` class of bug); generated code gets the same review as human code, and tests are the verification layer.
- **A concrete workflow to describe:** "I write the signature and a comment describing the contract, let Copilot draft, then *I* write the edge-case tests — if I can't write the test, I didn't understand the code well enough to accept it."
- If asked about prompting an agentic tool: scope the task small, give it the failing test, review the diff like a junior engineer's PR.

---

## 8. Behavioral Prep — STAR Stories Mapped to the JD

Prepare these five, one paragraph each (Situation → Task → Action → Result, with a number in the result):

1. **Vague requirement → shipped feature** (the SME line): how you extracted real acceptance criteria, what you demoed early, what changed because you asked.
2. **Production incident** (§5's shape): symptom → triage → root cause → fix → the prevention you added.
3. **A code review that mattered:** a bug you caught (or one a reviewer caught in *your* code and what you changed about your practice — self-aware versions land well).
4. **A technical decision with trade-offs:** e.g., queue vs direct call, EF vs Dapper, monolith vs functions — what you chose, what it cost, would you choose it again.
5. **Sprint under pressure:** scope cut or descoped honestly, stakeholders informed early — they're hiring for "disciplined," not heroics.

---

## 9. Micro-Frontends (the "preferred" line — know the shape, the trade-offs, and when not to)

- **What it is:** independently developed/deployed frontend slices composed into one app — by route (simplest: each team owns URLs behind a router/reverse proxy), by build-time packages, or at runtime (**module federation** — Webpack/Vite feature letting one app load another's remotely-deployed modules).
- **Why teams do it:** independent deploys per team (the actual point), tech-stack isolation, scaling many teams on one product. The backend sibling: "micro-applications" = small, independently deployable services/apps per business capability — which is exactly the Functions-per-concern architecture from §2–3.
- **The costs (saying these is what earns the answer):** duplicated dependencies/bundle weight, cross-MFE consistency (design system required), shared auth/state is hard (events or a thin shell, never shared mutable state), integration testing across boundaries, and operational complexity. 
- **The senior verdict to give:** *"It solves an organizational scaling problem, not a technical one — below several teams on one frontend, a well-modularized single React app with code splitting (Topic 102) delivers the benefits without the costs. I'd reach for route-based splitting first, module federation only with a real multi-team need."*

---

## 10. Rapid-Fire Question Bank (rehearse out loud)

**.NET/C# (you've studied all of these — citations are your parts)**
1. DI lifetimes and the captive dependency (129) · 2. Why never `.Result` (128) · 3. `IEnumerable` vs `IQueryable` / when does EF run SQL (116/142) · 4. N+1 and `Include`/projection (142) · 5. record vs class (122) · 6. middleware order, why exception handler first (132) · 7. how you'd add caching and invalidate it (140/94).

**React**
8. Why immutable state updates (48) · 9. keys and why not index (49) · 10. `useEffect` cleanup + the fetch race (51) · 11. where state lives — lift vs context vs server cache (52–53/104) · 12. controlled forms (50) · 13. how the React app talks to the API: fetch wrapper, CORS (92), JWT storage (91 — and say "httpOnly cookie or memory, not localStorage, because XSS").

**Azure/serverless (new — from this file)**
14. Trigger vs binding · 15. Cold starts and the plan trade-offs · 16. Service Bus vs Event Grid vs Event Hubs · 17. Why must a queue consumer be idempotent · 18. What happens when a queue-triggered function keeps throwing (retries → DLQ) · 19. Durable Functions — what problem they solve · 20. Where do secrets live (Key Vault + Managed Identity) · 21. How do you trace one user action across API → queue → three functions (App Insights distributed tracing / correlation).

**Process**
22. Walk me through your PR/CI flow · 23. Zero-downtime deploy with a schema change (slots + expand–migrate–contract, 110) · 24. What do you look for in code review · 25. How do you use Copilot responsibly.

---

## 11. Seven-Day Plan & Questions to Ask Them

**Plan (assuming the 38 parts are largely done):**
- **Day 1–2:** §2–3 here + build one real thing: an HTTP Function + queue + queue-triggered Function locally (Azurite + the Functions Core Tools) — 2 hours of hands-on beats an evening of reading.
- **Day 3:** §4–5 — write the YAML pipeline for your Part 38 workbook API; click around an App Insights demo.
- **Day 4:** Re-drill the .NET discriminators (drills 37: A4, B2, E3, F1) and React drills 33 (C1–C3, D2, F4).
- **Day 5:** Behavioral — write the five STAR stories, say them out loud once.
- **Day 6:** Mock run of §10 out loud; patch the weakest three answers.
- **Day 7:** Rest + skim this file once.

**Questions to ask them (signal seniority):**
- "What's the event backbone today — Service Bus, Event Grid, something else — and what's the pain point with it?"
- "What does the path to production look like: PR to deployed, how long, what gates?"
- "How are the micro-frontends/micro-apps divided — by team, by domain? What's been the cost?"
- "What does on-call/production support actually look like for this team?"
- "Where has Copilot genuinely helped the team, and where has it created review burden?"

---

*Builds on: Parts 8/17 (React), 19–23 (C#/.NET), 15 (auth/security/testing), 18 (SQL ops), plus the drills (33/35/37) for final-week reps.*
