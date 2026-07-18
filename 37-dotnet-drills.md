# .NET Drills — Fundamentals Through Many Small Examples

Predict the behavior (output, error, or design verdict), then check. These drill the platform: async/Tasks, DI lifetimes, configuration, middleware, EF basics, and HttpClient.

---

## A. Task & async/await

**A1.**
```csharp
async Task<string> GetAsync() { await Task.Delay(100); return "data"; }

var t = GetAsync();
Console.WriteLine(t.GetType().Name);
Console.WriteLine(await t);
```
**Output:** `AsyncStateMachineBox...` (a `Task<string>`), then `data`. Calling an async method *starts* it and returns the task immediately — the JS "calling starts the work" rule, verbatim.

**A2.**
```csharp
Console.Write("1 ");
await Task.Delay(0);
Console.Write("2 ");
```
**Output:** `1 2` — but the deeper drill: everything before the first true suspension runs synchronously; `await` only yields if the task isn't already complete (`Task.Delay(0)` may complete synchronously). Same "await splits the function" model as JS, plus an already-done fast path.

**A3.**
```csharp
async Task<int> Slow(int n) { await Task.Delay(100); return n; }

// Version A:
var a = await Slow(1);
var b = await Slow(2);

// Version B:
var t1 = Slow(1); var t2 = Slow(2);
await Task.WhenAll(t1, t2);
```
**Timing:** A ≈ 200ms, B ≈ 100ms. Sequential awaits serialize; start-both-then-await parallelizes. `Promise.all` = `Task.WhenAll`, lesson included.

**A4.**
```csharp
public string Get() => DoWorkAsync().Result;
```
**Verdict:** the cardinal sin (sync-over-async). It blocks a thread-pool thread for the duration — under load, starvation; with a sync context, deadlock. Make the caller async and `await`. There is no safe sprinkle of `.Result` in request paths.

**A5.**
```csharp
async Task Work(CancellationToken ct)
{
    for (var i = 0; i < 10; i++)
    {
        ct.ThrowIfCancellationRequested();
        await Task.Delay(200, ct);
    }
}
var cts = new CancellationTokenSource(500);
try { await Work(cts.Token); }
catch (OperationCanceledException) { Console.WriteLine("cancelled"); }
```
**Output:** `cancelled` (after ~500ms). Cancellation is *cooperative*: it works because both the check and `Task.Delay` accept the token. Drop the token from `Delay` and cancellation waits for the next loop check; drop both and it never cancels.

**A6.**
```csharp
var tasks = new[] { Fail("A"), Fail("B") };       // both throw
try { await Task.WhenAll(tasks); }
catch (Exception ex) { Console.WriteLine(ex.Message); }
Console.WriteLine(tasks.Count(t => t.IsFaulted));
```
**Output:** `A` (the *first* exception only), then `2`. `WhenAll` runs everything to completion but its await rethrows just the first failure — inspect the task array (or `Exception.InnerExceptions`) when you need all of them.

---

## B. Dependency Injection Lifetimes

**B1.**
```csharp
builder.Services.AddSingleton<Counter>();
// class Counter { public int N; }
// Two parallel requests each do: counter.N++
```
**Verdict:** a race — singletons are shared across request *threads*; `N++` is read-modify-write. `Interlocked.Increment(ref N)` or rethink the lifetime. (In Node this was safe; .NET's parallelism revokes that免pass.)

**B2.**
```csharp
builder.Services.AddScoped<AppDbContext>();
builder.Services.AddSingleton<ReportService>();
// class ReportService(AppDbContext db) { ... }
```
**Verdict:** captive dependency — the singleton captures a scoped context that's disposed after the first request; every later use throws `ObjectDisposedException` (and dev-mode scope validation refuses to even start). Fix: inject `IServiceScopeFactory`, create a scope per operation.

**B3.**
```csharp
builder.Services.AddTransient<Stamp>();
// class Stamp { public Guid Id { get; } = Guid.NewGuid(); }
// class A(Stamp s) / class B(Stamp s); resolve A and B in one request:
```
**Behavior:** A and B get *different* Stamps (transient = new per resolution). Make it scoped → same Stamp within a request, different across requests. Singleton → one Stamp forever. The three lifetimes in one Guid.

**B4.**
```csharp
public class OrderService
{
    public OrderService() { _db = new AppDbContext(); }   // ⚠️
}
```
**Verdict:** `new`-ing your dependency defeats DI: untestable (can't substitute), unmanaged lifetime (who disposes it?), hidden coupling. Dependencies come in through the constructor; the container provides them. "New is glue."

---

## C. Configuration & Options

**C1.**
```jsonc
// appsettings.json:        { "Smtp": { "Port": 1025 } }
// environment variable:    Smtp__Port=2525
var port = config["Smtp:Port"];
```
**Value:** `"2525"` — env vars override appsettings (later sources win), `__` maps to `:` nesting, and raw `IConfiguration` values are **strings** (note the quotes). Typed options exist to stop this stringliness at the edge.

**C2.**
```csharp
builder.Services.AddOptions<SmtpOptions>()
    .BindConfiguration("Smtp")
    .ValidateDataAnnotations()
    .ValidateOnStart();
// SmtpOptions.Host is [Required]; config has no Smtp:Host. When does it fail?
```
**Answer:** at **startup** — the app refuses to boot with a clear message. Without `ValidateOnStart`, it fails on *first use* of `IOptions<SmtpOptions>.Value`, mid-request, at 2 AM. Fail-fast is a registration flag away.

**C3.**
```csharp
public class Mailer(IOptions<SmtpOptions> opt) { var o = opt.Value; }
```
**Question:** config file changes while running — does `o` update? **No** — `IOptions` is a singleton snapshot. `IOptionsSnapshot` re-reads per request; `IOptionsMonitor` pushes change notifications. Know the trio, default to `IOptions`.

---

## D. Middleware Pipeline

**D1.**
```csharp
app.Use(async (ctx, next) => { Console.Write("A→"); await next(ctx); Console.Write("→A"); });
app.Use(async (ctx, next) => { Console.Write("B→"); await next(ctx); Console.Write("→B"); });
app.MapGet("/", () => { Console.Write("H"); return "ok"; });
```
**Output per request:** `A→B→H→B→A` — the onion. Code before `next` runs inward, after `next` runs outward, nesting by registration order.

**D2.**
```csharp
app.MapControllers();
app.UseAuthentication();
app.UseAuthorization();
```
**Verdict:** broken order — endpoints are mapped before auth runs, so `[Authorize]` either misfires or everything 401s/passes wrongly. Auth middlewares must precede endpoint execution: `UseAuthentication` → `UseAuthorization` → `Map...`.

**D3.**
```csharp
app.Use(async (ctx, next) =>
{
    if (!ctx.Request.Headers.ContainsKey("X-Api-Key"))
    {
        ctx.Response.StatusCode = 401;
        return;                              // ← note: no next()
    }
    await next(ctx);
});
```
**Behavior:** requests without the header stop *here* — short-circuiting is just "don't call next." (And the dual bug to recognize: a middleware that *forgets* `next` unintentionally makes every request hang/404.)

**D4.**
```csharp
app.MapGet("/users/{id:int}", (int id) => $"user {id}");
// GET /users/abc → ?
```
**Answer:** `404` — the `:int` constraint rejects non-numeric ids before your code runs. Route constraints are validation you don't have to write.

---

## E. EF Core Essentials

**E1.**
```csharp
var user = await db.Users.FirstAsync(u => u.Id == 7);
user.Name = "Grace";
await db.SaveChangesAsync();
```
**SQL emitted:** one `UPDATE Users SET Name = ... WHERE Id = 7` — change tracking diffs the loaded entity and writes only what changed. No explicit update call needed; `SaveChanges` is the unit of work.

**E2.**
```csharp
var names = await db.Users.AsNoTracking()
    .Where(u => u.IsActive)
    .Select(u => u.Name)
    .ToListAsync();
```
**Verdict:** the ideal read query — `AsNoTracking` (no change-tracker overhead for a read), `Where` and `Select` *before* `ToListAsync` so the SQL is `SELECT Name FROM Users WHERE IsActive = 1`, not `SELECT *` + in-memory work.

**E3.**
```csharp
var orders = await db.Orders.ToListAsync();
foreach (var o in orders)
    Console.WriteLine(o.Items.Count);        // Items is a navigation property
```
**Behavior:** with lazy loading on → one query *per order* (N+1); with it off (default) → `Items` is empty/null and the count lies/throws. Either way wrong. Fix: `.Include(o => o.Items)` — one query with a join.

**E4.**
```csharp
var q = db.Products.Where(p => p.Price > 10);
if (category != null) q = q.Where(p => p.Category == category);
var page = await q.OrderBy(p => p.Id).Skip(20).Take(10).ToListAsync();
```
**Verdict:** correct composition — every condition chained onto the `IQueryable` *before* materialization becomes part of one SQL statement (WHERE + ORDER + OFFSET/FETCH). Conditional query building is just ordinary `if`s on the recipe.

**E5.**
```csharp
await db.Sessions.Where(s => s.ExpiresAt < DateTime.UtcNow)
    .ExecuteDeleteAsync();
```
**Verdict:** the right bulk delete — one `DELETE ... WHERE` statement. The load-loop alternative (`ToListAsync`, `RemoveRange`, `SaveChanges`) drags every doomed row across the network just to ask for its deletion.

---

## F. HttpClient & JSON

**F1.**
```csharp
foreach (var url in urls)
{
    using var client = new HttpClient();      // ⚠️
    await client.GetAsync(url);
}
```
**Verdict:** the socket-exhaustion classic — each client owns a connection pool; create-and-dispose per request leaks sockets into TIME_WAIT under load. Use one shared client or `IHttpClientFactory` (which also fixes the never-refreshing-DNS problem of a forever-static one).

**F2.**
```csharp
var res = await http.GetAsync("/api/users/999");
var user = await res.Content.ReadFromJsonAsync<User>();
```
**Bug:** no status check — a 404 happily "deserializes" an error body into a phantom `User` (or throws confusingly). `fetch` rule, .NET edition: check `res.IsSuccessStatusCode` (or `EnsureSuccessStatusCode`) before reading.

**F3.**
```csharp
public record User(int Id, string Name);
// API returns: { "id": 1, "name": "Ada" }
var u = JsonSerializer.Deserialize<User>(json);
```
**Result:** `u.Id == 0, u.Name == null` **unless** options say camelCase (`PropertyNameCaseInsensitive = true` or the web defaults). Inside ASP.NET Core bodies it Just Works (web defaults); hand-rolled `JsonSerializer` calls need the options. The casing bridge bites exactly once.

**F4.**
```csharp
var json = JsonSerializer.Serialize(new { When = DateTime.UtcNow, Amount = 10.5m });
```
**Output shape:** `{"When":"2026-06-11T...Z","Amount":10.5}` — dates become ISO strings (same JSON limits as JS: no Date type on the wire; parse on arrival), decimals serialize exactly.

---

## G. Logging & Disposal

**G1.**
```csharp
logger.LogInformation($"Order {orderId} shipped");
logger.LogInformation("Order {OrderId} shipped", orderId);
```
**Difference:** identical console text; only the second carries `OrderId` as a queryable *field* (structured logging). The interpolated version is the most common .NET logging mistake — the analyzer even flags it.

**G2.**
```csharp
var reader = new StreamReader(path);
var text = await reader.ReadToEndAsync();
return text;                                   // ⚠️
```
**Bug:** the reader (and its file handle) is never disposed — the GC will get to it *eventually*, but the file may stay locked meanwhile. `using var reader = ...` ties disposal to scope exit, exception-safe.

**G3.**
```csharp
public class Worker(AppDbContext db) : IDisposable
{
    public void Dispose() => db.Dispose();     // ⚠️
}
```
**Verdict:** don't dispose what you didn't create — the DI container owns injected services' lifetimes; disposing the scoped context here breaks the *next* user in the same scope. Rule: you `new` it, you dispose it; injected = container's job.

---

## Scorecard

Misses in: A → Topics 128/136 · B → 129 · C → 130 · D → 132 · E → 141–142 · F → 135 · G → 133–134.
The four to overtrain: **A4** (sync-over-async), **B2** (captive dependency), **E3** (N+1/Include), **F1** (HttpClient lifetime) — these are the .NET interview discriminators *and* the four most common production incidents.
