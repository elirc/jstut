# .NET — The Same Material, Other Angles

Everything from Parts 21, 22, and the Part 23 ecosystem, re-taught as a story, analogies, diagrams, flashcards, cheat sheets, and quizzes. The Node comparisons are deliberate — if Part 6 stuck, .NET is the same restaurant with different management.

---

## 1. The Story

Picture Node as a food truck: one cook, brilliant at never standing still. **.NET is a full restaurant**: a *staffed kitchen* (the thread pool — genuinely many cooks), a building manager (the CLR) who handles all the cleanup (GC), and a famously organized front office.

Your C# code doesn't run directly — it's compiled to **IL** (a universal recipe format), and the CLR's **JIT** translates recipes to native machine instructions as they're first cooked (so the first order of each dish is slower — the warm-up). `dotnet new/run/build/test/publish` is the management's standard paperwork; the `.csproj` file is the `package.json`; NuGet is npm; one `.sln` binds several projects into a building where **project references are load-bearing walls**: `Domain` references nothing, so business rules *cannot* — compiler-enforced — depend on the database.

Async here has higher stakes and the same shape. `Task` is the promise; `await` is the same "wait without standing still"; `Task.WhenAll` is `Promise.all`. The difference: there are *many* cooks, so blocking one (`.Result`, `.Wait()`) doesn't just pause a queue — it takes a real cook hostage, and enough hostages deadlock the kitchen. The house rule is **async all the way up**, and every async method passes along a **CancellationToken** — a "customer left, stop cooking" slip that only works if every station checks it.

The defining furniture of ASP.NET Core is the **DI container** — a staffing agency built into the building. You never hire directly (`new OrderService(...)`); you file job descriptions (interfaces → implementations) with one of three contracts: **Singleton** (one employee, forever — must handle simultaneous customers, i.e., be thread-safe), **Scoped** (a fresh employee per customer visit — the `DbContext` rule), **Transient** (a temp per task). The one law: never let a permanent employee privately keep a per-visit assistant (the **captive dependency**) — when a singleton needs scoped help, it requests a fresh *visit* (`IServiceScopeFactory.CreateScope()`).

A request enters through the **middleware pipeline** — Express's chain, upgraded to an onion: code before `await next()` runs on the way *in*, code after runs on the way *out*, so the exception handler registers *first* (outermost wrap) and auth before endpoints. Endpoints come in two dialects (Minimal API lambdas; controller classes) over the same machinery: route templates with typed constraints, automatic **model binding** of route/query/body into typed parameters, validation before your code runs. Configuration arrives in layers (appsettings → env-specific → user secrets → env vars), bound to typed **options** classes validated *at startup* — fail at boot, not mid-request. Logging is structured from day one: `LogInformation("Order {OrderId} shipped", id)` — the placeholder is a queryable *field*, and `$"..."` interpolation is the mistake that flattens it to prose.

Memory management is the building manager's pride: a **generational GC** built on one observation — *most objects die young*. Gen 0 is a nursery collected constantly and cheaply; survivors promote toward gen 2, where collection is rare and expensive; oversized items (≥85KB) go to a freight area (LOH) with the costly crews. So allocations in normal request handling are fine; the sins are churning *long-lived* state and huge buffers. Leaks are the same story as JS — *accidental reachability* — with .NET's signature culprit: **event subscriptions** (the publisher grips the subscriber). `IDisposable` + `using` handle what GC can't: files, sockets, connections — deterministic cleanup, exception-proof.

Real threads bring real races: a singleton's counter `++` is a read-modify-write that interleaves. The escalation ladder: `Interlocked` (one atomic op) → `lock` (multi-step invariants, tiny regions, never `await` inside) → `ConcurrentDictionary` (shared maps) → `SemaphoreSlim` (async-compatible limiting — the concurrency pool) → `Channel<T>` (the in-house conveyor belt between producers and consumers, with backpressure). Long-running work lives in **BackgroundService** — with three commandments: honor the stopping token, scope your dependencies per iteration, and catch inside the loop (an escaped exception stops the service *silently*).

Then the ecosystem — the appliances every .NET kitchen runs. **EF Core** is the head waiter to your database: entities map to tables, `DbContext` tracks what you touched and writes minimal SQL on `SaveChanges`, migrations version the schema from the model. Its two famous bills: forgetting **`AsNoTracking`** on read-only queries (paying the tracking tax for nothing) and **N+1 via lazy navigation** (`Include` is the fix — same disease as Part 18). LINQ-to-EF means *where you put `ToListAsync` decides what the database does*. **Dapper** is the opposite waiter — you write the SQL, it carries the plates — and "EF for writes, Dapper for hot reads" is the standard peace treaty. The testing stack mirrors the JS one: **xUnit** (`[Fact]`/`[Theory]` = test/test.each), **Moq/NSubstitute** (stub queries, verify commands), **FluentAssertions** (readable failures), **WebApplicationFactory** (supertest — the real app in memory) + **Testcontainers** (a real database, because the InMemory provider is a polite liar). **Serilog** pipes the structured logs somewhere queryable, with a correlation ID pushed onto every event of a request. And the production rim: **Polly** (retry with jitter + circuit breaker on outbound calls), **health checks** (liveness = "am I up", readiness = "are my dependencies up" — never confuse them or the orchestrator restart-loops healthy pods), **OpenAPI** (docs generated from the typed endpoints, so they can't drift).

Same concepts as the JS half of this course — promises, DI seams, N+1, cache layers, test boundaries — wearing a tailored suit.

---

## 2. One Analogy Per Concept

| Concept | Analogy |
|---|---|
| CLR | The building manager: runs the place, cleans up after everyone |
| IL + JIT | Universal recipe cards, translated to each kitchen's shorthand on first cook |
| JIT warm-up | First plate of every dish is slow — the cook is learning it |
| `.csproj` / NuGet / `.sln` | package.json / npm / the binder holding sibling projects |
| Project references | Load-bearing walls — Domain can't lean on Infrastructure even if it wants to |
| Thread pool | A staffed kitchen — many real cooks (vs Node's one) |
| `Task` | The same bakery receipt as a Promise |
| `await` | Waiting without taking a cook hostage |
| `.Result` / `.Wait()` | Handcuffing a cook to the oven — enough handcuffs, the kitchen deadlocks |
| `Task.WhenAll` | Order everything at once; eat when the slowest arrives |
| CancellationToken | A "customer left" slip — only works if every station reads it |
| DI container | The staffing agency: you file job descriptions, it hires |
| Singleton / Scoped / Transient | Permanent employee / per-visit hire / disposable temp |
| Captive dependency | A permanent employee privately keeping a per-visit assistant — disposed mid-grip |
| `IServiceScopeFactory` | The agency desk where permanent staff request a fresh visit |
| Middleware pipeline | An onion: in through every layer, out through them in reverse |
| Exception-handler-first | The outermost sandbag wraps everything inside |
| Model binding | A maître d' who turns the raw order slip into a typed ticket before the kitchen sees it |
| Options pattern | Settings poured into labeled, inspected jars at opening time — not read off scraps mid-shift |
| `ValidateOnStart` | Refusing to open the restaurant with a broken fridge — fail at boot |
| Structured logging | Receipts with labeled fields, not prose — queryable later |
| `$"..."` in a log call | Writing the receipt as a poem — pretty, unsearchable |
| Generational GC | Nursery / school / retirement home — collect the nursery often, it's cheap |
| LOH | The freight elevator — big items, expensive crew |
| Event subscription leak | The bulletin board gripping its subscribers away from the janitor |
| `IDisposable` / `using` | Returning the keys when you leave — even if you leave through the fire exit |
| `lock` | One key to the cash drawer — hold it briefly, never nap (await) with it |
| `Interlocked` | A turnstile counter — atomic by construction |
| `ConcurrentDictionary` | A ledger with a clerk who serializes the writes |
| `SemaphoreSlim(5)` | Five kitchen passes — sixth cook waits at the door |
| `Channel<T>` | A conveyor belt with a max load — producers wait when it's full (backpressure) |
| BackgroundService | The night-shift worker — works the stopping bell, signs out tools per task, never lets one error end the shift silently |
| EF Core | A head waiter who remembers everything you touched and settles the bill (SQL) at once |
| Change tracking | The waiter's notepad — every touched dish, noted |
| `AsNoTracking` | "Just looking, no notepad" — cheaper reads |
| `Include` | "Bring the order AND its sides in one trip" — the N+1 cure |
| Migrations | Renovation blueprints, numbered, applied in order in every branch |
| Dapper | The waiter who carries exactly the plates you specify — you write the order in full SQL |
| xUnit `[Theory]` | One test stamped onto many input rows |
| Moq: stub vs verify | Feed the scenario its inputs / check the side effects that matter |
| WebApplicationFactory | The whole restaurant rebuilt in a test kitchen — real pipeline, fake suppliers |
| EF InMemory provider | A cardboard-cutout database — looks right, enforces nothing |
| Testcontainers | A real fridge rented for the test, returned after |
| Serilog + correlation ID | Every receipt from one customer visit stamped with the same number |
| Polly retry + jitter | Knock again, but not all customers at the same second |
| Circuit breaker | Stop calling a dead phone for a while — fail fast, let it recover |
| Liveness vs readiness | "Is the cook alive?" vs "can the kitchen take orders?" — restart vs route-around |
| OpenAPI | The menu printed from the actual kitchen's recipes — can't drift |

---

## 3. Diagrams

### Node vs .NET — the kitchen

```text
   NODE (food truck)                    .NET (restaurant)
┌─────────────────────┐            ┌─────────────────────────┐
│ 1 cook (event loop) │            │ N cooks (thread pool)   │
│ never blocks: waits │            │ awaits free the cook;   │
│ happen off-truck    │            │ .Result handcuffs one   │
│                     │            │                         │
│ no races in JS code │            │ REAL races: singleton   │
│ (one thread)        │            │ state needs lock/       │
│                     │            │ Interlocked/Concurrent* │
└─────────────────────┘            └─────────────────────────┘
        same ideas: promise=Task · Promise.all=WhenAll ·
        AbortSignal=CancellationToken · middleware=middleware
```

### DI lifetimes

```text
                 app start ────────────────────────────── app stop
SINGLETON        ●────────────────────────────────────────────●   one instance
                                                                  (thread-safe!)
                 req1        req2        req3
SCOPED           ●──────●    ●──────●    ●──────●   one per request
                                                    (DbContext lives here)
TRANSIENT        ●  ●  ●     ●  ●        ●  ●  ●    new every resolution

LAW: depend only on lifetimes ≥ your own.
     Singleton ──holds──▶ Scoped  =  CAPTIVE DEPENDENCY 💥
     fix: IServiceScopeFactory.CreateScope() per unit of work
```

### The middleware onion

```text
request ─▶ ExceptionHandler ─▶ HTTPS ─▶ AuthN ─▶ AuthZ ─▶ Endpoint
              │                  │        │        │         │
response ◀────┴──────────────────┴────────┴────────┴─────────┘
           (code after `await next()` runs on the way back out)

register order = wrap order:  first registered = outermost layer
```

### GC generations

```text
 allocate ──▶ GEN 0 (nursery)  ── survives? ──▶ GEN 1 ──▶ GEN 2 (long-lived)
              collected often,                            collected rarely,
              very cheap                                  EXPENSIVE (pauses)
 ≥85KB ─────▶ LOH (freight) — collected with gen 2 only

 cheap: short-lived request garbage (dies in gen 0 — fine!)
 costly: mid-life churn (cache in, cache out of gen 2) · LOH buffers
 leak = reachable-by-accident: events, statics, timers, captives
```

### EF Core: where SQL gets decided

```text
db.Orders.Where(...).OrderBy(...).Select(...)   ← IQueryable: building SQL
        │
   .ToListAsync()  ←———— THE LINE ————→  after this: plain objects in memory
        │
   one SQL query with WHERE/ORDER/projection

❌ ToListAsync() first, then Where() in memory = SELECT * of the whole table
✅ filter/project BEFORE the line; AsNoTracking for read-only; Include for graphs
```

---

## 4. Flashcards

**Platform & async**

| Q | A |
|---|---|
| What is IL? Why does it matter? | Intermediate language all .NET languages compile to; JIT turns it native at runtime — multi-language, cross-platform |
| csproj ⇄ Node equivalent? | package.json (+ lockfile behaviors); NuGet ⇄ npm; sln groups projects |
| Why is `.Result` dangerous? | Blocks a real thread (scalability loss); with a sync context, deadlock. Rule: async all the way |
| `Task.WhenAll` exception behavior? | All tasks run to completion; the await rethrows the FIRST exception — inspect the task list for the rest |
| What makes cancellation work? | Cooperation: every layer accepts and forwards the CancellationToken; check between work chunks |
| `ValueTask` is for...? | Hot paths that usually complete synchronously (cache hits) — skips the Task allocation; await exactly once |
| `IAsyncEnumerable<T>`? | `await foreach` streaming — rows arrive one at a time, constant memory (JS async generators) |

**DI, config, pipeline**

| Q | A |
|---|---|
| The three lifetimes, one line each? | Singleton: one ever, thread-safe. Scoped: one per request (DbContext). Transient: new each resolution |
| The captive dependency? | Singleton holding a scoped service — it keeps a disposed corpse. Fix: create a scope per unit of work |
| Why register DbContext scoped? | Unit of work per request; not thread-safe; disposed at request end |
| Middleware order rule? | Registration = execution order inward; exception handler first, AuthN before AuthZ before endpoints |
| What runs after `await next()`? | Response-path code — the onion's way out (timing, headers, logging) |
| Options pattern beats `config["key"]` because? | Typed, validated at startup (fail fast), injectable, no magic strings |
| `IOptions` vs `IOptionsSnapshot` vs `IOptionsMonitor`? | Fixed singleton / re-read per request / change notifications |
| The structured-logging mistake? | `$"..."` interpolation — destroys fields. Use the template: `"Order {OrderId}"`, args after |

**Memory, threads, background work**

| Q | A |
|---|---|
| The generational hypothesis? | Most objects die young → collect the nursery (gen 0) often and cheaply; promote survivors |
| What's expensive for the GC? | Gen-2 churn (mid-life objects), LOH churn (big buffers), high allocation in hot loops |
| The #1 .NET managed leak? | Event subscriptions — publisher references subscriber; unsubscribe in Dispose |
| Dispose vs finalizer? | Dispose: deterministic, via using — what you use. Finalizer: GC-timed safety net — almost never write one (SafeHandle exists) |
| `count++` on a singleton field is broken because? | Read-modify-write interleaves across threads. Interlocked.Increment, or lock for compound invariants |
| Why no `await` inside `lock`? | Forbidden — the resumed continuation may be on another thread. Use SemaphoreSlim(1,1) |
| Bounded `Channel<T>` gives you? | Producer/consumer queue with backpressure — full belt makes producers wait |
| Three BackgroundService commandments? | Honor stoppingToken; scope per iteration; catch inside the loop (escaped exception = silent death) |

**Ecosystem**

| Q | A |
|---|---|
| What does SaveChanges actually do? | Diffs tracked entities against snapshots, emits minimal SQL in one transaction |
| `AsNoTracking` when? | Every query you won't save — skips the notepad, faster, less memory |
| EF's N+1 and its fix? | Lazy navigation loads per-row; `Include` (eager JOIN) — or project with Select |
| EF vs Dapper in one line? | EF: productivity + tracking + migrations (writes). Dapper:你 write the SQL, full control + speed (hot reads). Many teams: both |
| `[Fact]` vs `[Theory]`? | Single test vs parameterized with `[InlineData]` rows — put the boundaries in the rows |
| Stub vs verify (Moq)? | Setup returns for *queries* feeding the scenario; Verify calls for *commands* that are the point |
| Why is the EF InMemory provider a trap? | No constraints, no transactions, LINQ runs as C# (untranslatable queries pass) — use Testcontainers |
| WebApplicationFactory is...? | The supertest of .NET: real app in memory — middleware, binding, DI; override only externals |
| Retry rules (Polly)? | Exponential backoff + jitter; only idempotent operations; circuit breaker to fail fast when the dependency is down |
| Liveness vs readiness? | Liveness: process healthy (no external checks! or restart loops). Readiness: dependencies up — route traffic or not |

---

## 5. Cheat Sheets

### Node → .NET phrasebook

```text
npm install X                 dotnet add package X
npm run dev                   dotnet watch run
package.json scripts          csproj + dotnet CLI verbs
Promise / await               Task / await        (same keyword!)
Promise.all                   Task.WhenAll
Promise.race                  Task.WhenAny
AbortController/signal        CancellationTokenSource / CancellationToken
setTimeout sleep              await Task.Delay(ms, ct)
express middleware            app.Use(async (ctx, next) => { ...; await next(ctx); })
app.get("/x/:id", h)          app.MapGet("/x/{id:int}", h)
req.body (parsed)             model binding → typed parameter
dotenv / process.env          appsettings.json + env vars (Section__Key)
console.log                   ILogger structured templates
jest test / test.each         xUnit [Fact] / [Theory] + [InlineData]
supertest                     WebApplicationFactory + HttpClient
msw (network mock)            override DI registrations / WireMock.NET
prisma / knex                 EF Core / Dapper
p-limit                       SemaphoreSlim(n)
worker_threads                Task.Run / Channels / worker services
```

### DI registration card

```csharp
builder.Services.AddSingleton<IClock, SystemClock>();      // stateless, shared, thread-safe
builder.Services.AddScoped<IOrderService, OrderService>(); // per request (most services)
builder.Services.AddScoped<AppDbContext>();                // via AddDbContext — always scoped
builder.Services.AddTransient<IEmailBuilder, EmailBuilder>(); // cheap + stateful per use
builder.Services.AddHttpClient<PaymentsClient>(...)        // typed client via factory
       .AddStandardResilienceHandler();                    // Polly: retry+breaker+timeout
builder.Services.AddHostedService<OutboxDispatcher>();     // background loop
builder.Services.AddOptions<SmtpOptions>()                 // typed config
       .BindConfiguration("Smtp").ValidateDataAnnotations().ValidateOnStart();
```

### EF Core query checklist

```text
read-only?                 .AsNoTracking()
need related rows?         .Include(x => x.Items)   (or project instead)
several Includes?          .AsSplitQuery()          (avoid cartesian explosion)
only some columns?         .Select(x => new Dto(...))  ← do it in SQL
bulk update/delete?        .ExecuteUpdateAsync / ExecuteDeleteAsync  (no load loop)
paging?                    .OrderBy(stable key!).Skip(n).Take(m)
see the SQL?               log Microsoft.EntityFrameworkCore.Database.Command = Information
N+1 smell in logs?         same query, different params, many times → Include/batch
```

### Test pyramid quick reference

```text
unit         xUnit + Moq/NSubstitute + FluentAssertions
             pure logic, fakes at interfaces, milliseconds
integration  WebApplicationFactory + Testcontainers (real Postgres)
             real pipeline + real SQL; override email/payment fakes
             truncate or rollback between tests
the rule     mock what you don't own; never mock your own DB in integration
the trio     happy path · validation failure · auth failure — per endpoint
```

---

## 6. Spot the Bug

```csharp
// ① Works in dev, deadlocks/starves under load — why?
public IActionResult Get() => Ok(_service.GetReportAsync().Result);

// ② Throws ObjectDisposedException on the second request — why?
builder.Services.AddSingleton<ReportCache>();
public class ReportCache(AppDbContext db) { ... }

// ③ The nightly job ran once, then never again — and no errors logged. Why?
protected override async Task ExecuteAsync(CancellationToken ct)
{
    while (await _timer.WaitForNextTickAsync(ct))
        await ProcessBatchAsync();          // throws on bad data sometimes
}

// ④ Page loads fine with 10 orders, times out with 10,000 — why?
var orders = await db.Orders.ToListAsync();
var recent = orders.Where(o => o.PlacedAt > cutoff).Take(20).ToList();

// ⑤ The log says: "Charging {Amount} for {OrderId}" — literally. Why?
logger.LogInformation("Charging {Amount} for {OrderId}");

// ⑥ Sales report shows each order N times (N = items per order) — why?
var data = await db.Orders.Include(o => o.Items).Include(o => o.Tags)
                          .ToListAsync();   // hint: it's not a bug in YOUR code

// ⑦ Counter drifts under load — why?
public class HitCounter { private int _hits; public void Hit() => _hits++; }
builder.Services.AddSingleton<HitCounter>();

// ⑧ Kubernetes restart-loops the pod whenever the DB blips — why?
app.MapHealthChecks("/health/live");   // registered with the default checks incl. AddNpgSql
```

**Answers:**
① Sync-over-async: `.Result` blocks a thread-pool thread per request. Make the action `async` and `await`.
② Captive dependency — singleton holds a scoped DbContext, disposed after the first request. Inject `IServiceScopeFactory`, scope per operation.
③ The exception escaped `ExecuteAsync` and silently killed the loop. Wrap the body in try/catch (log, continue); let only `OperationCanceledException` end it.
④ Filtering after `ToListAsync` — the whole table crossed the network. Compose `Where/Take` *before* materializing so it becomes SQL.
⑤ Template without args — placeholders need values: `LogInformation("... {Amount} ... {OrderId}", amount, orderId)`.
⑥ Cartesian explosion: two collection Includes multiply rows (items × tags per order). Use `AsSplitQuery()` or project.
⑦ `_hits++` is a non-atomic read-modify-write on a singleton shared across request threads. `Interlocked.Increment(ref _hits)`.
⑧ Liveness probe includes dependency checks — DB down looks like "process dead," so the orchestrator restarts healthy pods. Liveness checks nothing external; readiness checks the DB.

---

## 7. One-Liners to Keep

- **".NET has many cooks — never handcuff one."** `await`, never `.Result`.
- **"Task is a Promise; WhenAll is Promise.all; the token is the AbortSignal."**
- **"Singleton, Scoped, Transient: forever, per-visit, per-use."** Depend only on equal-or-longer lives.
- **"A singleton with a scoped captive holds a corpse."**
- **"The pipeline is an onion; register the exception handler first."**
- **"Validate config at boot, not at 2 AM."**
- **"Log templates, not interpolation — fields, not poetry."**
- **"Objects die young; let them."** Fear gen-2 churn and big buffers, not request garbage.
- **"Events grip their subscribers."** Unsubscribe in Dispose.
- **"`ToListAsync` is the line — everything before it is SQL, everything after is RAM."**
- **"No notepad for reads."** `AsNoTracking` on every query you won't save.
- **"The InMemory provider is a polite liar — test on a real database."**
- **"Retry idempotent things, with jitter; break the circuit when they're down."**
- **"Liveness restarts; readiness routes."**

---

*Pairs with: Parts [21](21-dotnet-fundamentals.md), [22](22-advanced-dotnet.md), and [23](23-netplus.md).*
