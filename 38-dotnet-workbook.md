# .NET Workbook — Build the Fundamentals

Five exercises that assemble a small but real Web API, layer by layer. Each has hints, a full solution, and an explanation. Start from `dotnet new web -n TaskApi` and build forward — each exercise extends the last.

---

## Exercise 1 — Minimal API CRUD (endpoints, model binding, status codes)

**Task:** An in-memory task API: `GET /tasks`, `GET /tasks/{id}` (404 when missing), `POST /tasks` (201 + Location), `DELETE /tasks/{id}` (204 / 404). Tasks: `{ Id, Title, Done }`. Reject a POST with an empty title (400).

<details><summary>Hints</summary>

1. Storage for now: a `List<TaskItem>` + a counter (we'll fix the design later).
2. `Results.NotFound() / Created($"/tasks/{t.Id}", t) / NoContent() / BadRequest(...)`.
3. The POST body binds automatically: `(CreateTask req) => ...` with a record.
</details>

**Solution:**

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

var tasks = new List<TaskItem>();
var nextId = 1;

app.MapGet("/tasks", () => tasks);

app.MapGet("/tasks/{id:int}", (int id) =>
    tasks.FirstOrDefault(t => t.Id == id) is { } task
        ? Results.Ok(task)
        : Results.NotFound());

app.MapPost("/tasks", (CreateTask req) =>
{
    if (string.IsNullOrWhiteSpace(req.Title))
        return Results.BadRequest(new { error = "Title is required" });

    var task = new TaskItem(nextId++, req.Title.Trim(), false);
    tasks.Add(task);
    return Results.Created($"/tasks/{task.Id}", task);
});

app.MapDelete("/tasks/{id:int}", (int id) =>
    tasks.RemoveAll(t => t.Id == id) > 0 ? Results.NoContent() : Results.NotFound());

app.Run();

public record TaskItem(int Id, string Title, bool Done);
public record CreateTask(string Title);
```

**Why it works:** route templates with `{id:int}` constrain and bind the parameter (non-numeric → automatic 404); the JSON body deserializes into `CreateTask` because a complex parameter defaults to body binding. Status codes carry the semantics — `201` with a `Location` header for creation, `204` for successful deletion with nothing to say. Records as DTOs keep request/response shapes immutable and one line each. The `is { } task` pattern handles find-or-404 in a single expression.

**Test it:** `dotnet run`, then `curl -s localhost:5000/tasks -X POST -H "Content-Type: application/json" -d '{"title":"learn DI"}'`.

---

## Exercise 2 — Extract a Service Behind an Interface (DI, lifetimes)

**Task:** The endpoint lambdas know too much. Extract `ITaskService` (`GetAll`, `Get`, `Create`, `Delete`) with an in-memory implementation, register it in DI, and inject it into the endpoints. Decide and justify the lifetime. Make the id generation safe for concurrent requests.

<details><summary>Hints</summary>

1. In-memory state must survive across requests → which lifetime?
2. A singleton's state is touched by parallel threads → `ConcurrentDictionary` + `Interlocked`.
3. Endpoints receive the service as a parameter — DI fills it in.
</details>

**Solution:**

```csharp
public interface ITaskService
{
    IReadOnlyList<TaskItem> GetAll();
    TaskItem? Get(int id);
    TaskItem Create(string title);
    bool Delete(int id);
}

public class InMemoryTaskService : ITaskService
{
    private readonly ConcurrentDictionary<int, TaskItem> _store = new();
    private int _nextId;

    public IReadOnlyList<TaskItem> GetAll() => _store.Values.OrderBy(t => t.Id).ToList();
    public TaskItem? Get(int id) => _store.GetValueOrDefault(id);

    public TaskItem Create(string title)
    {
        var id = Interlocked.Increment(ref _nextId);     // atomic across threads
        var task = new TaskItem(id, title, false);
        _store[id] = task;
        return task;
    }

    public bool Delete(int id) => _store.TryRemove(id, out _);
}

// Program.cs:
builder.Services.AddSingleton<ITaskService, InMemoryTaskService>();

app.MapGet("/tasks", (ITaskService svc) => svc.GetAll());
app.MapGet("/tasks/{id:int}", (int id, ITaskService svc) =>
    svc.Get(id) is { } t ? Results.Ok(t) : Results.NotFound());
app.MapPost("/tasks", (CreateTask req, ITaskService svc) =>
    string.IsNullOrWhiteSpace(req.Title)
        ? Results.BadRequest(new { error = "Title is required" })
        : Results.Created($"/tasks/{0}", svc.Create(req.Title.Trim())));
app.MapDelete("/tasks/{id:int}", (int id, ITaskService svc) =>
    svc.Delete(id) ? Results.NoContent() : Results.NotFound());
```

**Why it works:** **Singleton** is the right lifetime *because* the data must outlive requests — and that decision immediately creates thread-safety obligations: parallel requests share this instance, so the naive `List` + `nextId++` from Exercise 1 was a race. `ConcurrentDictionary` serializes the map operations and `Interlocked.Increment` makes id generation atomic. The interface is the payoff seam: endpoints depend on the contract, so Exercise 4 swaps in EF without touching them, and tests can substitute a fake. This singleton-forces-thread-safety chain is the .NET mental shift from Node in one exercise.

---

## Exercise 3 — Cross-Cutting Concerns (middleware, error handling, logging, options)

**Task:** Add: (a) a request-logging middleware (method, path, status, ms — *structured*); (b) a global exception handler returning problem-details JSON (500, no stack traces leaked); (c) a `TasksOptions` config section with `MaxTitleLength` (default 100), validated at startup, enforced in POST.

<details><summary>Hints</summary>

1. (a) timing = onion: stopwatch before `await next`, log after.
2. (b) `app.UseExceptionHandler(...)` registered *first*.
3. (c) `AddOptions<TasksOptions>().BindConfiguration("Tasks").ValidateDataAnnotations().ValidateOnStart()`; inject `IOptions<TasksOptions>` into the endpoint.
</details>

**Solution:**

```csharp
public class TasksOptions
{
    [Range(1, 500)] public int MaxTitleLength { get; init; } = 100;
}

// Program.cs — registrations:
builder.Services.AddOptions<TasksOptions>()
    .BindConfiguration("Tasks")
    .ValidateDataAnnotations()
    .ValidateOnStart();
builder.Services.AddProblemDetails();

var app = builder.Build();

// (b) outermost — first registered wraps everything:
app.UseExceptionHandler(b => b.Run(async ctx =>
{
    var ex = ctx.Features.Get<IExceptionHandlerFeature>()?.Error;
    app.Logger.LogError(ex, "Unhandled exception for {Path}", ctx.Request.Path);
    ctx.Response.StatusCode = 500;
    await ctx.Response.WriteAsJsonAsync(new { title = "An unexpected error occurred", status = 500 });
}));

// (a) the timing onion:
app.Use(async (ctx, next) =>
{
    var sw = Stopwatch.StartNew();
    await next(ctx);
    app.Logger.LogInformation("{Method} {Path} → {Status} in {ElapsedMs}ms",
        ctx.Request.Method, ctx.Request.Path, ctx.Response.StatusCode, sw.ElapsedMilliseconds);
});

// (c) options injected into the endpoint:
app.MapPost("/tasks", (CreateTask req, ITaskService svc, IOptions<TasksOptions> opt) =>
{
    var title = req.Title?.Trim() ?? "";
    if (title.Length == 0)
        return Results.BadRequest(new { error = "Title is required" });
    if (title.Length > opt.Value.MaxTitleLength)
        return Results.BadRequest(new { error = $"Title exceeds {opt.Value.MaxTitleLength} chars" });
    return Results.Created("/tasks", svc.Create(title));
});
```

```jsonc
// appsettings.json
{ "Tasks": { "MaxTitleLength": 80 } }
```

**Why it works:** the exception handler registers first so it's the *outermost* onion layer — anything thrown anywhere deeper unwinds into it; the response is intentionally vague (log the details, never ship the stack trace). The logger line uses **template placeholders, not interpolation** — `Method`/`Path`/`Status`/`ElapsedMs` become queryable fields. The options pattern turns a config value into a typed, validated, injectable object: misconfigure `MaxTitleLength` to 9999 and the app refuses to boot, which is infinitely better than discovering it per-request. Test the handler by adding a `/boom` endpoint that throws.

---

## Exercise 4 — Swap In EF Core + SQLite (DbContext, migrations, async queries)

**Task:** Replace the in-memory service with EF Core on SQLite: a `TaskDbContext`, a migration, and an `EfTaskService : ITaskService` (now with async methods — adjust the interface). Endpoints must not change beyond `await`. Apply: `AsNoTracking` for reads, proper lifetime for the context.

<details><summary>Hints</summary>

1. `dotnet add package Microsoft.EntityFrameworkCore.Sqlite` (+ `Design` for migrations).
2. The interface goes async: `Task<TaskItem?> GetAsync(int id)` etc. — propagate `await`.
3. `AddDbContext` registers scoped; the service must be **scoped too** (a singleton holding it = captive dependency).
</details>

**Solution:**

```csharp
public class TaskDbContext(DbContextOptions<TaskDbContext> options) : DbContext(options)
{
    public DbSet<TaskRow> Tasks => Set<TaskRow>();
}

public class TaskRow                       // EF wants settable properties + a key
{
    public int Id { get; set; }
    public required string Title { get; set; }
    public bool Done { get; set; }
}

public interface ITaskService
{
    Task<IReadOnlyList<TaskItem>> GetAllAsync();
    Task<TaskItem?> GetAsync(int id);
    Task<TaskItem> CreateAsync(string title);
    Task<bool> DeleteAsync(int id);
}

public class EfTaskService(TaskDbContext db) : ITaskService
{
    public async Task<IReadOnlyList<TaskItem>> GetAllAsync() =>
        await db.Tasks.AsNoTracking()
            .OrderBy(t => t.Id)
            .Select(t => new TaskItem(t.Id, t.Title, t.Done))
            .ToListAsync();

    public async Task<TaskItem?> GetAsync(int id) =>
        await db.Tasks.AsNoTracking()
            .Where(t => t.Id == id)
            .Select(t => new TaskItem(t.Id, t.Title, t.Done))
            .FirstOrDefaultAsync();

    public async Task<TaskItem> CreateAsync(string title)
    {
        var row = new TaskRow { Title = title };
        db.Tasks.Add(row);
        await db.SaveChangesAsync();                  // Id populated by the DB
        return new TaskItem(row.Id, row.Title, row.Done);
    }

    public async Task<bool> DeleteAsync(int id) =>
        await db.Tasks.Where(t => t.Id == id).ExecuteDeleteAsync() > 0;
}

// Program.cs:
builder.Services.AddDbContext<TaskDbContext>(o =>
    o.UseSqlite(builder.Configuration.GetConnectionString("Default") ?? "Data Source=tasks.db"));
builder.Services.AddScoped<ITaskService, EfTaskService>();      // scoped, NOT singleton!

// endpoints just gain await:
app.MapGet("/tasks/{id:int}", async (int id, ITaskService svc) =>
    await svc.GetAsync(id) is { } t ? Results.Ok(t) : Results.NotFound());
```

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

**Why it works:** the interface seam from Exercise 2 pays off — endpoints change only by `await`; the storage swap is invisible to them. The lifetime change is the critical detail: the EF context is scoped (one unit of work per request, not thread-safe), so the service holding it must be scoped too — keeping it singleton would be the captive-dependency bug from the drills, live. Reads use `AsNoTracking` + `Select` projection (no tracking tax, only needed columns); the delete is a single `DELETE WHERE` via `ExecuteDeleteAsync` instead of load-then-remove. Note the entity (`TaskRow`, mutable, EF's needs) is separate from the API DTO (`TaskItem` record) — letting each layer have the shape it wants.

---

## Exercise 5 — Test It (xUnit, WebApplicationFactory)

**Task:** (a) Unit-test the title validation logic (extract it into a pure function first). (b) Integration-test the API end-to-end with `WebApplicationFactory`: POST → 201, GET returns it, POST empty title → 400, GET missing → 404. Use a per-test-run SQLite file (or in-memory SQLite with an open connection).

<details><summary>Hints</summary>

1. Extracting `TitleValidator.Validate(string?, int max)` makes (a) trivial — pure in, result out.
2. `WebApplicationFactory<Program>` needs `public partial class Program {}` at the end of Program.cs.
3. Override the DbContext registration in `ConfigureWebHost` to point at a test database.
</details>

**Solution:**

```csharp
// (a) the extracted pure function + its tests:
public static class TitleValidator
{
    public static (bool Ok, string? Error) Validate(string? title, int max)
    {
        var t = title?.Trim() ?? "";
        if (t.Length == 0)   return (false, "Title is required");
        if (t.Length > max)  return (false, $"Title exceeds {max} chars");
        return (true, null);
    }
}

public class TitleValidatorTests
{
    [Theory]
    [InlineData(null, false)]
    [InlineData("", false)]
    [InlineData("   ", false)]
    [InlineData("ok", true)]
    public void Requires_a_nonempty_title(string? input, bool expected) =>
        Assert.Equal(expected, TitleValidator.Validate(input, 100).Ok);

    [Fact]
    public void Enforces_max_length()
    {
        var (ok, error) = TitleValidator.Validate(new string('x', 101), 100);
        Assert.False(ok);
        Assert.Contains("100", error);
    }
}
```

```csharp
// (b) integration tests:
public class ApiFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            services.RemoveAll<DbContextOptions<TaskDbContext>>();
            services.AddDbContext<TaskDbContext>(o =>
                o.UseSqlite($"Data Source=test-{Guid.NewGuid():N}.db"));

            using var scope = services.BuildServiceProvider().CreateScope();
            scope.ServiceProvider.GetRequiredService<TaskDbContext>()
                 .Database.EnsureCreated();
        });
    }
}

public class TasksApiTests(ApiFactory factory) : IClassFixture<ApiFactory>
{
    private readonly HttpClient _client = factory.CreateClient();

    [Fact]
    public async Task Post_then_get_round_trips()
    {
        var post = await _client.PostAsJsonAsync("/tasks", new { title = "write tests" });
        Assert.Equal(HttpStatusCode.Created, post.StatusCode);
        var created = await post.Content.ReadFromJsonAsync<TaskItem>();

        var get = await _client.GetFromJsonAsync<TaskItem>($"/tasks/{created!.Id}");
        Assert.Equal("write tests", get!.Title);
    }

    [Fact]
    public async Task Empty_title_is_rejected()
    {
        var res = await _client.PostAsJsonAsync("/tasks", new { title = "  " });
        Assert.Equal(HttpStatusCode.BadRequest, res.StatusCode);
    }

    [Fact]
    public async Task Missing_task_is_404()
    {
        var res = await _client.GetAsync("/tasks/99999");
        Assert.Equal(HttpStatusCode.NotFound, res.StatusCode);
    }
}
```

**Why it works:** the two test layers do different jobs. The unit tests run in microseconds against a *pure function* — extracting validation out of the endpoint made it testable without HTTP or a database, and `[Theory]` rows put the boundary cases (null, empty, whitespace, max) on record. The integration tests boot the *real* app — routing, binding, middleware, EF, actual SQL — through `WebApplicationFactory`, with one surgical override (the database location); they catch the wiring bugs unit tests structurally can't (wrong route, missing registration, bad status code). The round-trip test asserts behavior the way a client experiences it. This pyramid — many fast pure tests, a few real end-to-end ones — is the testing strategy in miniature.

---

## What you've built

One small API, evolved the way real services evolve: endpoints → service seam → cross-cutting middleware/config → real database → tests. Every .NET fundamental got load-bearing use: model binding, status codes, DI lifetimes (and the singleton→scoped shift EF forces), the middleware onion, structured logging, validated options, EF queries done right, and the two-layer test pyramid.

**Next steps:** add `Done` toggling with `ExecuteUpdateAsync`; protect the write endpoints with an API-key middleware (drill D3); then re-read [Part 22](22-advanced-dotnet.md) — the advanced topics will now map onto code you own.
