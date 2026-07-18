# Part 21 — .NET Fundamentals

C# is the language; **.NET** is the platform — runtime, base class library, SDK/CLI, and the ASP.NET Core web framework. This part is the .NET counterpart of Part 6 (Node): the runtime model, project system, async tasks, dependency injection, configuration, and building web APIs.

---

## 126. The Platform: Runtime, SDK & the `dotnet` CLI

### Definition

C# compiles to **IL** (intermediate language), executed by the **CLR** (Common Language Runtime) which JIT-compiles to machine code and manages memory (GC). The **SDK** provides the `dotnet` CLI — create, build, run, test, publish — and the **BCL** (base class library) is the built-in standard library. Modern .NET (8/9/10) is cross-platform and open source; "`.NET Framework` 4.x" is the legacy Windows-only line — a distinction interviews still check.

### Use case 1: the CLI workflow

```bash
dotnet new webapi -n Shop.Api          # scaffold a project (console, classlib, xunit, ...)
dotnet run                             # build + run (watch mode: dotnet watch)
dotnet build                           # compile, surface errors
dotnet test                            # run the test project(s)
dotnet add package Serilog.AspNetCore  # NuGet install (the npm install of .NET)
dotnet publish -c Release              # optimized, deployable output
```

```xml
<!-- Shop.Api.csproj — the package.json of .NET -->
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>                <!-- NRT on (Topic 120) -->
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Serilog.AspNetCore" Version="8.0.1" />
  </ItemGroup>
</Project>
```

**Explanation:** The mapping from Node land is direct: `csproj` ≈ `package.json`, NuGet ≈ npm, `dotnet run` ≈ `npm run dev`, `dotnet publish` ≈ a production build. Differences worth knowing: the compile step is real (whole-program type checking before anything runs), package restore is automatic on build, and one solution (`.sln`) groups multiple projects (api + domain + tests) — the standard repo shape.

### Use case 2: the execution model — what to say in interviews

```text
Source (.cs) → compiler (Roslyn) → IL in a .dll → CLR loads it →
JIT compiles methods to native code on first call (hot paths get re-optimized) →
GC manages the heap automatically (Topic 137).

The points interviewers fish for:
- IL is why .NET is multi-language (C#, F#, VB compile to the same IL).
- JIT warms up: first request is slower; ReadyToRun/AOT publish trades
  flexibility for instant startup (serverless cold-start story).
- .NET (modern, cross-platform) vs .NET Framework (legacy, Windows):
  new work targets .NET; "we're migrating off Framework" is a common job context.
```

**Explanation:** You don't need runtime internals to ship features, but the two-stage compile (C#→IL at build, IL→native at runtime) explains observable behavior: cross-platform binaries, startup warm-up, and why decompilers reconstruct C# so well. Contrast with Node for your own mental model: V8 JITs JavaScript source directly; .NET splits the work across build time and run time.

---

## 127. Solutions, Projects & Layered Structure

### Definition

.NET codebases are organized as a **solution** containing multiple **projects** (each producing a dll or exe): typically an API project, one or more library projects (domain, infrastructure), and test projects. **Project references** define the dependency direction — and the compiler *enforces* it, making layering rules real rather than aspirational.

### Use case 1: the standard shape

```text
Shop.sln
├── src/
│   ├── Shop.Api/            → references → Shop.Application, Shop.Infrastructure
│   │   └── (controllers/endpoints, Program.cs — thin)
│   ├── Shop.Application/    → references → Shop.Domain
│   │   └── (use cases, service interfaces: IOrderService, IEmailSender)
│   ├── Shop.Domain/         → references → (nothing)
│   │   └── (entities, value objects, domain rules — the core)
│   └── Shop.Infrastructure/ → references → Shop.Application, Shop.Domain
│       └── (EF Core DbContext, email client — interface IMPLEMENTATIONS)
└── tests/
    ├── Shop.UnitTests/         (fast: Domain + Application, fakes for interfaces)
    └── Shop.IntegrationTests/  (real HTTP + DB via WebApplicationFactory, Topic 146)
```

**Explanation:** The arrows only point inward — `Domain` references nothing, so business rules can't accidentally depend on EF Core or HTTP. Because references are compile-enforced, "the domain layer must not know about the database" is a build error, not a code-review hope. This is the vocabulary behind "Clean/Onion Architecture" questions (Topic 149); even teams that don't use those words usually split Api/Core/Infrastructure this way.

### Use case 2: working across projects

```bash
dotnet new sln -n Shop
dotnet new classlib -n Shop.Domain -o src/Shop.Domain
dotnet new webapi  -n Shop.Api    -o src/Shop.Api
dotnet sln add src/Shop.Domain src/Shop.Api
dotnet add src/Shop.Api reference src/Shop.Domain      # the dependency arrow
```

```xml
<!-- Directory.Build.props at the repo root — settings shared by ALL projects -->
<Project>
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>
</Project>
```

**Explanation:** Multi-project setup is CLI-scriptable end to end. `Directory.Build.props` is the underrated tool: one file setting `Nullable`, warnings-as-errors, and the framework version for every project — how teams keep 20 csproj files consistent (central package versioning via `Directory.Packages.props` is the same idea for NuGet versions). Internal code shares via project references; only genuinely separate products need NuGet packaging.

---

## 128. `Task` & `async`/`await`

### Definition

**`Task`** / **`Task<T>`** represent in-flight asynchronous work — .NET's promise (Topic 22). `async` methods `await` tasks: the thread is *released* during the wait and the method resumes when the task completes — same model as JS (Topic 23) with one big difference: .NET has a **thread pool**, so many awaits can resume in parallel, and blocking a thread wastes a real resource.

### Use case 1: async all the way

```csharp
public async Task<OrderSummary> GetSummaryAsync(int userId, CancellationToken ct)
{
    var user = await _db.Users.FindAsync([userId], ct)
               ?? throw new NotFoundException($"User {userId}");

    var orders = await _http.GetFromJsonAsync<List<Order>>(
        $"/api/orders?user={userId}", ct);

    return new OrderSummary(user.Name, orders!.Sum(o => o.Total));
}

// ❌ the cardinal sin — sync-over-async:
var summary = GetSummaryAsync(7, default).Result;    // blocks a thread; can DEADLOCK
// ✅ await it, and let async propagate up to the controller/endpoint:
var summary2 = await GetSummaryAsync(7, ct);
```

**Explanation:** Everything I/O-shaped (DB, HTTP, files) has an `...Async` method returning a `Task` — await it. The rule is "async all the way up": one `.Result`/`.Wait()` in the chain blocks a thread-pool thread (killing the scalability async exists for) and in some contexts deadlocks — *the* classic .NET production incident and interview question. Suffixing methods `Async` and accepting a `CancellationToken` are the platform conventions (cancellation is Topic 24/88's AbortSignal as a struct you pass along).

### Use case 2: parallel composition — same lesson as JS

```csharp
// ❌ sequential awaits serialize independent work (Topic 23's trap, verbatim):
var profile = await GetProfileAsync(id, ct);
var orders  = await GetOrdersAsync(id, ct);

// ✅ start both, await both:
var profileTask = GetProfileAsync(id, ct);   // calling starts the work
var ordersTask  = GetOrdersAsync(id, ct);
await Task.WhenAll(profileTask, ordersTask);
var dashboard = new Dashboard(profileTask.Result, ordersTask.Result);
// (.Result is safe AFTER completion — it only blocks on unfinished tasks)

await Task.Delay(1000, ct);                  // async sleep — never Thread.Sleep in async code
```

**Explanation:** `Task.WhenAll` ≈ `Promise.all` — total latency becomes the slowest call, not the sum. The whole mental model transfers from Part 5: hot tasks (started on creation), await = suspension point, exceptions surface at the await. .NET-specific notes: `Task.WhenAny` ≈ `Promise.race`; on `WhenAll` failure the *first* exception throws at the await (the rest hang off the task); and CPU-bound work goes to `Task.Run(...)` — the thread-pool sibling of Topic 90's workers.

---

## 129. Dependency Injection

### Definition

ASP.NET Core has DI built into its core: you **register** services against interfaces with a **lifetime** — **Singleton** (one instance ever), **Scoped** (one per HTTP request), **Transient** (new every resolution) — and the container constructs your classes, supplying constructor dependencies automatically. The three lifetimes and their interaction rules are *the* most reliable .NET interview question.

### Use case 1: register and consume

```csharp
// Program.cs — composition root:
builder.Services.AddSingleton<IClock, SystemClock>();          // stateless, shared
builder.Services.AddScoped<IOrderService, OrderService>();     // per-request
builder.Services.AddScoped<AppDbContext>();                    // EF context: ALWAYS scoped
builder.Services.AddTransient<IReportBuilder, ReportBuilder>();// cheap, stateful per-use

// Consumption — just declare what you need:
public class OrderService(AppDbContext db, IClock clock, ILogger<OrderService> logger)
    : IOrderService
{
    public async Task<Order> PlaceAsync(NewOrder req)
    {
        logger.LogInformation("Placing order for {ProductId}", req.ProductId);
        var order = new Order { PlacedAt = clock.UtcNow, /* ... */ };
        db.Orders.Add(order);
        await db.SaveChangesAsync();
        return order;
    }
}
```

**Explanation:** Nobody calls `new OrderService(...)` — the container builds the whole object graph when a request needs it, recursively resolving each constructor parameter. The payoffs: classes declare dependencies honestly (constructor = contract), tests substitute fakes per interface (Topic 117's seams), and lifetimes are managed for you (the scoped `DbContext` is disposed when the request ends). This *is* the architecture of ASP.NET Core — every framework facility (logging, config, hosted services) flows through the same container.

### Use case 2: lifetime rules — where the bugs live

```csharp
// ❌ captive dependency — singleton holding a scoped service:
builder.Services.AddSingleton<ReportCache>();      // lives forever...
public class ReportCache(AppDbContext db) { }      // ...holding a per-request DbContext
// The context is disposed after the first request; the singleton keeps the corpse.
// (ASP.NET Core's scope validation throws for this in Development — know why.)

// ✅ a singleton that needs scoped services creates scopes explicitly:
public class CleanupJob(IServiceScopeFactory scopeFactory) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        using var scope = scopeFactory.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        await db.Sessions.Where(s => s.ExpiresAt < DateTime.UtcNow).ExecuteDeleteAsync(ct);
    }
}
```

**Explanation:** The rule: a service may only depend on services with **equal or longer** lifetimes. The captive-dependency bug (singleton → scoped) is the canonical wrong answer interviews screen for, and the `IServiceScopeFactory` pattern is its canonical fix — background services (Topic 139) live outside any request, so they manufacture their own scope per unit of work. Quick heuristics: stateless/expensive-to-build → singleton (must be thread-safe!); anything touching `DbContext` → scoped; default to scoped when unsure.

---

## 130. Configuration & the Options Pattern

### Definition

.NET configuration merges layered sources — `appsettings.json`, `appsettings.{Environment}.json`, environment variables, user secrets, command line (later overrides earlier) — into one `IConfiguration` tree. The **options pattern** binds sections of it to typed classes (`IOptions<T>`), giving compile-time-safe, injectable, validated settings instead of magic strings.

### Use case 1: layered sources

```jsonc
// appsettings.json — safe defaults, committed
{
  "Smtp": { "Host": "localhost", "Port": 1025, "From": "dev@shop.local" },
  "ConnectionStrings": { "Default": "Host=localhost;Database=shop_dev" }
}
```

```bash
# Production overrides via environment variables — __ means section nesting:
Smtp__Host=smtp.sendgrid.net
ConnectionStrings__Default="Host=prod-db;Database=shop"

# Local secrets stay OUT of the repo (the .env equivalent, Topic 28):
dotnet user-secrets set "Smtp:Password" "dev-password"
```

**Explanation:** Same philosophy as Topic 28 — config from the environment, secrets out of source control — but built-in and layered: base file → environment file → user secrets (dev only) → env vars → CLI args, each overriding the last. The `__` convention maps flat env vars onto the JSON tree, which is how Docker/Kubernetes deployments configure .NET apps without touching files.

### Use case 2: typed options with validation

```csharp
public class SmtpOptions
{
    public const string Section = "Smtp";
    [Required] public string Host { get; init; } = "";
    [Range(1, 65535)] public int Port { get; init; } = 587;
    [Required, EmailAddress] public string From { get; init; } = "";
}

// Program.cs — bind + validate at STARTUP, not first use:
builder.Services.AddOptions<SmtpOptions>()
    .BindConfiguration(SmtpOptions.Section)
    .ValidateDataAnnotations()
    .ValidateOnStart();                       // bad config = app refuses to boot

// Inject the typed object — no IConfiguration string-digging in services:
public class EmailSender(IOptions<SmtpOptions> options) : IEmailSender
{
    private readonly SmtpOptions _smtp = options.Value;
    // _smtp.Host, _smtp.Port — typed, validated, refactorable
}
```

**Explanation:** `config["Smtp:Port"]` scattered through the codebase is stringly-typed and fails at first use, mid-request; the options pattern centralizes binding, validates eagerly (`ValidateOnStart` = Topic 28's fail-fast), and hands services a plain typed object. Interview nuance: `IOptions<T>` (singleton snapshot), `IOptionsSnapshot<T>` (re-read per request — picks up file changes), `IOptionsMonitor<T>` (change notifications for singletons) — knowing the trio exists is usually enough.

---

## 131. ASP.NET Core: Minimal APIs & Controllers

### Definition

ASP.NET Core is .NET's web framework. Two dialects for HTTP endpoints: **Minimal APIs** — lambda-based routes on the app (`app.MapGet(...)`, Express-like, modern default for services) — and **controllers** — classes with attribute-routed action methods (`[HttpGet]`), the conventional structure of larger/older codebases. Same pipeline underneath; you must read both.

### Use case 1: the same API in both dialects

```csharp
// ── Minimal API (Program.cs) ──
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IProductService, ProductService>();
var app = builder.Build();

app.MapGet("/api/products/{id:int}", async (int id, IProductService svc) =>
    await svc.GetAsync(id) is { } product
        ? Results.Ok(product)
        : Results.NotFound());                      // DI straight into the lambda

app.MapPost("/api/products", async (CreateProduct req, IProductService svc) =>
{
    var product = await svc.CreateAsync(req);       // req bound from JSON body
    return Results.Created($"/api/products/{product.Id}", product);
});

app.Run();
```

```csharp
// ── Controller equivalent ──
[ApiController]
[Route("api/[controller]")]                          // → /api/products
public class ProductsController(IProductService svc) : ControllerBase
{
    [HttpGet("{id:int}")]
    public async Task<ActionResult<Product>> Get(int id) =>
        await svc.GetAsync(id) is { } p ? Ok(p) : NotFound();

    [HttpPost]
    public async Task<ActionResult<Product>> Create(CreateProduct req)
    {
        var p = await svc.CreateAsync(req);
        return CreatedAtAction(nameof(Get), new { id = p.Id }, p);
    }
}
```

**Explanation:** Compare with Express (Topic 32): route templates with typed constraints (`{id:int}` rejects non-numbers with a 404 before your code runs), DI-resolved parameters instead of imports, and `Results.Ok/NotFound` mapping to proper status codes. Minimal APIs suit focused services; controllers offer conventions and filters that bigger apps lean on. Interviews care that you know both exist and that the *pipeline* (next topic) is shared.

### Use case 2: model binding & validation

```csharp
public record CreateProduct(
    [property: Required, MaxLength(100)] string Name,
    [property: Range(0.01, 100_000)] decimal Price,
    [property: Required] string Category);

// [ApiController] auto-validates: invalid body → 400 with problem details, action never runs.

// Binding sources at a glance:
app.MapGet("/api/search", (
    string q,                          // ?q=...        (query string)
    int page = 1,                      // ?page=2       (query, with default)
    [FromHeader(Name = "X-Tenant")] string? tenant = null) => ...);
```

**Explanation:** The framework deserializes route values, query strings, headers, and JSON bodies into typed parameters — Topic 33's `req.params`/`req.body` plumbing plus Zod-style validation (Topic 45) in one mechanism, driven by annotations. Errors return RFC "problem details" JSON automatically. For richer rules most teams add FluentValidation (Topic 148); the binding layer stays the same.

---

## 132. The Middleware Pipeline

### Definition

Every request flows through an ordered chain of **middleware** — each can act, call `next()` to continue, or short-circuit — exactly Express's model (Topic 33) with one critical addition: code *after* `await next()` runs on the **response's way back out**, so the pipeline is a true onion. Order of registration = order of execution, and misordering is the classic ASP.NET Core bug.

### Use case 1: the onion in action

```csharp
var app = builder.Build();

app.UseExceptionHandler("/error");      // 1st in = outermost = catches everything below
app.UseHttpsRedirection();
app.UseAuthentication();                // WHO are you  — must precede…
app.UseAuthorization();                 // …MAY you     — this
app.MapControllers();                   // terminal: dispatch to endpoints

// Custom middleware — timing, the canonical example:
app.Use(async (context, next) =>
{
    var sw = Stopwatch.StartNew();
    await next(context);                              // ↓ everything deeper runs here
    logger.LogInformation("{Method} {Path} → {Status} in {Ms}ms",
        context.Request.Method, context.Request.Path,
        context.Response.StatusCode, sw.ElapsedMilliseconds);   // ← response path
});
```

**Explanation:** The timing middleware demonstrates the onion: pre-`next` code runs request-inward, post-`next` code runs response-outward — which is why the *exception handler registers first* (its `catch` must wrap everything deeper) and why auth must precede the endpoints it protects. In Express this response-path behavior requires event listeners; here it's just the lines after `await next()`.

### Use case 2: short-circuiting and centralized error handling

```csharp
// Short-circuit: API-key gate that never calls next() for bad requests:
app.Use(async (ctx, next) =>
{
    if (!ctx.Request.Headers.TryGetValue("X-Api-Key", out var key) || !IsValid(key))
    {
        ctx.Response.StatusCode = StatusCodes.Status401Unauthorized;
        await ctx.Response.WriteAsJsonAsync(new { error = "Invalid API key" });
        return;                                   // pipeline stops HERE
    }
    await next(ctx);
});

// Centralized exceptions → RFC 7807 problem details (Topic 33's error middleware):
app.UseExceptionHandler(b => b.Run(async ctx =>
{
    var ex = ctx.Features.Get<IExceptionHandlerFeature>()?.Error;
    ctx.Response.StatusCode = ex is NotFoundException ? 404 : 500;
    await ctx.Response.WriteAsJsonAsync(new ProblemDetails
    {
        Status = ctx.Response.StatusCode,
        Title = ex is NotFoundException ? ex.Message : "An unexpected error occurred",
    });          // 500s stay vague — never leak stack traces (same rule as Topic 33)
}));
```

**Explanation:** Not calling `next` ends the request — auth gates, rate limiters, and health checks all short-circuit. The exception handler gives one place where domain exceptions (like `NotFoundException` thrown from any service) map to status codes — services throw meaningfully, controllers stay clean, the boundary translates. This "exceptions for control flow *to the boundary*" style is idiomatic ASP.NET Core and pairs with Topic 119's guidance.

---

## 133. Logging with `ILogger`

### Definition

`ILogger<T>` is the built-in, DI-injected logging abstraction: **leveled** (Trace → Critical), **structured** (named template placeholders captured as data, not just interpolated text), and **category-based** (the `T` names the source, and levels are configurable per category). Providers (console, Serilog → Seq/ELK, App Insights) plug in without touching call sites.

### Use case 1: structured logging done right

```csharp
public class PaymentService(ILogger<PaymentService> logger)
{
    public async Task ChargeAsync(Order order)
    {
        // ✅ message TEMPLATE — named placeholders become searchable fields:
        logger.LogInformation("Charging {Amount} for order {OrderId}", order.Total, order.Id);

        // ❌ interpolation destroys the structure — just a string now:
        logger.LogInformation($"Charging {order.Total} for order {order.Id}");

        try { await _gateway.ChargeAsync(order); }
        catch (PaymentException ex)
        {
            // exception as the FIRST argument — stack trace captured properly:
            logger.LogError(ex, "Charge failed for order {OrderId}", order.Id);
            throw;
        }
    }
}
```

**Explanation:** The template syntax looks like interpolation but isn't: `{OrderId}` is captured as a *field* (`OrderId=42`) alongside the rendered message, so the log backend can answer "all events for order 42" — Topic 147's structured-logging idea, built into the abstraction. The `$"..."` version is the most common .NET logging mistake (and an analyzer warning): same output to the eye, useless to query.

### Use case 2: levels and per-category configuration

```jsonc
// appsettings.json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",          // mute framework request noise
      "Microsoft.EntityFrameworkCore.Database.Command": "Information"  // see SQL (dev!)
    }
  }
}
```

```text
Level guide (the question is "what level would you log X at?"):
Trace/Debug — diagnostic detail, off in prod by default
Information — business events: "order 42 placed" — the prod baseline
Warning     — something off but handled: retry succeeded, deprecated call
Error       — an operation FAILED: exception, request 500s
Critical    — the app itself is in trouble: can't reach DB, startup failure
```

**Explanation:** Categories default to the fully-qualified class name (via `ILogger<T>`), and configuration tunes verbosity per namespace prefix — crank your own code to Debug while keeping framework chatter at Warning, no redeploy needed (config reload). The EF category shown is the standard trick to see generated SQL during development (Topic 142). Production stacks typically route `ILogger` through Serilog to a queryable sink — covered in Topic 147.

---

## 134. Resource Management: `IDisposable` & `using`

### Definition

The GC reclaims *memory*, but not external resources — file handles, sockets, DB connections — and not promptly. **`IDisposable`** is the contract for "I hold something that must be released deterministically"; **`using`** guarantees `Dispose()` runs even on exceptions (`try/finally` sugar — Topic 20's cleanup discipline as a keyword). `IAsyncDisposable`/`await using` is the async variant.

### Use case 1: using declarations everywhere

```csharp
public async Task<List<string>> ReadLinesAsync(string path)
{
    using var reader = new StreamReader(path);        // disposed when scope exits —
    var lines = new List<string>();                   // even if an exception throws
    while (await reader.ReadLineAsync() is { } line)
        lines.Add(line);
    return lines;
}

await using var transaction = await db.Database.BeginTransactionAsync(ct);
// ... work ...
await transaction.CommitAsync(ct);                    // not committed? rollback on dispose

// What DI handles for you: scoped/transient IDisposables (DbContext!) are
// disposed automatically at scope end — never `using` an injected dependency.
```

**Explanation:** The `using` declaration (no braces, C# 8) disposes at scope exit — the everyday form. Files, streams, HTTP responses, DB transactions: if it implements `IDisposable` and *you created it*, you dispose it (CA2000 analyzer enforces this). The DI note is the subtle half: the *container* owns injected services' lifetimes — disposing an injected `DbContext` yourself causes "disposed object" errors for the next user in the scope.

### Use case 2: implementing it, and the finalizer question

```csharp
public sealed class TempWorkspace : IDisposable
{
    public string Path { get; } = Directory.CreateTempSubdirectory().FullName;
    private bool _disposed;

    public void Dispose()
    {
        if (_disposed) return;                  // Dispose must be safe to call twice
        Directory.Delete(Path, recursive: true);
        _disposed = true;
    }
}

using var ws = new TempWorkspace();             // caller's side is one keyword
```

```text
The interview question: "Dispose vs finalizer?"
- Dispose: deterministic, called by user code/using — the mechanism you use.
- Finalizer (~ClassName): GC-triggered, timing unknown, costs an extra GC
  generation — ONLY as a safety net for raw OS handles, and in modern code
  SafeHandle replaces even that. Practical answer: implement IDisposable,
  seal the class, skip the finalizer; the full Dispose(bool) pattern is
  for unsealed classes holding unmanaged resources — rare.
```

**Explanation:** For managed-only resources (the overwhelmingly common case) `Dispose` is just "release what I hold, idempotently." The finalizer discussion is a .NET interview ritual: know *why* you almost never write one (nondeterministic, performance cost, `SafeHandle` exists) rather than memorizing the ceremonial pattern. Forgotten disposal of pooled resources (DB connections) shows up as pool exhaustion under load — the .NET cousin of Topic 63's `finally { client.release() }`.

---

## 135. `HttpClient`, JSON & Calling External APIs

### Definition

**`HttpClient`** is .NET's HTTP client; in DI apps you get it via **`IHttpClientFactory`** (typed clients), which manages connection pooling and avoids the famous socket-exhaustion pitfall. **`System.Text.Json`** is the built-in serializer (`JsonSerializer`, `[JsonPropertyName]`, source generation). Together they're Topic 24 (fetch) for the server side.

### Use case 1: a typed client — the standard pattern

```csharp
// Program.cs — register a typed client:
builder.Services.AddHttpClient<GitHubClient>(client =>
{
    client.BaseAddress = new Uri("https://api.github.com/");
    client.DefaultRequestHeaders.UserAgent.ParseAdd("shop-api");
    client.Timeout = TimeSpan.FromSeconds(10);
});

public class GitHubClient(HttpClient http)
{
    public async Task<RepoInfo?> GetRepoAsync(string owner, string repo, CancellationToken ct)
    {
        var response = await http.GetAsync($"repos/{owner}/{repo}", ct);
        if (response.StatusCode == HttpStatusCode.NotFound) return null;
        response.EnsureSuccessStatusCode();                  // throw on other non-2xx
        return await response.Content.ReadFromJsonAsync<RepoInfo>(ct);
    }

    public Task<HttpResponseMessage> CreateIssueAsync(NewIssue issue, CancellationToken ct) =>
        http.PostAsJsonAsync("repos/owner/repo/issues", issue, ct);   // serializes for you
}
```

**Explanation:** The factory answers the interview classic "why not `new HttpClient()` per request?" — each instance owns a connection pool; churning them leaks sockets (exhaustion under load), while one static instance never picks up DNS changes; the factory pools handlers and rotates them, solving both. Like fetch (Topic 24), non-2xx is not an exception — handle expected statuses explicitly, `EnsureSuccessStatusCode` for the rest. Resilience (retries, circuit breakers) attaches here via Polly — Topic 150.

### Use case 2: System.Text.Json essentials

```csharp
var options = new JsonSerializerOptions
{
    PropertyNamingPolicy = JsonNamingPolicy.CamelCase,    // C# PascalCase ↔ JSON camelCase
    PropertyNameCaseInsensitive = true,
};

public record RepoInfo(
    string Name,
    [property: JsonPropertyName("stargazers_count")] int Stars,   // map ugly names
    DateTime? PushedAt);

var repo = JsonSerializer.Deserialize<RepoInfo>(json, options);
var body = JsonSerializer.Serialize(repo, options);

// ASP.NET Core uses these defaults automatically for request/response bodies —
// camelCase JSON ↔ PascalCase C# works without configuration.
```

**Explanation:** The serializer is Topic 15's `JSON.parse/stringify` with types: deserialization *validates shape implicitly* (wrong types throw `JsonException`; missing properties become defaults — pair with `required` properties, Topic 112, for strictness). `[JsonPropertyName]` handles APIs whose naming you don't control. Know the casing bridge: .NET properties are PascalCase, JSON convention is camelCase, and the framework translates at the HTTP boundary — newcomers burn an afternoon on this exactly once.

---

**Next:** [Part 22 — Advanced .NET](22-advanced-dotnet.md) · **Back to:** [Table of Contents](README.md)
