# Part 22 — Advanced .NET

Companion to [Part 21](21-dotnet-fundamentals.md). The runtime and server topics that separate mid from senior in .NET interviews: deep async, garbage collection, thread-safety, auth, and performance diagnostics.

---

## 136. Advanced Async: Cancellation, `WhenAll` Semantics, `ValueTask` & `IAsyncEnumerable`

### Definition

Beyond `await` basics (Topic 128): **`CancellationToken`** threads cooperative cancellation through every layer (the AbortSignal of .NET, Topic 88); **`Task.WhenAll`** has exception semantics worth knowing precisely; **`ValueTask`** avoids allocations on hot, usually-synchronous paths; **`IAsyncEnumerable<T>`** streams results with `await foreach`. Plus the deadlock story every .NET interview eventually reaches.

### Use case 1: cancellation done properly

```csharp
public async Task<Report> BuildReportAsync(int userId, CancellationToken ct)
{
    ct.ThrowIfCancellationRequested();                       // check at entry

    var orders = await _db.Orders                            // EF Core accepts tokens
        .Where(o => o.UserId == userId)
        .ToListAsync(ct);

    foreach (var chunk in orders.Chunk(100))
    {
        ct.ThrowIfCancellationRequested();                   // check between chunks
        ProcessChunk(chunk);
    }
    return Assemble(orders);
}

// ASP.NET Core hands you the request-abort token — thread it ALL the way down:
app.MapGet("/api/report/{id:int}", (int id, ReportService svc, CancellationToken ct) =>
    svc.BuildReportAsync(id, ct));      // user closes the tab → query actually stops

// Combine sources (Topic 88's AbortSignal.any):
using var cts = CancellationTokenSource.CreateLinkedTokenSource(requestCt);
cts.CancelAfter(TimeSpan.FromSeconds(10));                   // + timeout
```

**Explanation:** Cancellation is *cooperative*: nothing stops unless each layer accepts and forwards the token — which is why every well-designed async API takes a `ct` parameter (Topic 128's convention) and why you pass it relentlessly. The payoff is real: abandoned requests stop hitting your database mid-query. Cancellation surfaces as `OperationCanceledException` — let it propagate (ASP.NET Core maps it cleanly); don't log it as an error.

### Use case 2: WhenAll exceptions, ValueTask & async streams

```csharp
// WhenAll: ALL tasks run to completion; the await rethrows the FIRST exception.
var tasks = ids.Select(id => FetchAsync(id, ct)).ToList();
try { await Task.WhenAll(tasks); }
catch
{
    var failures = tasks.Where(t => t.IsFaulted)             // inspect ALL failures,
        .Select(t => t.Exception!.InnerException!);          // not just the first
}

// ValueTask: for APIs that USUALLY complete synchronously (cache hits):
public ValueTask<Product?> GetAsync(int id) =>
    _cache.TryGetValue(id, out Product? p)
        ? ValueTask.FromResult(p)                            // sync path: ZERO allocation
        : new ValueTask<Product?>(LoadFromDbAsync(id));      // async path: real task
// rule: await a ValueTask exactly once, never store or re-await it

// IAsyncEnumerable — Topic 23's async generators:
public async IAsyncEnumerable<Order> StreamOrdersAsync([EnumeratorCancellation] CancellationToken ct)
{
    await foreach (var order in _db.Orders.AsAsyncEnumerable().WithCancellation(ct))
        yield return Transform(order);
}
await foreach (var order in svc.StreamOrdersAsync(ct)) { /* row-by-row, constant memory */ }
```

**Explanation:** Three precise facts that read as seniority: `WhenAll` aggregates failures but its `await` surfaces only the first (inspect the task list when partial failure matters — Topic 22's `allSettled` discussion); `ValueTask` is a struct that skips the `Task` allocation on synchronous completions — for hot paths like caches, with the single-consumption rule as its price; `IAsyncEnumerable` streams instead of materializing (Topic 31's memory story for async data). And the deadlock answer if asked: legacy sync contexts (old ASP.NET/UI) resume on the captured thread, so `.Result` while that thread blocks = deadlock — modern ASP.NET Core has no sync context, but the rule "never block on async" stands (Topic 128).

---

## 137. Garbage Collection & Memory

### Definition

The .NET GC is **generational** (gen 0/1/2 — most objects die young, so collecting nurseries is cheap), with a **Large Object Heap** (LOH, ≥85KB allocations) collected only with expensive gen-2 passes. Allocation is near-free; *collection* — especially gen 2 — costs pauses. Managed leaks are accidental reachability (Topic 85's model exactly). This topic is the standard "explain the GC" senior interview question.

### Use case 1: the model, and what to say

```text
Allocation: bump a pointer in gen 0 — nanoseconds.
Gen 0 fills → collect it: survivors promote to gen 1 → then gen 2.
Most objects (request DTOs, LINQ temporaries) die in gen 0 — cheap by design.

What makes GC EXPENSIVE:
- mid-life objects: survive into gen 2, then die (caches with churn) —
  the worst pattern; gen-2 collections pause longest
- LOH churn: repeated big arrays/strings (file buffers, giant JSON) —
  fragmention + full-GC pressure
- high allocation RATE in hot paths: more frequent collections overall

Server GC (default for ASP.NET Core): parallel, per-core heaps — throughput.
Workstation GC: lower memory, designed for desktop latency.
```

**Explanation:** The generational hypothesis ("objects die young") is the design key and the phrase to say in interviews. Practical consequences follow directly: short-lived garbage is fine — don't fear allocations in normal code; what hurts is churn of *long-lived* or *large* objects. `ArrayPool<T>.Shared.Rent()` exists precisely for the repeated-big-buffer case, and `Span<T>`/`Memory<T>` let hot paths slice data without copying — name them as the mitigation toolkit rather than reaching for exotic tuning.

### Use case 2: leaks and diagnosis — same playbook, .NET tools

```csharp
// The .NET leak classics (compare Topic 85 — identical shapes):
public class Dashboard : IDisposable
{
    public Dashboard(StockTicker ticker)      // long-lived singleton
    {
        ticker.PriceChanged += OnPrice;       // ❌ event = publisher references US (Topic 121)
        _timer = new Timer(Refresh, null, 0, 1000);   // ❌ timer roots its callback
    }
    public void Dispose()
    {
        _ticker.PriceChanged -= OnPrice;      // ✅ the fix is symmetric teardown
        _timer.Dispose();
    }
}
// + the static Dictionary cache that only ever grows (bound it / use IMemoryCache)
```

```bash
# Diagnosis without a debugger, on a live/prod process:
dotnet-counters monitor -p <pid>      # watch: GC heap size, gen-2 & LOH counts, alloc rate
dotnet-gcdump collect -p <pid>        # heap snapshot → open in Visual Studio /
                                      # compare two dumps: what grew, and what ROOTS it
```

**Explanation:** Leak mechanics are Topic 85 verbatim — long-lived things referencing short-lived things — with .NET's flavor: event subscriptions (the #1), timers, statics, and captive DI dependencies (Topic 129). The retainer-chain workflow translates too: snapshot, diff, walk the roots. A steadily climbing gen-2 heap across collections in `dotnet-counters` is the smoking gun; naming these tools (counters → gcdump → diff) is what distinguishes "I'd google it" from a senior answer.

---

## 138. Threading & Concurrency: `lock`, Concurrent Collections & Channels

### Definition

Unlike JS, .NET code genuinely runs on multiple threads — so shared mutable state needs synchronization: **`lock`** (mutual exclusion), **`Interlocked`** (atomic single operations), **concurrent collections** (`ConcurrentDictionary`), and **`Channel<T>`** (async producer/consumer queues). Knowing *which* tool — and when none is needed — is the interview material.

### Use case 1: the race, and the escalation ladder

```csharp
// ❌ the classic race — ++ is read-modify-write, threads interleave:
private int _count;
public void Hit() => _count++;                 // two parallel calls can yield +1, not +2

// ✅ rung 1 — atomic primitive for a single operation:
public void Hit() => Interlocked.Increment(ref _count);

// ✅ rung 2 — lock for multi-step invariants:
private readonly object _gate = new();
private decimal _balance;
public bool TryWithdraw(decimal amount)
{
    lock (_gate)                                // check + mutate must be ONE unit
    {
        if (_balance < amount) return false;
        _balance -= amount;
        return true;
    }                                           // keep the region tiny; never await inside
}

// ✅ rung 3 — concurrent collections for shared maps:
private readonly ConcurrentDictionary<string, Lazy<Task<Config>>> _cache = new();
public Task<Config> GetConfigAsync(string key) =>
    _cache.GetOrAdd(key, k => new Lazy<Task<Config>>(() => LoadAsync(k))).Value;
```

**Explanation:** Why this matters where JS didn't: ASP.NET Core handles requests on parallel thread-pool threads, so any **singleton's** mutable state (Topic 129) is shared across them — the JS guarantee from Topic 21 is gone. The ladder: `Interlocked` for one atomic op, `lock` for compound invariants (the `TryWithdraw` check-then-act is Topic 109's lost update, in memory), `ConcurrentDictionary` for shared caches. The `Lazy<Task<T>>` wrapper is the thread-safe version of Topic 87's dedup: `GetOrAdd` may run the factory twice under race, but only one `Lazy` wins, so the expensive load runs once.

### Use case 2: `SemaphoreSlim` and `Channel<T>` — async coordination

```csharp
// Async-compatible limiting (lock can't be awaited inside) — Topic 87's pool:
private readonly SemaphoreSlim _limit = new(5);          // 5 concurrent max
public async Task<T> FetchLimitedAsync<T>(Func<Task<T>> op)
{
    await _limit.WaitAsync();
    try { return await op(); }
    finally { _limit.Release(); }
}

// Channel: in-process producer/consumer pipeline:
var channel = Channel.CreateBounded<WorkItem>(capacity: 100);   // bounded = backpressure

// producer (e.g., an endpoint enqueues work):
await channel.Writer.WriteAsync(item, ct);     // waits if full — backpressure!

// consumer (a BackgroundService, Topic 139):
await foreach (var item in channel.Reader.ReadAllAsync(ct))
    await ProcessAsync(item, ct);
```

**Explanation:** `SemaphoreSlim(5)` is the .NET form of the concurrency-limited pool from Topic 87 — and `SemaphoreSlim(1,1)` is the standard "async lock" since `lock` forbids `await`. `Channel<T>` is the modern producer/consumer primitive: bounded capacity gives you backpressure for free (Topic 31's concept — fast producers wait rather than ballooning memory), and `ReadAllAsync` consumes as an async stream (Topic 136). Endpoint-enqueues/background-service-processes via a Channel is the canonical lightweight job queue inside one process.

---

## 139. ASP.NET Core Security: Authentication, Authorization & Background Services

### Definition

ASP.NET Core splits identity into **authentication** (*who* — validating a JWT/cookie into a `ClaimsPrincipal`) and **authorization** (*may they* — requirements over those claims, from `[Authorize]` to named **policies**). **`BackgroundService`** rounds out the server picture: long-running work hosted alongside the API. The concepts mirror Topic 91; here it's the framework's machinery.

### Use case 1: JWT auth + policy authorization

```csharp
// Program.cs:
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o =>
    {
        o.TokenValidationParameters = new()
        {
            ValidIssuer = "shop-api",
            ValidAudience = "shop-web",
            IssuerSigningKey = new SymmetricSecurityKey(keyBytes),
            ClockSkew = TimeSpan.FromSeconds(30),
        };
    });

builder.Services.AddAuthorizationBuilder()
    .AddPolicy("CanRefund", p => p.RequireRole("admin", "support")
                                  .RequireClaim("department", "billing"));

app.UseAuthentication();                      // order! (Topic 132)
app.UseAuthorization();

// Usage — declarative at the endpoint:
app.MapPost("/api/orders/{id:int}/refund", [Authorize(Policy = "CanRefund")]
    (int id, ClaimsPrincipal user) =>
    {
        var actor = user.FindFirstValue(ClaimTypes.NameIdentifier);
        // ...
    });
```

**Explanation:** The middleware validates the token's signature/expiry/issuer on every request (Topic 91's `jwt.verify`, as configuration) and populates `ClaimsPrincipal`; endpoints then declare *requirements*, not checks — `[Authorize(Policy = ...)]` keeps authorization rules named, centralized, and testable. Interview emphasis: authentication vs authorization as distinct steps (and middlewares, in that order), claims as the data model, and policies over scattered `if (user.IsInRole(...))` calls. Resource-level rules ("only the order's owner") use `IAuthorizationService` inside the handler — same framework, programmatic call.

### Use case 2: BackgroundService — work outside requests

```csharp
public class OutboxDispatcher(IServiceScopeFactory scopes, ILogger<OutboxDispatcher> log)
    : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromSeconds(5));
        while (await timer.WaitForNextTickAsync(stoppingToken))
        {
            try
            {
                using var scope = scopes.CreateScope();              // Topic 129's pattern
                var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
                var pending = await db.OutboxMessages
                    .Where(m => m.SentAt == null).Take(20).ToListAsync(stoppingToken);
                foreach (var msg in pending) { await Publish(msg); msg.SentAt = DateTime.UtcNow; }
                await db.SaveChangesAsync(stoppingToken);
            }
            catch (Exception ex) when (ex is not OperationCanceledException)
            {
                log.LogError(ex, "Outbox dispatch failed; will retry next tick");
            }   // ⚠️ an unhandled exception here KILLS the loop silently — always catch
        }
    }
}
builder.Services.AddHostedService<OutboxDispatcher>();
```

**Explanation:** `BackgroundService` runs for the host's lifetime — polling loops, queue consumers (Topic 138's Channel reader), scheduled cleanup. The three disciplines shown are the ones that fail in production: respect `stoppingToken` (graceful shutdown), create a DI scope per iteration (it's a singleton; `DbContext` is scoped — the captive-dependency rule from Topic 129), and catch-log-continue inside the loop, because an escaped exception ends `ExecuteAsync` and the service just… stops, silently. The outbox pattern itself (DB-staged messages dispatched asynchronously) is a distributed-systems interview favorite worth recognizing.

---

## 140. Performance & Diagnostics: Caching, Benchmarks & Profiling

### Definition

The .NET performance toolkit in the order you should reach for it: **measure** (`dotnet-counters`, `dotnet-trace`, Activity/OpenTelemetry), **cache** (`IMemoryCache` per-instance, `IDistributedCache`/Redis across instances, response caching at the edge), and **benchmark micro-decisions honestly** (BenchmarkDotNet — never `Stopwatch` folklore). Interviews probe whether you optimize by evidence or superstition.

### Use case 1: caching layers (Topic 94, .NET edition)

```csharp
// In-memory — per instance, fastest, evaporates on restart:
public class CatalogService(IMemoryCache cache, AppDbContext db)
{
    public Task<Product?> GetAsync(int id) =>
        cache.GetOrCreateAsync($"product:{id}", entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5);
            entry.SetSize(1);                                  // pair with a SizeLimit
            return db.Products.AsNoTracking().FirstOrDefaultAsync(p => p.Id == id);
        });
}

// Distributed — shared across instances (Topic 93's statelessness rule):
builder.Services.AddStackExchangeRedisCache(o => o.Configuration = redisConn);

// Invalidate on write — same discipline as Topic 94:
public async Task UpdateAsync(Product p)
{
    db.Products.Update(p);
    await db.SaveChangesAsync();
    cache.Remove($"product:{p.Id}");
}
```

**Explanation:** Identical strategy to Topic 94, framework-native APIs: cache-aside via `GetOrCreateAsync`, TTL as a safety net, delete-on-write for freshness. The .NET-specific judgment: `IMemoryCache` is per-process — at >1 instance, either accept divergence-until-TTL or move to `IDistributedCache`; unbounded memory caches are a leak (set `SizeLimit`, Topic 137); and `HybridCache` (.NET 9+) layers both with stampede protection built in (Topic 94's stampede, pre-solved — worth name-dropping).

### Use case 2: measuring — benchmarks and production traces

```csharp
// BenchmarkDotNet — the only honest micro-benchmark:
[MemoryDiagnoser]
public class SerializeBenchmarks
{
    private readonly Order _order = OrderFactory.Sample();

    [Benchmark(Baseline = true)]
    public string SystemTextJson() => JsonSerializer.Serialize(_order);

    [Benchmark]
    public string NewtonsoftJson() => JsonConvert.SerializeObject(_order);
}
// dotnet run -c Release → mean, error, allocations per op — with warmup,
// JIT, and statistics handled correctly (a Stopwatch loop gets all three wrong)
```

```text
Production diagnosis flow (the senior answer to "the API is slow"):
1. dotnet-counters monitor — CPU, alloc rate, GC pauses, threadpool queue,
   requests/sec: WHICH resource is the bottleneck?
2. Distributed tracing (OpenTelemetry/Application Insights) — WHICH request
   path, and is the time in DB / external HTTP / your code?
3. dotnet-trace collect → flame graph for CPU; dotnet-gcdump for memory (Topic 137).
4. Fix the measured thing. Re-measure. (DB indexes & N+1 — Topics 108/142 —
   are the actual culprit more often than any C# micro-optimization.)
```

**Explanation:** Two scales, two tools: BenchmarkDotNet settles library/code-shape decisions with statistical rigor (`[MemoryDiagnoser]` exposing allocations is half the value — Topic 137); counters→tracing→flame-graph finds real-world bottlenecks top-down. The closing parenthesis is the interview differentiator: senior engineers say "it's usually the database" *before* showing off `Span<T>` — measurement discipline over cleverness, the same profile-first ethic as Topic 102.

---

**Next:** [Part 23 — .NET Plus: The Ecosystem](23-netplus.md) · **Back to:** [Table of Contents](README.md)
