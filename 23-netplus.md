# Part 23 — .NET Plus: The Ecosystem

The libraries and patterns around the platform that .NET interviews treat as assumed knowledge: Entity Framework Core above all, the testing stack (xUnit, Moq/NSubstitute, FluentAssertions, WebApplicationFactory), Serilog, FluentValidation/AutoMapper, MediatR & architecture vocabulary, and the production toolkit (Polly, health checks, OpenAPI).

---

## 141. Entity Framework Core: DbContext, Entities & Migrations

### Definition

**EF Core** is .NET's standard ORM: entity classes map to tables, **`DbContext`** is your unit of work and gateway (a `DbSet<T>` per table), LINQ queries translate to SQL, and **migrations** version the schema from your model (Topic 110's discipline, generated from code). It's the single most-asked library in .NET interviews.

### Use case 1: the model and the context

```csharp
public class Order
{
    public int Id { get; set; }
    public required string CustomerEmail { get; set; }
    public decimal Total { get; set; }
    public DateTime PlacedAt { get; set; }
    public List<OrderItem> Items { get; set; } = [];     // navigation: one-to-many (Topic 58)
}

public class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options)
{
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<OrderItem> OrderItems => Set<OrderItem>();

    protected override void OnModelCreating(ModelBuilder b)
    {
        b.Entity<Order>(e =>
        {
            e.Property(o => o.Total).HasPrecision(10, 2);       // NUMERIC(10,2) — Topic 57!
            e.Property(o => o.CustomerEmail).HasMaxLength(320);
            e.HasIndex(o => o.PlacedAt);                        // Topic 64's indexes
            e.HasMany(o => o.Items).WithOne().OnDelete(DeleteBehavior.Cascade);
        });
    }
}

// Program.cs:
builder.Services.AddDbContext<AppDbContext>(o =>
    o.UseNpgsql(builder.Configuration.GetConnectionString("Default")));   // scoped (Topic 129)
```

**Explanation:** Conventions do most mapping (`Id` → primary key, `OrderId` → foreign key); the fluent API in `OnModelCreating` handles the rest — and everything from Part 9 applies underneath: `HasPrecision` is the decimal-for-money rule, `HasIndex` is Topic 64, `OnDelete` is Topic 58's cascade decision. The context is registered scoped — one per request, tracking changes for that unit of work — and is *not thread-safe*, which is why sharing one across parallel tasks is a famous crash.

### Use case 2: migrations and saving

```bash
dotnet ef migrations add AddOrderTable     # diff model vs last snapshot → migration code
dotnet ef database update                  # apply pending migrations
dotnet ef migrations script --idempotent   # SQL script for production pipelines
```

```csharp
// Change tracking: load → mutate → SaveChanges figures out the UPDATEs
var order = await db.Orders.Include(o => o.Items).FirstAsync(o => o.Id == id);
order.Total = order.Items.Sum(i => i.Price * i.Qty);
order.Items.Add(new OrderItem { Sku = "B7", Qty = 1, Price = 25m });
await db.SaveChangesAsync();        // one transaction: UPDATE order + INSERT item

// SaveChanges IS your transaction boundary for a single context —
// explicit BeginTransactionAsync only when multiple SaveChanges must be atomic (Topic 63).
```

**Explanation:** Migrations give you Topic 110's workflow generated from the model — review the generated code like any other diff (and still apply the expand–migrate–contract staging for production renames; EF generates a *drop-and-add* for a renamed property unless you correct it to `RenameColumn`). The tracking demo is EF's core magic: entities loaded through the context are watched, and `SaveChanges` computes the minimal SQL inside one transaction. That magic has a cost — the next topic.

---

## 142. EF Core Querying & Performance

### Definition

EF translates LINQ (Topic 116) into SQL at enumeration — so deferred execution (Topic 116's #1 question) now decides *what SQL runs*. The performance levers every interview probes: **`AsNoTracking`** for read-only queries, **`Include` vs lazy-loading N+1** (Topic 108 in ORM form), **projection with `Select`**, and knowing what *can't* translate.

### Use case 1: the IQueryable line — where SQL gets decided

```csharp
// Composing IQueryable = composing SQL (nothing has run yet):
var query = db.Orders.Where(o => o.PlacedAt > cutoff);          // still building
if (status is not null) query = query.Where(o => o.Status == status);

var page = await query
    .OrderByDescending(o => o.PlacedAt)
    .Skip(40).Take(20)
    .Select(o => new OrderSummary(o.Id, o.Total, o.Items.Count))  // SQL computes Count!
    .ToListAsync(ct);          // ← ONE SQL query, with WHERE/ORDER/LIMIT/projection

// ❌ the catastrophic version — filtering AFTER materialization:
var all = await db.Orders.ToListAsync(ct);                       // SELECT * (entire table!)
var recent = all.Where(o => o.PlacedAt > cutoff).Take(20);       // filtered in app memory
```

**Explanation:** Everything before `ToListAsync` is `IQueryable` — an expression tree EF compiles to SQL; everything after is plain in-memory LINQ. The two versions look almost identical and differ by *the whole table over the network*. Corollaries: project early (`Select` into a DTO fetches only needed columns — `SELECT id, total` not `SELECT *`, Topic 56), and a C# method EF can't translate either throws or (worse, historically) silently switched to client evaluation — keep query lambdas to translatable expressions.

### Use case 2: tracking, N+1, and the split between reads and writes

```csharp
// Read-only? Skip the change tracker — meaningfully faster, less memory:
var report = await db.Orders.AsNoTracking()
    .Where(o => o.PlacedAt > cutoff)
    .ToListAsync(ct);

// N+1, EF edition (Topic 108):
foreach (var order in await db.Orders.ToListAsync(ct))
    Console.WriteLine(order.Items.Count);          // ❌ lazy-load: one query PER order
                                                   //    (or 0 if not configured — NullRef!)
var orders = await db.Orders
    .Include(o => o.Items)                          // ✅ eager: JOIN, one round trip
    .ToListAsync(ct);

// Modern bulk operations — no load-modify-save loop:
await db.Sessions.Where(s => s.ExpiresAt < now).ExecuteDeleteAsync(ct);
await db.Products.Where(p => p.CategoryId == 7)
    .ExecuteUpdateAsync(s => s.SetProperty(p => p.Price, p => p.Price * 0.9m), ct);
```

**Explanation:** The interview checklist in one block: `AsNoTracking` for every query that won't be saved (tracking exists to detect *your* edits — pure reads pay for nothing); `Include` is the eager-loading fix for ORM N+1 (Topic 108's exact disease — and `AsSplitQuery` when multiple Includes multiply rows into a "cartesian explosion"); `ExecuteUpdate/Delete` (EF 7+) runs set-based SQL (Topic 59) instead of fetching entities to change them. Debugging tool: log generated SQL (Topic 133's EF category) — *reading* what your LINQ became is the habit that catches all of the above.

---

## 143. Dapper & the "EF vs Dapper" Question

### Definition

**Dapper** is a micro-ORM: you write the SQL, it maps rows to objects — fast, transparent, zero magic. The "EF Core vs Dapper" trade-off discussion is a fixed star of .NET interviews, and many real codebases use both: EF for the write-side domain model, Dapper for hot read paths and reporting.

### Use case 1: Dapper in practice

```csharp
public class OrderReadRepository(NpgsqlDataSource dataSource)
{
    public async Task<IReadOnlyList<OrderSummary>> GetRecentAsync(int days)
    {
        await using var conn = await dataSource.OpenConnectionAsync();
        var rows = await conn.QueryAsync<OrderSummary>("""
            SELECT o.id, o.total, u.name AS customer_name, COUNT(i.id) AS item_count
            FROM orders o
            JOIN users u ON u.id = o.user_id
            LEFT JOIN order_items i ON i.order_id = o.id
            WHERE o.placed_at > NOW() - @days * INTERVAL '1 day'
            GROUP BY o.id, o.total, u.name
            ORDER BY o.placed_at DESC
            """,
            new { days });                      // parameterized — Topic 65, always
        return rows.AsList();
    }
}
```

**Explanation:** It's Topic 65's parameterized-query layer with automatic row→object mapping (snake_case→PascalCase via `MatchNamesWithUnderscores`). Everything from Part 9/18 is in your hands and in plain sight: the JOIN strategy, the GROUP BY, the exact columns. That's the appeal — for complex reporting SQL (window functions, CTEs — Topics 106–107), writing it directly beats coaxing a LINQ provider into generating it.

### Use case 2: the trade-off answer

```text
EF Core gives you: change tracking & unit of work, migrations, LINQ type safety
(refactor a property → queries update), Include graphs — productivity on the
WRITE side and standard CRUD.
Its costs: SQL is generated (must be reviewed), tracking overhead, the
N+1/cartesian traps (Topic 142), a learning curve of behaviors.

Dapper gives you: total SQL control, top performance, nothing hidden.
Its costs: you write everything (joins, mapping for graphs), SQL strings
don't refactor with the code, no migrations (pair with FluentMigrator/DbUp).

The senior answer: not either/or — CQRS-flavored splits (Topic 149) use
EF for commands (domain model, transactions) and Dapper for queries
(DTO projections, reports). And EF's raw-SQL escape hatches
(FromSqlInterpolated, ExecuteSqlAsync) cover one-off needs without adding Dapper.
```

**Explanation:** The question isn't really about libraries — it's a proxy for whether you understand what an ORM does for you and what it costs. Anchor the answer in mechanisms (tracking, SQL generation, round trips) rather than vibes ("Dapper is faster"), mention that both end at the same parameterized ADO.NET layer, and land on the pragmatic both-where-each-fits position.

---

## 144. Testing with xUnit

### Definition

**xUnit** is the de-facto .NET test framework (NUnit and MSTest exist; concepts transfer): `[Fact]` marks a test, `[Theory]` + `[InlineData]` parameterize it (one test, many cases), constructor/`IDisposable` handle per-test setup/teardown, and `dotnet test` runs everything. Test naming and the Arrange-Act-Assert structure are conventions interviewers read as fluency signals.

### Use case 1: Facts, Theories, AAA

```csharp
public class DiscountCalculatorTests
{
    private readonly DiscountCalculator _sut = new();      // fresh instance PER TEST
                                                            // (xUnit news up the class each time)
    [Fact]
    public void Orders_over_100_get_free_shipping()
    {
        // Arrange
        var order = new OrderBuilder().WithTotal(150m).Build();

        // Act
        var shipping = _sut.ShippingCost(order);

        // Assert
        Assert.Equal(0m, shipping);
    }

    [Theory]
    [InlineData(0, 9.99)]
    [InlineData(99.99, 9.99)]
    [InlineData(100, 0)]          // boundary!
    [InlineData(250, 0)]
    public void Shipping_depends_on_order_total(decimal total, decimal expected)
    {
        var order = new OrderBuilder().WithTotal(total).Build();
        Assert.Equal(expected, _sut.ShippingCost(order));
    }

    [Fact]
    public async Task Empty_orders_are_rejected()
    {
        var ex = await Assert.ThrowsAsync<InvalidOperationException>(
            () => _sut.ProcessAsync(new Order()));
        Assert.Contains("empty", ex.Message, StringComparison.OrdinalIgnoreCase);
    }
}
```

**Explanation:** `[Theory]` is the high-leverage habit: boundary values (`99.99`, `100`) as data rows instead of copy-pasted tests — reviewers and interviewers look for the boundaries specifically. xUnit's per-test class instantiation replaces `[SetUp]` attributes with plain constructors (and `IAsyncLifetime` for async setup). Sentence-style test names describe *behavior*, mirroring RTL's philosophy from Topic 105: the test suite reads as a spec.

### Use case 2: builders over fixtures — maintainable test data

```csharp
public class OrderBuilder
{
    private decimal _total = 50m;
    private string _status = "pending";
    private List<OrderItem> _items = [new() { Sku = "DEFAULT", Qty = 1, Price = 50m }];

    public OrderBuilder WithTotal(decimal total) { _total = total; return this; }
    public OrderBuilder Paid() { _status = "paid"; return this; }
    public OrderBuilder WithNoItems() { _items = []; return this; }
    public Order Build() => new() { Total = _total, Status = _status, Items = _items };
}

// Each test states ONLY what it cares about — everything else is valid defaults:
var order = new OrderBuilder().Paid().WithTotal(150m).Build();
```

**Explanation:** The builder pattern (fluent, defaults-first) keeps tests legible and resilient: when `Order` gains a required field, you change one builder, not eighty object initializers. The signal it sends in interviews/code review: tests highlight their *relevant* inputs instead of burying them in twelve lines of setup noise. Libraries like AutoFixture/Bogus generate the filler data at scale; the principle is the same.

---

## 145. Mocking & Assertions: Moq/NSubstitute + FluentAssertions

### Definition

Unit tests isolate the class under test by substituting its interface dependencies (Topic 117's seams): **Moq** (`Mock<T>`, `Setup`, `Verify`) and **NSubstitute** (terser syntax) are the dominant mocking libraries. **FluentAssertions** (`result.Should().Be(...)`) replaces bare asserts with readable, well-diagnosed assertions. Same boundary discipline as Topic 95: mock what you don't own or can't run; don't mock value objects or the thing you're testing.

### Use case 1: stub the queries, verify the commands

```csharp
public class OrderServiceTests
{
    private readonly Mock<IPaymentGateway> _gateway = new();
    private readonly Mock<IEmailSender> _email = new();
    private readonly OrderService _sut;

    public OrderServiceTests() =>
        _sut = new OrderService(_gateway.Object, _email.Object);

    [Fact]
    public async Task Successful_payment_sends_confirmation()
    {
        // stub a QUERY — make the dependency return what this scenario needs:
        _gateway.Setup(g => g.ChargeAsync(It.IsAny<decimal>(), It.IsAny<CancellationToken>()))
                .ReturnsAsync(new ChargeResult(Success: true, "txn_1"));

        await _sut.PlaceAsync(ValidOrder());

        // verify a COMMAND — assert the side effect happened, with the right data:
        _email.Verify(e => e.SendAsync(
            It.Is<Email>(m => m.Template == "order-confirmation"),
            It.IsAny<CancellationToken>()), Times.Once);
    }

    [Fact]
    public async Task Failed_payment_throws_and_sends_nothing()
    {
        _gateway.Setup(g => g.ChargeAsync(It.IsAny<decimal>(), It.IsAny<CancellationToken>()))
                .ReturnsAsync(new ChargeResult(Success: false, null));

        await Assert.ThrowsAsync<PaymentFailedException>(() => _sut.PlaceAsync(ValidOrder()));
        _email.Verify(e => e.SendAsync(It.IsAny<Email>(), It.IsAny<CancellationToken>()),
                      Times.Never);
    }
}
// NSubstitute, same ideas, lighter syntax:
// var gateway = Substitute.For<IPaymentGateway>();
// gateway.ChargeAsync(default, default).ReturnsForAnyArgs(new ChargeResult(true, "txn_1"));
// await email.Received(1).SendAsync(Arg.Is<Email>(m => m.Template == "order-confirmation"), ...);
```

**Explanation:** The stub/verify split is the craft: *stub* queries (control inputs to the scenario), *verify* commands (assert the side effects that are the point of the behavior) — and verify sparingly, only interactions that matter; over-verified tests break on every refactor. This is the same "test behavior, not implementation" ethic as Topic 105. The follow-up interviewers like: mocking requires interfaces/virtuals — which is why DI-heavy .NET design (Topic 129) and testability are the same conversation.

### Use case 2: FluentAssertions — failures that explain themselves

```csharp
using FluentAssertions;

result.Should().NotBeNull();
result.Total.Should().Be(108m);
result.Items.Should().HaveCount(3)
    .And.OnlyContain(i => i.Price > 0)
    .And.BeInAscendingOrder(i => i.Sku);

// Deep structural comparison — Topic 79's deepEqual, as a library:
actualDto.Should().BeEquivalentTo(expectedDto,
    o => o.Excluding(d => d.CreatedAt));            // ignore the nondeterministic bit

await act.Should().ThrowAsync<ValidationException>()
    .WithMessage("*email*");
```

**Explanation:** Two real wins beyond aesthetics: failure messages are diagnostic ("expected collection to be in ascending order, but found {B2, A1} at index 1" vs `Assert.True` saying "Expected: True. Actual: False"), and `BeEquivalentTo` does structural comparison with exclusions — the standard way to assert DTOs/object graphs without writing `Equals` overrides for test-only purposes. (FluentAssertions changed license terms in v8 — teams pin v7 or use the Shouldly/AwesomeAssertions alternatives; knowing that is current-events credit.)

---

## 146. Integration Testing: `WebApplicationFactory` & Testcontainers

### Definition

**`WebApplicationFactory<TProgram>`** boots your real ASP.NET Core app in-memory — actual DI, middleware, routing, serialization — and hands you an `HttpClient` against it: .NET's `supertest` (Topic 95). **Testcontainers** spins up real databases in Docker per test run. Together they form the integration layer that catches what unit tests structurally can't.

### Use case 1: the factory with surgical overrides

```csharp
public class ApiFactory : WebApplicationFactory<Program>, IAsyncLifetime
{
    private readonly PostgreSqlContainer _db = new PostgreSqlBuilder().Build();

    public async Task InitializeAsync() => await _db.StartAsync();      // real Postgres, in Docker
    public new async Task DisposeAsync() => await _db.DisposeAsync();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            services.RemoveAll<DbContextOptions<AppDbContext>>();       // swap ONLY the DB
            services.AddDbContext<AppDbContext>(o => o.UseNpgsql(_db.GetConnectionString()));
            services.RemoveAll<IEmailSender>();                          // and the externals
            services.AddSingleton<IEmailSender, FakeEmailSender>();
        });
    }
}

public class OrdersApiTests(ApiFactory factory) : IClassFixture<ApiFactory>
{
    private readonly HttpClient _client = factory.CreateClient();

    [Fact]
    public async Task Posting_a_valid_order_returns_201_and_persists()
    {
        var response = await _client.PostAsJsonAsync("/api/orders",
            new { productId = 1, quantity = 2 });

        response.StatusCode.Should().Be(HttpStatusCode.Created);
        var order = await response.Content.ReadFromJsonAsync<OrderResponse>();
        order!.Id.Should().BePositive();

        var followUp = await _client.GetAsync($"/api/orders/{order.Id}");   // really saved?
        followUp.StatusCode.Should().Be(HttpStatusCode.OK);
    }
}
```

**Explanation:** The request crosses the *entire* real stack — model binding, validation, auth middleware, your handler, EF, actual Postgres SQL — exactly the layers unit tests skip and exactly where most bugs live (Topic 95's argument, .NET edition). The override discipline mirrors Topic 95's boundary rule: replace externals (email) and infrastructure *location* (container DB), never your own logic. `IClassFixture` shares the booted app+container across the class's tests (startup is the expensive part).

### Use case 2: why a real database (and not InMemory/SQLite)

```text
The EF InMemory provider is NOT a relational database:
- no real transactions or isolation (Topics 63/109 behaviors untestable)
- doesn't enforce FKs, unique constraints, or string lengths (Topic 57!)
- LINQ runs as C# — queries that CANNOT translate to SQL pass anyway,
  then explode in production (Topic 142's translation line, untested)
SQLite-in-memory is closer but still diverges (types, case sensitivity, SQL dialect).

Testcontainers = the database you actually deploy on, started per test RUN
(seconds, amortized), torn down automatically. Verdict to give in interviews:
InMemory for quick demos at best; production-parity tests need the real engine.
```

**Explanation:** "Why not the InMemory provider?" is the standard probe behind this topic, and the answer is the list above: the bugs integration tests exist to catch (constraint violations, untranslatable queries, transaction behavior) are precisely what InMemory cannot reproduce. Per-test isolation inside the shared container follows Topic 95's playbook: truncate between tests, or the open-transaction-rollback trick (Topic 63).

---

## 147. Structured Logging with Serilog

### Definition

**Serilog** is the dominant .NET logging library: it plugs in beneath `ILogger` (Topic 133 call sites unchanged), adds **sinks** (console, file, Seq, Elasticsearch, App Insights), **enrichers** (machine, environment, request context), and first-class structured events — making logs a queryable dataset rather than text (Topic 92's structured-logging argument, realized).

### Use case 1: setup and what it buys

```csharp
// Program.cs:
builder.Host.UseSerilog((ctx, cfg) => cfg
    .ReadFrom.Configuration(ctx.Configuration)          // levels/sinks from appsettings
    .Enrich.FromLogContext()
    .Enrich.WithProperty("Service", "shop-api")
    .WriteTo.Console(new CompactJsonFormatter())        // JSON lines in containers
    .WriteTo.Seq(ctx.Configuration["Seq:Url"]!));

app.UseSerilogRequestLogging();      // one structured event per request:
                                     // method, path, status, elapsed — replaces noise

// Call sites stay ILogger (Topic 133) — Serilog is invisible to your classes:
logger.LogInformation("Order {OrderId} shipped to {Country}", order.Id, addr.Country);
```

**Explanation:** Because Serilog sits behind the `ILogger` abstraction, adopting it touches one file. The payoff is at query time: in Seq/Kibana, `OrderId = 42` or `Country = 'DE' && StatusCode >= 500` are *queries over fields*, not regex over text. `UseSerilogRequestLogging` condenses the framework's per-request chatter into one rich event each — the first thing teams do after install.

### Use case 2: correlation — following one request through everything

```csharp
// Middleware pushes a correlation id into the log context for the WHOLE request:
app.Use(async (ctx, next) =>
{
    var correlationId = ctx.Request.Headers["X-Correlation-Id"].FirstOrDefault()
                        ?? Guid.NewGuid().ToString("N");
    using (Serilog.Context.LogContext.PushProperty("CorrelationId", correlationId))
    {
        ctx.Response.Headers["X-Correlation-Id"] = correlationId;
        await next(ctx);
    }
});
// EVERY log event during this request — your code, EF, HttpClient — now
// carries CorrelationId. One query reconstructs the request's whole story,
// across services too if callers forward the header.
```

**Explanation:** `LogContext.PushProperty` scopes a property to everything logged inside the `using` — ambient context without threading parameters through every method (it flows across `await` via AsyncLocal). Correlation ids are the answer to "how do you debug a failed request in production across three services?" — and the stepping stone to full distributed tracing (OpenTelemetry, Topic 140), which generalizes the same idea into spans with timing.

---

## 148. The Supporting Cast: FluentValidation & AutoMapper

### Definition

Two near-ubiquitous utility libraries — and knowing their *trade-offs* now matters as much as their APIs. **FluentValidation**: rule-based validators as classes, replacing data annotations when rules get real (cross-field, conditional, async). **AutoMapper**: convention-based object-to-object mapping (entity→DTO), beloved and increasingly questioned. (Both moved to commercial licensing in 2025 — teams are choosing tiers, alternatives, or plain C#; mentioning this signals you're current.)

### Use case 1: FluentValidation — rules as first-class code

```csharp
public class CreateOrderValidator : AbstractValidator<CreateOrderRequest>
{
    public CreateOrderValidator(IProductCatalog catalog)        // DI works here!
    {
        RuleFor(x => x.Email).NotEmpty().EmailAddress();
        RuleFor(x => x.Quantity).InclusiveBetween(1, 100);
        RuleFor(x => x.CouponCode)
            .NotEmpty()
            .When(x => x.UseCoupon)                             // conditional rule
            .WithMessage("Coupon code required when UseCoupon is set");
        RuleFor(x => x.ProductId)
            .MustAsync(async (id, ct) => await catalog.ExistsAsync(id, ct))
            .WithMessage("Unknown product");                    // async rule — annotations can't
        RuleForEach(x => x.Items).SetValidator(new OrderItemValidator());
    }
}

// endpoint:
var result = await validator.ValidateAsync(request, ct);
if (!result.IsValid) return Results.ValidationProblem(result.ToDictionary());
```

**Explanation:** Data annotations (Topic 131) cap out fast — cross-field conditions, async checks against the database, per-element collection rules, and *testable* validators (it's just a class: `new CreateOrderValidator(fakeCatalog).TestValidate(req)`) are where FluentValidation earns its place. Same boundary philosophy as Zod (Topic 45): validate where untrusted data enters, then the inside trusts its types.

### Use case 2: AutoMapper — and the case for mapping by hand

```csharp
public class OrderProfile : Profile
{
    public OrderProfile()
    {
        CreateMap<Order, OrderDto>()
            .ForMember(d => d.CustomerName, o => o.MapFrom(s => s.Customer.Name))
            .ForMember(d => d.ItemCount,   o => o.MapFrom(s => s.Items.Count));
    }
}
var dto = mapper.Map<OrderDto>(order);

// The counter-position (increasingly the senior take):
public static OrderDto ToDto(this Order o) => new(      // explicit, debuggable,
    o.Id, o.Customer.Name, o.Items.Count, o.Total);     // compile-checked, greppable

// And in EF queries, hand projection is BETTER SQL too (Topic 142):
db.Orders.Select(o => new OrderDto(o.Id, o.Customer.Name, o.Items.Count, o.Total))
// (AutoMapper's ProjectTo<OrderDto>() achieves this; mapper.Map after ToList does NOT)
```

**Explanation:** AutoMapper removes boilerplate when names align, at known costs: mapping errors surface at *runtime* (mitigated by `AssertConfigurationIsValid` in a test — know that), "find usages" goes dark, and `Map` after materialization hides the column-projection win that a `Select` gives EF. The balanced interview answer: convention mapping has a place in large DTO surfaces, but a 4-line extension method is compile-safe, debuggable, and free — and with the 2025 licensing change, "we replaced AutoMapper with extension methods (or Mapperly, a source-generated alternative — Topic 125's compile-time theme)" is a story interviewers now hear and respect.

---

## 149. MediatR, CQRS & Architecture Vocabulary

### Definition

**MediatR** implements in-process request/handler dispatch: endpoints send a **command** or **query** object; a dedicated **handler** processes it; **pipeline behaviors** wrap all handlers (validation, logging, transactions) — middleware for your use cases. It's the mechanical backbone of how .NET codebases implement **CQRS-lite** and "Clean/Vertical Slice Architecture" — vocabulary you must speak in .NET interviews regardless of your stance. (MediatR also went commercial in 2025; the pattern survives any library.)

### Use case 1: the shape

```csharp
public record PlaceOrder(int ProductId, int Quantity, string Email) : IRequest<OrderResult>;

public class PlaceOrderHandler(AppDbContext db, IPaymentGateway payments)
    : IRequestHandler<PlaceOrder, OrderResult>
{
    public async Task<OrderResult> Handle(PlaceOrder cmd, CancellationToken ct)
    {
        // all the use-case logic, in ONE findable place
        var order = new Order { /* ... */ };
        db.Orders.Add(order);
        await db.SaveChangesAsync(ct);
        return new OrderResult(order.Id);
    }
}

// the endpoint is one line — a thin shell:
app.MapPost("/api/orders", (PlaceOrder cmd, IMediator mediator, CancellationToken ct) =>
    mediator.Send(cmd, ct));

// pipeline behavior — runs around EVERY handler (validation, here):
public class ValidationBehavior<TReq, TRes>(IEnumerable<IValidator<TReq>> validators)
    : IPipelineBehavior<TReq, TRes> where TReq : notnull
{
    public async Task<TRes> Handle(TReq request, RequestHandlerDelegate<TRes> next, CancellationToken ct)
    {
        foreach (var v in validators)
            (await v.ValidateAsync(request, ct)).ThrowIfInvalid();
        return await next();                       // Topic 132's onion, for use cases
    }
}
```

**Explanation:** Each use case becomes a request record + handler pair — "vertical slices" organized by *feature* rather than by layer, with cross-cutting concerns in behaviors instead of copy-paste. The honest trade-off to volunteer: you gain one-place-per-use-case, uniform pipelines, and slim endpoints; you pay in indirection (F12 lands on `Send`, not the handler) and ceremony — and a service class injected into the endpoint achieves much of it more directly. Knowing *both* sides is the interview win; cargo-culting either is the loss.

### Use case 2: the vocabulary, decoded

```text
Terms a .NET interview assumes you can define and locate in a codebase:

CQRS        — separate write model (commands, EF, invariants) from read model
              (queries, DTO projections / Dapper — Topic 143). "CQRS-lite" =
              same DB, separate code paths. Full CQRS+event sourcing = rare; say so.
Clean/Onion — dependencies point inward to the domain (Topic 127's enforced
              references); infrastructure implements interfaces the core defines.
Vertical Slice — organize by feature folder (PlaceOrder/, RefundOrder/) instead
              of horizontal layers; each slice owns its request→handler→data.
Repository  — abstraction over data access. Contested in .NET: DbContext IS
              already a unit-of-work + repositories; wrapping it pays off mainly
              for domain-meaningful query methods, not pass-through CRUD.
Domain events / Outbox — record side effects with the transaction, dispatch
              after commit (Topic 139's dispatcher) — consistency for "send the
              email when the order saves."
```

**Explanation:** These words appear in nearly every .NET job description and system-design interview. The senior posture: treat them as *tools with costs* — name the problem each solves (testable cores, feature cohesion, read/write divergence), point at the lightweight version that suffices for most teams, and resist absolutism (the repository-over-EF debate is the classic "it depends" — have the nuanced take ready).

---

## 150. Production Toolkit: Polly, Health Checks & OpenAPI

### Definition

The triad expected on any production .NET API: **Polly** — resilience policies (retry, circuit breaker, timeout) around outbound calls, now integrated via `Microsoft.Extensions.Http.Resilience`; **health checks** — liveness/readiness endpoints orchestrators probe; **OpenAPI/Swagger** — generated, always-current API documentation and client generation.

### Use case 1: resilience on outbound HTTP

```csharp
builder.Services.AddHttpClient<PaymentsClient>(c =>
        c.BaseAddress = new Uri(config["Payments:Url"]!))
    .AddStandardResilienceHandler();        // retry (exp backoff + jitter) +
                                            // circuit breaker + per-attempt timeout,
                                            // with sane defaults — one line

// or tuned explicitly:
.AddResilienceHandler("payments", b =>
{
    b.AddTimeout(TimeSpan.FromSeconds(2));                       // per attempt
    b.AddRetry(new() { MaxRetryAttempts = 3, BackoffType = DelayBackoffType.Exponential,
                       UseJitter = true });
    b.AddCircuitBreaker(new() { FailureRatio = 0.5, BreakDuration = TimeSpan.FromSeconds(30) });
});
```

**Explanation:** The concepts transfer from Topic 23's retry loop, with two upgrades worth explaining in interviews: **jitter** (randomized backoff so a thousand clients don't retry in synchronized waves) and the **circuit breaker** (after enough failures, fail *fast* for a cooling period instead of stacking timeouts against a dying dependency — protecting both them and your own thread pool). Caveat that shows judgment: only retry *idempotent* operations — retrying a non-idempotent POST can double-charge (Topic 109's idempotency thread again).

### Use case 2: health checks and OpenAPI

```csharp
builder.Services.AddHealthChecks()
    .AddNpgSql(connString, name: "db")
    .AddRedis(redisConn, name: "cache")
    .AddCheck<PaymentGatewayHealthCheck>("payments");

app.MapHealthChecks("/health/live",  new() { Predicate = _ => false });  // process up?
app.MapHealthChecks("/health/ready", new() { Predicate = _ => true });   // deps too?

// OpenAPI:
builder.Services.AddOpenApi();              // .NET 9 built-in (formerly Swashbuckle)
app.MapOpenApi();                           // serves /openapi/v1.json
// → Swagger UI / client generation / contract diffing in CI
```

**Explanation:** The liveness/readiness split is the detail that matters: *liveness* ("restart me if this fails") must check nothing external — a dead database would otherwise make the orchestrator restart-loop perfectly healthy pods; *readiness* ("route traffic to me?") checks dependencies, taking the instance out of rotation until they recover. OpenAPI closes the loop with Part 7's boundary-typing story: the schema is generated *from* your typed endpoints, so docs can't drift, and typed clients (NSwag/Kiota) give consumers Topic 45-style safety against your API.

---

## You've reached the end (again)

The C#/.NET track mirrors the JS path on purpose: Part 19 ↔ Parts 1–4 (language), Part 21 ↔ Parts 5–6 (async + platform), Parts 20/22 ↔ the advanced track, Part 23 ↔ the ecosystem. The concepts you learned once — closures, value-vs-reference, async composition, DI seams, N+1, cache invalidation, test boundaries — are the same on both stacks; only the syntax and the library names change. That transfer *is* the fullstack skill.

**Back to:** [Table of Contents](README.md)
