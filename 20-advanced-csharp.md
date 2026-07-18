# Part 20 — Advanced C#

Companion to [Part 19](19-csharp-fundamentals.md). The language features mid-senior C# interviews probe: delegates and events, records and pattern matching, extension methods and iterators, the equality contract, and reflection.

---

## 121. Delegates, Events & Lambdas

### Definition

A **delegate** is a type-safe reference to a method — C#'s "functions as values" (Topic 6), declared with a signature. In practice you use the built-in generic ones: **`Func<T..., TResult>`** (returns a value), **`Action<T...>`** (returns void), **`Predicate<T>`** (returns bool). An **event** is a delegate field with enforced pub/sub access: outsiders can only `+=`/`-=`, never invoke or overwrite — the EventEmitter idea (Topic 30) with compiler-enforced rules.

### Use case 1: Func/Action — the HOF vocabulary

```csharp
Func<int, int, int> add = (a, b) => a + b;
Action<string> log = msg => Console.WriteLine($"[app] {msg}");
Func<Order, bool> isPaid = o => o.Status == OrderStatus.Paid;

// Every LINQ method is a HOF taking these (Topic 116 = Topic 9):
orders.Where(isPaid).Select(o => o.Total);

// Writing your own HOF — the retry wrapper (Topic 11's patterns in C#):
public static async Task<T> WithRetry<T>(Func<Task<T>> operation, int attempts = 3)
{
    for (var i = 0; ; i++)
    {
        try { return await operation(); }
        catch (HttpRequestException) when (i < attempts - 1)
        {
            await Task.Delay(TimeSpan.FromSeconds(Math.Pow(2, i)));    // backoff
        }
    }
}
var data = await WithRetry(() => client.GetFromJsonAsync<Report>("/api/report"));
```

**Explanation:** Lambdas close over variables exactly like JS (closures, Topic 8 — including the captured-loop-variable history). `Func`/`Action` are the typed names for what JS passes around untyped; once you read `Func<Order, bool>` as "a function from Order to bool," all of LINQ and half of ASP.NET configuration become legible. The retry wrapper shows the same HOF instincts from Topic 9 translated: accept a `Func<Task<T>>` (note — a function *returning* a task, not a task; same lazy-start reasoning as Topic 87).

### Use case 2: events — pub/sub with enforced rules

```csharp
public class OrderProcessor
{
    public event EventHandler<OrderEventArgs>? OrderPlaced;     // the event

    public void Place(Order order)
    {
        // ... persist ...
        OrderPlaced?.Invoke(this, new OrderEventArgs(order));   // null = no subscribers
    }
}

// Subscribers — decoupled, like Topic 30's EventEmitter:
processor.OrderPlaced += (sender, e) => emailService.SendConfirmation(e.Order);
processor.OrderPlaced += (sender, e) => inventory.Reserve(e.Order);

// Cleanup matters — subscriptions are references (the C# memory-leak classic):
processor.OrderPlaced -= handler;       // long-lived publisher + forgotten -= 
                                        // = subscriber can never be GC'd (Topic 85!)
```

**Explanation:** The `event` keyword restricts outside code to `+=`/`-=` — only the declaring class can raise or reset it, which raw delegate fields wouldn't guarantee. The convention pair `(object sender, EventArgs e)` is everywhere in .NET (UI frameworks especially). The interview-grade detail: an event subscription makes the *publisher hold a reference to the subscriber* — the #1 managed-memory-leak cause in .NET, the same accidental-reachability story as Topic 85, fixed by unsubscribing in `Dispose`.

---

## 122. Records & Pattern Matching

### Definition

A **record** is a reference type (or `record struct`) with compiler-generated **value equality**, `ToString`, deconstruction, and **`with`-expression** cloning — purpose-built for immutable data (DTOs, domain values, messages). **Pattern matching** — `is` patterns, `switch` expressions, property/positional/relational/list patterns — tests shape and extracts data in one expression, replacing if/else trees.

### Use case 1: records — immutable data in one line

```csharp
public record Money(decimal Amount, string Currency);       // positional record

var a = new Money(10.50m, "USD");
var b = new Money(10.50m, "USD");
a == b;                              // true — VALUE equality (class would be false!)
var (amount, currency) = a;          // deconstruction
var discounted = a with { Amount = 9.99m };                 // non-destructive mutation

// The everyday use — API DTOs:
public record CreateOrderRequest(int ProductId, int Quantity);
public record OrderResponse(int Id, decimal Total, DateTime PlacedAt);
```

**Explanation:** One line replaces ~60 lines of hand-written class (constructor, properties, `Equals`, `GetHashCode`, `ToString`, deconstructor). Value equality is the headline: two `Money(10.50, "USD")` are interchangeable, as values should be — with classes you'd hit reference equality (Topic 5's `===` semantics). `with` is the language-level immutable-update pattern (the spread idiom of Topic 5; TS has no equivalent this clean). Use records for *data*, classes for *behavior + identity* — services stay classes.

### Use case 2: switch expressions and pattern shapes

```csharp
public decimal ShippingCost(Order order) => order switch
{
    { Total: >= 100 }                       => 0m,                  // property + relational
    { Destination.Country: "US", Weight: < 1 } => 4.99m,            // nested property
    { Items.Count: 0 }                      => throw new InvalidOperationException("Empty order"),
    _                                       => 9.99m,               // discard = default
};

// Type patterns — polymorphic handling without virtual methods:
public string Describe(Shape shape) => shape switch
{
    Circle { Radius: var r }    => $"Circle, area {Math.PI * r * r:F1}",
    Rect(var w, var h)          => $"Rect {w}×{h}",                  // positional (record!)
    null                        => "(none)",
    _                           => "Unknown shape",
};

// List patterns (C# 11):
var result = numbers switch
{
    []              => "empty",
    [var only]      => $"just {only}",
    [var first, ..] => $"starts with {first}",
};
```

**Explanation:** A `switch` *expression* returns a value, and patterns combine testing with extraction — `Circle { Radius: var r }` checks the type *and* binds the radius. This is TS's discriminated-union narrowing (Topic 39) with more power: relational (`>= 100`), nested, positional, and list patterns. The compiler warns on non-exhaustive switches over closed sets — the same forgot-a-case safety as Topic 39's `never` trick. Records + pattern matching together are how modern C# models domain logic; expect them in any current codebase and interview.

---

## 123. Extension Methods, Iterators (`yield`) & Deferred Execution

### Definition

An **extension method** is a static method called as if it were an instance method on its first parameter (`this T target`) — how LINQ adds 50 methods to every `IEnumerable<T>` without touching it. An **iterator** is a method using **`yield return`** to produce a lazy sequence — C#'s generators (Topic 19), and the mechanism behind LINQ's deferred execution (Topic 116).

### Use case 1: extension methods — extending types you don't own

```csharp
public static class StringExtensions
{
    public static string Truncate(this string s, int max) =>
        s.Length <= max ? s : s[..(max - 1)] + "…";

    public static bool IsNullOrEmpty(this string? s) => string.IsNullOrEmpty(s);
}

"A very long product name".Truncate(10);     // "A very lo…" — reads like a built-in

// The fluent-API pattern every .NET library uses (you'll write these for DI, Topic 129):
public static IServiceCollection AddOrderProcessing(this IServiceCollection services)
{
    services.AddScoped<IOrderService, OrderService>();
    services.AddScoped<INotifier, EmailNotifier>();
    return services;                          // return target → chainable
}
builder.Services.AddOrderProcessing().AddMemoryCache();
```

**Explanation:** The `this` modifier on the first parameter is the whole trick — it's still a static method (no access to privates, resolved at compile time), but call sites read naturally and chain. Two idioms to internalize: domain helpers on primitives/BCL types (used judiciously — discoverability beats cleverness), and the `Add___`/`Use___` configuration extensions that define ASP.NET Core's entire startup vocabulary. "How does LINQ add methods to IEnumerable?" — this is the answer.

### Use case 2: `yield` — build your own lazy sequence

```csharp
public static IEnumerable<T> TakeWhileWithLog<T>(this IEnumerable<T> source, Func<T, bool> keep)
{
    foreach (var item in source)
    {
        if (!keep(item)) yield break;        // end the sequence
        Console.WriteLine($"yielding {item}");
        yield return item;                   // pause here; resume on next MoveNext
    }
}

// Paging through an API as one flat lazy sequence (Topic 23's async generator, sync version):
public IEnumerable<Order> AllOrders()
{
    for (var page = 1; ; page++)
    {
        var batch = FetchPage(page);
        if (batch.Count == 0) yield break;
        foreach (var order in batch) yield return order;
    }
}
AllOrders().Take(50).ToList();               // fetches only the pages needed for 50!
```

**Explanation:** `yield return` compiles the method into a state machine that produces values on demand — exactly Topic 19's generators, and *literally how LINQ's `Where`/`Select` are implemented*, which is why deferred execution (Topic 116) behaves as it does. The paging example shows the payoff: `Take(50)` stops enumeration, so only the necessary pages are fetched — laziness composing across your code and LINQ's. Gotchas worth naming: nothing runs until enumeration (even argument validation — split it into a wrapper method), and re-enumeration re-executes everything.

---

## 124. Equality: `==`, `Equals`, `GetHashCode` & `IEquatable<T>`

### Definition

C# has layered equality: **`==`** (reference equality for classes unless overloaded; value equality for primitives, strings, records), **`.Equals`** (virtual — overridable per type), **`ReferenceEquals`** (always identity), and the **`GetHashCode` contract**: equal objects *must* return equal hash codes, or hash-based collections silently break. "Explain == vs Equals" and "why override GetHashCode with Equals?" are perennial C# interview questions.

### Use case 1: the behavior matrix

```csharp
var s1 = "hello"; var s2 = new string("hello".ToCharArray());
s1 == s2;                       // true  — string overloads == for VALUE equality
ReferenceEquals(s1, s2);        // false — different objects

var p1 = new Person { Name = "Ada" };    // class
var p2 = new Person { Name = "Ada" };
p1 == p2;                       // false — classes default to REFERENCE equality
p1.Equals(p2);                  // false — same default

var r1 = new PersonRecord("Ada");        // record
var r2 = new PersonRecord("Ada");
r1 == r2;                       // true  — records generate value equality (Topic 122)

object boxed1 = 42; object boxed2 = 42;
boxed1 == boxed2;               // false! — object's == is reference; two boxes (Topic 111)
boxed1.Equals(boxed2);          // true  — virtual Equals compares the values
```

**Explanation:** The matrix to internalize: primitives & strings — value; classes — reference (unless someone overloaded); records — value, generated for you. The boxed-int line is the trap question: `==` between `object` variables is *compile-time-resolved* reference comparison, while `Equals` is *runtime-virtual* — the one-line demonstration that `==` and `Equals` are genuinely different mechanisms. Modern guidance: want value equality? Use a record before hand-rolling it.

### Use case 2: the GetHashCode contract — why it matters

```csharp
public class Sku : IEquatable<Sku>
{
    public string Code { get; init; } = "";

    public bool Equals(Sku? other) =>
        other is not null && Code == other.Code;

    public override bool Equals(object? obj) => Equals(obj as Sku);
    public override int GetHashCode() => Code.GetHashCode();      // MUST match Equals
}

// What breaks if you override Equals but NOT GetHashCode:
var set = new HashSet<Sku> { new() { Code = "A1" } };
set.Contains(new Sku { Code = "A1" });
// false (!) — the lookup hashes to a DIFFERENT bucket and never even calls Equals

// Multi-field hash, the easy way:
public override int GetHashCode() => HashCode.Combine(Code, Region);
```

**Explanation:** `Dictionary` and `HashSet` find candidates *by hash bucket first*, then confirm with `Equals` — if equal objects hash differently, lookups miss silently: no exception, just wrong behavior (items "disappear" from sets, duplicate dictionary keys appear). That mechanism is the answer interviewers want, not just "you have to." `IEquatable<T>` adds a typed `Equals` that avoids casting (and boxing for structs). Corollary: never mutate an object while it's a key in a hash collection — its bucket was chosen by the old value.

---

## 125. Reflection & Attributes

### Definition

**Attributes** (`[Something]`) attach declarative metadata to code; **reflection** (`System.Reflection`) reads types, members, and attributes at runtime — and can instantiate and invoke dynamically. Together they power the "magic" in every .NET framework: ASP.NET routing (`[HttpGet]`), serializer naming (`[JsonPropertyName]`), test discovery (`[Fact]`), DI assembly scanning, EF Core mapping. Senior interviews ask how that magic works.

### Use case 1: reading metadata — how frameworks find your code

```csharp
[AttributeUsage(AttributeTargets.Class)]
public class JobAttribute(string schedule) : Attribute
{
    public string Schedule { get; } = schedule;
}

[Job("0 * * * *")]
public class CleanupJob : IJob { public Task RunAsync() { /* ... */ } }

// A mini job-runner discovering jobs the way xUnit discovers [Fact]s:
var jobTypes = typeof(Program).Assembly.GetTypes()
    .Where(t => t.GetCustomAttribute<JobAttribute>() is not null
                && typeof(IJob).IsAssignableFrom(t));

foreach (var type in jobTypes)
{
    var schedule = type.GetCustomAttribute<JobAttribute>()!.Schedule;
    var job = (IJob)Activator.CreateInstance(type)!;       // dynamic instantiation
    scheduler.Register(schedule, job);
}
```

**Explanation:** This 15-line scan *is* the architecture of test frameworks, background-job libraries, and DI auto-registration: enumerate types, filter by attribute/interface, instantiate, invoke. Attributes alone do nothing — they're inert metadata until something reflects over them; understanding that demystifies half of .NET. When an interviewer asks "how does xUnit know which methods to run?", this is the expected answer.

### Use case 2: costs, and the modern alternatives

```csharp
// Reflection is SLOW relative to direct code — never in hot paths uncached:
var prop = typeof(User).GetProperty("Name")!;
prop.GetValue(user);                  // ~100x a direct property read

// If you must do it repeatedly: reflect ONCE, cache a compiled delegate:
var getter = (Func<User, string>)Delegate.CreateDelegate(
    typeof(Func<User, string>), prop.GetGetMethod()!);
getter(user);                          // near-direct speed after one-time setup

// The ecosystem's direction — source generators do it at COMPILE time instead:
[JsonSerializable(typeof(User))]
public partial class AppJsonContext : JsonSerializerContext { }
JsonSerializer.Serialize(user, AppJsonContext.Default.User);   // zero runtime reflection
```

**Explanation:** The mature take interviews reward: reflection trades performance and compile-time safety for runtime flexibility — fine at *startup* (scan once, wire up, done), wrong *per-request*. Mitigations in order: cache `MemberInfo`s, compile delegates, or move the work to compile time entirely — **source generators** (used by modern `System.Text.Json`, logging, and regex) generate the boilerplate during the build, which also keeps apps trimmer- and AOT-compatible. Mentioning the reflection→source-generator shift signals you're current.

---

**Next:** [Part 21 — .NET Fundamentals](21-dotnet-fundamentals.md) · **Back to:** [Table of Contents](README.md)
