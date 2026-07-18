# Part 19 — C# Fundamentals

C# is a statically typed, compiled, object-oriented language (with strong functional features) running on the .NET runtime. Coming from JavaScript/TypeScript, much will feel familiar — classes, generics, lambdas, async — but C# enforces at compile time what JS leaves to convention, and the value/reference distinction is deeper. Examples target modern C# (.NET 8+).

---

## 111. The Type System: Value Types vs Reference Types

### Definition

Every C# type is either a **value type** (`int`, `double`, `bool`, `DateTime`, `struct`s, `enum`s) — the variable *contains* the data, copied on assignment — or a **reference type** (`class`es, `string`, arrays, delegates) — the variable holds a *reference* to an object on the heap. This is Topic 5's value-vs-reference distinction, but enforced by the type system rather than by category of value.

### Use case 1: copy semantics in action

```csharp
// Value type (struct): assignment COPIES
var p1 = new Point { X = 1, Y = 2 };   // struct Point { public int X; public int Y; }
var p2 = p1;
p2.X = 99;
Console.WriteLine(p1.X);               // 1 — p1 untouched, p2 is an independent copy

// Reference type (class): assignment shares
var a = new Account { Balance = 100 }; // class Account { public decimal Balance; }
var b = a;
b.Balance = 0;
Console.WriteLine(a.Balance);          // 0 — same object, two names
```

**Explanation:** Same syntax, opposite behavior — determined by whether the type was declared `struct` or `class`. The guidance: structs for small, immutable, data-only values (a coordinate, a money amount, a date range); classes for everything with identity or mutable state. Passing a large struct copies all of it per call, so "struct = faster" is not automatic — this nuance is a favorite interview probe.

### Use case 2: default values, `default`, and boxing

```csharp
int n = default;            // 0       — value types always HAVE a value
string? s = default;        // null    — reference types default to null
Point p = default;          // X=0,Y=0 — struct of defaults

// Boxing: a value type wrapped in a heap object to be treated as object
object boxed = 42;          // box — allocation!
int unboxed = (int)boxed;   // unbox — exact-type cast required

// Why it matters: pre-generic collections boxed everything;
// modern code mostly meets boxing via interfaces or string concat in hot loops:
IComparable c = 42;         // boxes too
```

**Explanation:** Value types are never `null` (without `Nullable<T>`, Topic 120) and always initialized — a real safety difference from JS's `undefined`. **Boxing** — copying a value type onto the heap to treat it as `object`/an interface — costs an allocation and is the classic answer to "why are generics faster than `ArrayList`?" (`List<int>` stores raw ints; `ArrayList` boxed each one). Knowing what boxing *is* and where it sneaks in is standard interview material.

---

## 112. Properties, Object Initializers & Immutability

### Definition

C# replaces "public field + getter/setter methods" with **properties**: members accessed like fields but backed by accessor logic. **Auto-properties** (`{ get; set; }`) generate the backing field; `init` accessors allow setting only during construction; `required` forces initialization. **Object initializers** (`new T { ... }`) set properties at creation.

### Use case 1: the property spectrum

```csharp
public class Product
{
    public required string Name { get; init; }     // must be set at creation; immutable after
    public decimal Price { get; private set; }     // readable anywhere, settable only in-class
    public bool IsFree => Price == 0;              // computed (expression-bodied) — no storage

    public void ApplyDiscount(decimal percent)
    {
        if (percent is < 0 or > 100) throw new ArgumentOutOfRangeException(nameof(percent));
        Price -= Price * percent / 100;            // mutation guarded by logic
    }
}

var p = new Product { Name = "Keyboard", /* Price stays default */ };
// p.Name = "X";          // ❌ compile error — init-only
// new Product { };       // ❌ compile error — required member missing
```

**Explanation:** Properties give you a field's syntax with a method's control: validation, computed values, and asymmetric access (`private set`) without breaking callers — you can start with an auto-property and add logic later, no signature change. `required` + `init` is the modern way to ensure objects are born valid and stay immutable: the type system enforces what JS needs `Object.freeze` and discipline for.

### Use case 2: initializers and the with-style update

```csharp
var order = new Order
{
    Id = 42,
    Items = new List<Item> { new() { Sku = "A1" }, new() { Sku = "B2" } },  // nested
    PlacedAt = DateTime.UtcNow,
};

// Immutable update via records (preview of Topic 122):
public record Address(string Street, string City);
var home = new Address("1 Main St", "Springfield");
var moved = home with { Street = "2 Oak Ave" };    // copy with one change — like {...obj, street}
```

**Explanation:** Object initializers are C#'s answer to JS object literals — readable construction without a forest of constructor overloads. `new()` (target-typed) omits the repeated type name. The `with` expression on records is the spread-and-override pattern from Topic 5's immutable updates, built into the language. Convention to internalize: public *fields* are avoided in C# — always properties, even auto ones, because swapping a field for a property later is a breaking change.

---

## 113. Methods & Parameters: `ref`, `out`, `params`, Optional, Named

### Definition

C# methods support **overloading** (same name, different parameter lists), **optional parameters** with defaults, **named arguments**, and explicit by-reference passing: `ref` (caller's variable may be read and reassigned), `out` (method *must* assign it — the "multiple returns" idiom), and `params` (variadic, like JS rest).

### Use case 1: the parameter toolkit

```csharp
public decimal Total(decimal price, int qty = 1, decimal taxRate = 0.08m) =>
    price * qty * (1 + taxRate);

Total(10m);                          // optional params
Total(10m, taxRate: 0.2m);           // named argument — skip qty, stay readable

public int Sum(params int[] numbers) => numbers.Sum();
Sum(1, 2, 3);                        // variadic, like JS (...args)

public void Swap(ref int a, ref int b) => (a, b) = (b, a);   // tuple swap
int x = 1, y = 2;
Swap(ref x, ref y);                  // ref required AT THE CALL SITE too — visible intent
```

**Explanation:** Named arguments give C# what JS gets from destructured options objects (Topic 13) — self-documenting call sites — without wrapper objects. `ref` makes by-reference passing *explicit on both ends*, unlike JS where objects are silently shared; seeing `ref` at a call site is a deliberate signal that the variable may change.

### Use case 2: `out` and the TryParse pattern

```csharp
// The pattern you'll use constantly — parse without exceptions:
if (int.TryParse(userInput, out int age))
{
    Console.WriteLine($"Valid age: {age}");
}
else
{
    Console.WriteLine("Not a number");      // no exception thrown, no try/catch
}

// Same shape on dictionaries:
if (inventory.TryGetValue("keyboard", out var count)) { /* use count */ }

// Modern alternative for multiple results — tuples:
public (bool Ok, string? Error) Validate(Order o) =>
    o.Items.Count == 0 ? (false, "Empty order") : (true, null);

var (ok, error) = Validate(order);          // tuple deconstruction (like JS destructuring)
```

**Explanation:** `Try___(input, out result)` returning `bool` is .NET's standard "this might fail, and failure is normal" idiom — the exception-free counterpart of Topic 83's Result pattern, used for parsing, dictionary lookups, and queue dequeues. For your own multi-value returns, prefer named tuples (with deconstruction) over `out` — `out` survives mainly for matching this established Try pattern.

---

## 114. Strings: Immutability, Interpolation & StringBuilder

### Definition

C# strings are immutable reference types with value-like equality (`==` compares contents). **Interpolation** (`$"..."`) embeds expressions; **verbatim** (`@"..."`) and **raw** (`"""..."""`) literals handle paths and multi-line text. Because every "modification" allocates a new string, loops that build strings need **StringBuilder** — a classic interview question.

### Use case 1: the literal toolkit

```csharp
var name = "Ada"; var count = 3;
var msg = $"Hi {name}, you have {count} item{(count == 1 ? "" : "s")}";  // Topic 4's template literals

var path = @"C:\Users\ada\docs";          // verbatim: backslashes are literal

var json = $$"""
    {
      "name": "{{name}}",
      "active": true
    }
    """;                                   // raw string: quotes/braces unescaped,
                                           // closing delimiter sets the indentation

string.Equals(a, b, StringComparison.OrdinalIgnoreCase);  // explicit comparison rules
"Straße".Contains("ss");                   // culture traps exist — be deliberate
```

**Explanation:** Interpolation is JS template literals with the same readability win. Raw strings (C# 11) finally make embedded JSON/SQL/XML painless. The comparison detail is interview-relevant: `==` is ordinal, but methods like `Contains`/`StartsWith` have culture-sensitive overloads — production code states its intent with a `StringComparison` argument (ordinal for identifiers/keys, culture-aware only for human-facing text).

### Use case 2: why StringBuilder exists

```csharp
// ❌ O(n²): each += copies the ENTIRE accumulated string
var report = "";
foreach (var row in rows)            // 10,000 rows → ~50M character copies
    report += row.ToCsv() + "\n";

// ✅ StringBuilder: one growing buffer, one final allocation
var sb = new StringBuilder();
foreach (var row in rows)
    sb.Append(row.ToCsv()).Append('\n');
var report2 = sb.ToString();

// For simple joins, simpler still:
var csv = string.Join(",", items.Select(i => i.Name));
```

**Explanation:** Immutability means `a += b` allocates a brand-new string and copies both operands — fine once, quadratic in a loop. "When would you use StringBuilder?" is a guaranteed junior-to-mid interview question; the complete answer mentions the O(n²) mechanism, notes that a handful of concatenations is fine (the compiler optimizes constants and small chains), and reaches for `string.Join`/interpolation when they express the job directly.

---

## 115. Collections: `List<T>`, `Dictionary<K,V>` & the Interface Hierarchy

### Definition

The workhorse collections: **`List<T>`** (growable array — JS's array), **`Dictionary<TKey,TValue>`** (hash map — JS's Map), **`HashSet<T>`** (unique values — Set), plus `Queue<T>`/`Stack<T>`. They sit under an interface hierarchy — `IEnumerable<T>` (can be iterated) → `ICollection<T>` (has Count, can add) → `IList<T>` (indexable) — and choosing the *least powerful interface* for parameters and returns is a C# design signature.

### Use case 1: the daily three

```csharp
var primes = new List<int> { 2, 3, 5 };
primes.Add(7);
primes[0];                               // indexed like an array
primes.Contains(5);                      // O(n) — list scans

var stock = new Dictionary<string, int> { ["keyboard"] = 12, ["mouse"] = 30 };
stock["keyboard"];                       // O(1) — KeyNotFoundException if missing!
stock.TryGetValue("webcam", out var n);  // the safe read (Topic 113)
stock.GetValueOrDefault("webcam", 0);    // or with a default

var seen = new HashSet<int>();
seen.Add(42);
seen.Add(42);                            // false — already there; Set semantics
seen.Contains(42);                       // O(1) — the dedupe/membership tool (Topic 66)
```

**Explanation:** The JS mapping is direct — List≈Array, Dictionary≈Map, HashSet≈Set — but C# is strict where JS is lenient: indexing a missing dictionary key *throws* (use `TryGetValue`), and everything is statically typed. The complexity facts (`List.Contains` O(n) vs `HashSet.Contains` O(1)) are the same interview material as Topic 66, asked in C# clothing.

### Use case 2: program to the interface

```csharp
// ❌ over-specified: caller must have a List; method reveals it only reads
public decimal TotalPrice(List<OrderItem> items) { /* ... */ }

// ✅ ask for the minimum you need:
public decimal TotalPrice(IEnumerable<OrderItem> items) =>
    items.Sum(i => i.Price * i.Qty);
// now callers can pass a List, an array, a HashSet, or a LINQ query — anything iterable

// ✅ return collections defensively:
public IReadOnlyList<OrderItem> Items => _items;       // expose read-only view
// returning List<T> directly invites callers to .Add() into your private state
```

**Explanation:** `IEnumerable<T>` is the iteration protocol (Topic 19) as a typed interface; accepting it makes methods maximally reusable and honestly documents "I only loop over this." Returning `IReadOnlyList<T>`/`IReadOnlyDictionary<K,V>` protects invariants the way `private` fields protect state — handing out your internal `List<T>` is the C# version of the shared-reference bug (Topic 5). "Why accept IEnumerable instead of List?" is a standard design-sense interview question.

---

## 116. LINQ

### Definition

**LINQ** (Language-Integrated Query) is `map`/`filter`/`reduce` (Topic 12) as a first-class C# feature: a set of extension methods on `IEnumerable<T>` — `Where`, `Select`, `OrderBy`, `GroupBy`, `Sum`, `First`, `Any`... — composing into declarative pipelines. It's the single most-used C# feature in business code, and it's **lazy**: queries describe work; iteration performs it.

### Use case 1: the JS-to-LINQ dictionary

```csharp
var products = GetProducts();    // IEnumerable<Product>

var names    = products.Select(p => p.Name);                    // map
var inStock  = products.Where(p => p.Stock > 0);                // filter
var total    = products.Sum(p => p.Price);                      // reduce (specialized)
var sorted   = products.OrderByDescending(p => p.Price)
                       .ThenBy(p => p.Name);                    // multi-key sort (Topic 76)
var top3     = sorted.Take(3).ToList();                         // slice + materialize
var anyCheap = products.Any(p => p.Price < 10);                 // some
var allValid = products.All(p => p.Price >= 0);                 // every
var byCat    = products.GroupBy(p => p.Category)                // groupBy (Topic 78)
                       .ToDictionary(g => g.Key, g => g.Count());
var first    = products.FirstOrDefault(p => p.Sku == sku);      // find — null if missing
```

**Explanation:** Every array-method instinct from Topic 12 transfers: chainable, non-mutating, lambda-driven. The naming differs (`Select`/`Where` come from SQL) and the additions matter — `ThenBy` for tiebreaks, `GroupBy`+`ToDictionary` for reshaping, and the `First`/`FirstOrDefault`/`Single`/`SingleOrDefault` family where the choice *documents your assumption* (Single throws if more than one matches — use it when duplicates would be a bug).

### Use case 2: deferred execution — the #1 LINQ interview question

```csharp
var query = products.Where(p => { Console.Write("·"); return p.Stock > 0; });
// NOTHING printed yet — query is a description, not a result

var list = query.ToList();          // NOW it runs (dots print)
var count = query.Count();          // ⚠️ runs AGAIN — second full pass!

// The classic trap — source changes between definition and execution:
var cheap = products.Where(p => p.Price < limit);
limit = 100;                         // captured variable (a closure! Topic 8)
cheap.ToList();                      // uses limit = 100, not its value at definition

// Rule: materialize ONCE when you'll consume more than once:
var results = query.ToList();        // execute here
```

**Explanation:** LINQ queries are lazy pipelines (the generator laziness of Topic 19): each enumeration re-executes the whole chain. The bugs this causes — double database hits, surprising captured-variable values, `InvalidOperationException` from modified collections — all trace to not knowing *when* execution happens (`ToList`, `ToArray`, `Count`, `foreach`, `First` trigger it; `Where`/`Select`/`OrderBy` don't). This becomes critical with EF Core (Topic 142), where the same chain compiles to SQL.

---

## 117. OOP: Interfaces, Inheritance & Polymorphism

### Definition

C# OOP is explicit where JS is dynamic: **interfaces** declare contracts (a type can implement many); **inheritance** is single (`class B : A`); methods are non-overridable unless marked **`virtual`**, overridden with **`override`**; **`abstract`** classes can't be instantiated and may declare members subclasses *must* implement; **`sealed`** forbids further inheritance. The modern design center is *interfaces + composition*, with inheritance used sparingly.

### Use case 1: interfaces as seams (the DI connection)

```csharp
public interface INotifier
{
    Task NotifyAsync(string userId, string message);
}

public class EmailNotifier(IEmailClient client) : INotifier      // primary constructor
{
    public Task NotifyAsync(string userId, string message) =>
        client.SendAsync(userId, message);
}

public class OrderService(INotifier notifier)                    // depends on the CONTRACT
{
    public async Task PlaceAsync(Order order)
    {
        // ... save order ...
        await notifier.NotifyAsync(order.UserId, "Order placed!");
    }
}
// Production wires in EmailNotifier; tests wire in a fake. OrderService never knows.
```

**Explanation:** Interfaces are *the* abstraction unit in C#: `OrderService` is testable and flexible because it names a capability, not an implementation. This is the foundation dependency injection (Topic 129) and mocking (Topic 145) build on — and why C# interviews ask "interface vs abstract class" so often. Short answer: interface = contract, no state, many per class; abstract class = shared *implementation* and state, single inheritance. Prefer the interface unless you're sharing code.

### Use case 2: virtual/override/abstract — controlled polymorphism

```csharp
public abstract class PaymentMethod
{
    public abstract Task<Receipt> ChargeAsync(decimal amount);   // must override

    public virtual string Describe() => GetType().Name;          // may override

    public async Task<Receipt> ProcessAsync(decimal amount)      // template method
    {
        if (amount <= 0) throw new ArgumentOutOfRangeException(nameof(amount));
        var receipt = await ChargeAsync(amount);                 // dispatches to subclass
        Audit(receipt);
        return receipt;
    }
}

public sealed class CardPayment : PaymentMethod
{
    public override Task<Receipt> ChargeAsync(decimal amount) => _gateway.Charge(amount);
}

PaymentMethod p = new CardPayment();
await p.ProcessAsync(50m);            // base logic + subclass charge — polymorphism
```

**Explanation:** Unlike JS (where every method is overridable), C# requires opting in with `virtual`/`abstract` and opting out with `sealed` — the class *author* declares the extension points. The template-method shape shown (public concrete method calling an abstract step) is the legitimate inheritance use case: shared workflow, varying step. The matching keyword trivia interviewers check: `override` vs `new` (hiding) — `new` breaks polymorphism and is almost always a mistake.

---

## 118. Generics & Constraints

### Definition

Generics are type parameters on classes, methods, and interfaces — Topic 41's concept, but with runtime teeth: .NET generics are *reified* (real types at runtime, no boxing for value types), not erased. **Constraints** (`where T : ...`) declare what `T` must support so the implementation can use it.

### Use case 1: generic methods and classes

```csharp
public static T? FirstOrDefault<T>(IEnumerable<T> items, Func<T, bool> match)
{
    foreach (var item in items)
        if (match(item)) return item;
    return default;                       // null for classes, zero-ish for structs
}

var user = FirstOrDefault(users, u => u.Age > 30);   // T inferred = User

public class Repository<T> where T : class
{
    private readonly Dictionary<int, T> _store = new();
    public void Add(int id, T entity) => _store[id] = entity;
    public T? Get(int id) => _store.GetValueOrDefault(id);
}

var repo = new Repository<Order>();        // one implementation, every entity type
```

**Explanation:** Exactly Topic 41's pitch — one implementation, full type safety, types flow through. The .NET-specific point for interviews: `List<int>` stores unboxed ints (fast, compact) because generics are reified — contrast with Java's erasure and pre-generic `ArrayList`'s boxing (Topic 111). `default` respects `T`'s kind: `null` for reference types, zeroed value for structs.

### Use case 2: constraints — making T useful

```csharp
public static T Max<T>(T a, T b) where T : IComparable<T> =>
    a.CompareTo(b) >= 0 ? a : b;          // CompareTo exists BECAUSE of the constraint

public class EntityService<T> where T : IEntity, new()   // multiple constraints
{
    public T Create()
    {
        var entity = new T();             // new() allows instantiation
        entity.Id = Guid.NewGuid();       // IEntity guarantees .Id
        return entity;
    }
}

// The constraint vocabulary:
// where T : class          reference type      where T : struct      value type
// where T : ISomething     implements it       where T : BaseClass   inherits it
// where T : new()          parameterless ctor  where T : notnull     non-nullable
```

**Explanation:** Without constraints, `T` supports only what `object` does; each constraint unlocks members the implementation can rely on — the same role as `extends` in TS generics (Topic 41) with a richer vocabulary. Generic repositories/services constrained on an entity interface are the bread-and-butter pattern you'll see in nearly every .NET codebase (and EF Core itself, Topic 141, is built this way).

---

## 119. Exception Handling

### Definition

.NET error handling is exception-based: `throw` an `Exception` subclass; `try`/`catch`/`finally` handles it (Topic 20's model with stronger conventions). C# adds typed catch clauses, **exception filters** (`when`), guaranteed-cleanup via `using`, and a strong culture of *specific* exception types (`ArgumentNullException`, `InvalidOperationException`, `KeyNotFoundException`).

### Use case 1: idiomatic try/catch

```csharp
public async Task<Config> LoadConfigAsync(string path)
{
    try
    {
        var json = await File.ReadAllTextAsync(path);
        return JsonSerializer.Deserialize<Config>(json)
               ?? throw new InvalidDataException("Config was JSON null");
    }
    catch (FileNotFoundException)
    {
        return Config.Default;                       // expected case — handle
    }
    catch (JsonException ex) when (ex.LineNumber < 5)    // exception FILTER
    {
        throw new InvalidDataException($"Config header malformed: {path}", ex);
    }                                                 // wrap with context, KEEP inner
}
```

**Explanation:** Catch clauses match by type, most-specific first — the typed version of Topic 20's `instanceof` checks, enforced by the compiler. The `when` filter adds conditions without catching-and-rethrowing. Wrapping preserves the original as `InnerException` (C#'s `Error.cause`, Topic 83 — same principle: add context, never destroy the original). Cardinal sins interviewers watch for: `catch (Exception) { }` (swallowing everything) and `throw ex;` instead of `throw;` (which *resets the stack trace* — a classic C# trivia question).

### Use case 2: guard clauses and exceptions-vs-results judgment

```csharp
public void Register(string email, int age)
{
    ArgumentException.ThrowIfNullOrWhiteSpace(email);            // built-in guards
    ArgumentOutOfRangeException.ThrowIfNegative(age);
    // ... happy path, unindented
}

// Exceptions are for the EXCEPTIONAL — expected failures use Try/Result shapes:
if (!int.TryParse(input, out var qty))          // parsing user input: failure is normal
    return BadRequest("Quantity must be a number");

// vs: a violated invariant deep in domain logic — throw:
if (order.Status != OrderStatus.Paid)
    throw new InvalidOperationException($"Cannot ship order in state {order.Status}");
```

**Explanation:** The judgment call (same as Topics 83/113): user input being wrong is *normal* — use TryParse/validation results, not exception control flow (exceptions are also expensive to throw, ~microseconds vs nanoseconds). Broken invariants and programming errors *should* throw, loudly and specifically. The built-in throw-helpers keep guard clauses one-liners. State this distinction unprompted in an interview and you sound senior.

---

## 120. Nullable Reference Types & Null Handling

### Definition

Historically every C# reference could be `null` (the "billion-dollar mistake" — `NullReferenceException` is .NET's most common crash). **Nullable reference types** (NRT, on by default in new projects) make non-nullability the default: `string` means *never null*, `string?` means *maybe null*, and the compiler enforces checking — the same move TypeScript's `strictNullChecks` made (Topic 36). The operators match JS: `?.`, `??`, `??=`.

### Use case 1: the annotations and the flow analysis

```csharp
public class UserService
{
    public User? FindByEmail(string email) { /* may legitimately not find */ }
    public User GetById(int id) { /* never returns null — throws if missing */ }
}

var user = service.FindByEmail(input);
Console.WriteLine(user.Name);            // ⚠️ CS8602 warning: possible null dereference

if (user is not null)
    Console.WriteLine(user.Name);        // ✅ compiler tracked the check (narrowing!)

var name = user?.Name ?? "(anonymous)";  // ✅ optional chaining + null-coalescing (Topics 3)
user!.Name;                              // the ! "trust me" operator — same risks as TS (Topic 43)
```

**Explanation:** The type now documents the contract — `Find` returning `User?` *tells you* to handle absence; `Get` returning `User` promises it won't be null. The compiler's flow analysis is TS narrowing (Topic 38) in C# clothing: after `is not null`, the warning disappears. The `!` null-forgiving operator is C#'s `as`-assertion escape hatch — every one is a small loan against a runtime NRE.

### Use case 2: null patterns and Nullable&lt;T&gt; for value types

```csharp
// Pattern matching reads better than == null chains:
if (order is { Customer.Address: { } addr })       // "has a non-null address" → bound to addr
    Ship(addr);

string display = user switch
{
    null            => "(no user)",
    { Name: "" }    => "(unnamed)",
    { Name: var n } => n,
};

// Value types use Nullable<T> — a real wrapper struct, not an annotation:
int? maybeAge = ParseAgeOrNull(input);
if (maybeAge is int age) { /* HasValue + Value, unwrapped by the pattern */ }
DateTime? deletedAt = null;              // the standard "soft delete" column shape
```

**Explanation:** `int?` is genuinely different from `string?`: `Nullable<int>` is a struct holding `HasValue` + `Value` (value types can't be null natively, Topic 111), while `string?` is purely compile-time annotation — a distinction interviewers like to probe. Property patterns (`is { } x`) make null-checks-with-extraction one expression. The cultural point: in a modern codebase, a `NullReferenceException` in production means someone ignored a warning or used `!` — treat NRT warnings as errors (`<WarningsAsErrors>nullable</WarningsAsErrors>`) and the crash class disappears, exactly like strict TS.

---

**Next:** [Part 20 — Advanced C#](20-advanced-csharp.md) · **Back to:** [Table of Contents](README.md)
