# C# Workbook — Build the Fundamentals

Six exercises with hint ladders, full solutions, and explanations. Run each in a console project (`dotnet new console`) — type the solutions, don't paste.

---

## Exercise 1 — Money as a Record (records, value semantics, operators of intent)

**Task:** Model `Money` (amount + currency) so that: two equal amounts are `==`-equal; you can `Add` two Money values but adding different currencies throws; amounts use the right numeric type; and `ToString` prints `"$10.50 USD"`-style. No mutation — operations return new values.

<details><summary>Hints</summary>

1. `record Money(decimal Amount, string Currency)` gets you equality and printing.
2. `decimal`, never `double` — money is exact.
3. `Add` returns `this with { Amount = ... }` after a currency guard.
</details>

**Solution:**

```csharp
public record Money(decimal Amount, string Currency)
{
    public Money Add(Money other)
    {
        if (other.Currency != Currency)
            throw new InvalidOperationException(
                $"Cannot add {other.Currency} to {Currency}");
        return this with { Amount = Amount + other.Amount };
    }

    public Money Times(int factor) => this with { Amount = Amount * factor };

    public override string ToString() => $"{Amount:F2} {Currency}";
}

var a = new Money(10.50m, "USD");
var b = new Money(4.50m, "USD");
Console.WriteLine(a.Add(b));                       // 15.00 USD
Console.WriteLine(a == new Money(10.50m, "USD"));  // True — value equality
Console.WriteLine(a);                              // 10.50 USD — a unchanged
// a.Add(new Money(5m, "EUR"));                    // throws — guarded invariant
```

**Why it works:** the record gives value equality (two `Money(10.50, "USD")` are interchangeable, as money should be), and `with` makes every operation non-destructive — `a` is never modified, mirroring the JS immutable-update style but with language support. `decimal` avoids binary-float drift (`0.1 + 0.2` problems) — the same rule as SQL's `NUMERIC`. The currency guard lives *inside* the type: invalid operations are impossible to perform quietly, which is what "make illegal states/operations unrepresentable" looks like in C#.

**Extension:** make `Money` implement `IComparable<Money>` (same-currency comparison, throw otherwise) so LINQ's `Max()` works on it.

---

## Exercise 2 — Order Pipeline With LINQ (Where/Select/GroupBy/Aggregate)

**Task:** Given the orders below, produce: (a) total revenue from paid orders; (b) the top 2 paid orders by total, as `"id: total"` strings; (c) revenue per status as a `Dictionary<string, decimal>`; (d) does any single order exceed 1000?

```csharp
var orders = new List<Order>
{
    new(1, "paid", 250m), new(2, "pending", 90m), new(3, "paid", 1200m),
    new(4, "cancelled", 50m), new(5, "paid", 400m),
};
public record Order(int Id, string Status, decimal Total);
```

<details><summary>Hints</summary>

1. (a) filter then `Sum` — one chain.
2. (b) `OrderByDescending` → `Take(2)` → `Select` into the string.
3. (c) `GroupBy(o => o.Status)` then `ToDictionary(g => g.Key, g => g.Sum(...))`.
</details>

**Solution:**

```csharp
// (a)
var revenue = orders.Where(o => o.Status == "paid").Sum(o => o.Total);   // 1850

// (b)
var top2 = orders
    .Where(o => o.Status == "paid")
    .OrderByDescending(o => o.Total)
    .Take(2)
    .Select(o => $"{o.Id}: {o.Total}")
    .ToList();                                   // ["3: 1200", "5: 400"]

// (c)
var byStatus = orders
    .GroupBy(o => o.Status)
    .ToDictionary(g => g.Key, g => g.Sum(o => o.Total));
// { paid: 1850, pending: 90, cancelled: 50 }

// (d)
var anyBig = orders.Any(o => o.Total > 1000m);   // true
```

**Why it works:** each chain reads as the requirement, top to bottom — "paid orders, summed"; "paid, biggest first, two of them, formatted." `GroupBy` yields one group per key (each group is itself enumerable, hence the inner `Sum`); `ToDictionary` materializes the reshape. Note the `ToList()` on (b): without a terminal operation the query is just a recipe — and would re-run on every enumeration. `Any` short-circuits at the first hit; it never scans past order 3.

**Extension:** rewrite (c) without LINQ (a foreach + `TryGetValue`) to feel exactly what `GroupBy` is doing for you.

---

## Exercise 3 — Library Catalog (interfaces, polymorphism, collections)

**Task:** A catalog holds `Book`s and `AudioBook`s. Every item has a title and a loan period (books 21 days, audiobooks 14). The catalog can `Add` items, `FindByTitle` (case-insensitive, may not exist), and print all items as `"title — N days"`. Make adding a duplicate title throw, and design so a future `Magazine` type needs zero catalog changes.

<details><summary>Hints</summary>

1. The contract: `ILibraryItem { string Title; int LoanDays; }` — catalog codes against it.
2. Duplicate detection wants a case-insensitive lookup: `Dictionary<string, ILibraryItem>` with `StringComparer.OrdinalIgnoreCase`.
3. `FindByTitle` returns `ILibraryItem?` — absence is normal, not exceptional.
</details>

**Solution:**

```csharp
public interface ILibraryItem
{
    string Title { get; }
    int LoanDays { get; }
}

public class Book(string title) : ILibraryItem
{
    public string Title { get; } = title;
    public int LoanDays => 21;
}

public class AudioBook(string title) : ILibraryItem
{
    public string Title { get; } = title;
    public int LoanDays => 14;
}

public class Catalog
{
    private readonly Dictionary<string, ILibraryItem> _items =
        new(StringComparer.OrdinalIgnoreCase);

    public void Add(ILibraryItem item)
    {
        if (!_items.TryAdd(item.Title, item))
            throw new InvalidOperationException($"Duplicate title: {item.Title}");
    }

    public ILibraryItem? FindByTitle(string title) =>
        _items.GetValueOrDefault(title);

    public void PrintAll()
    {
        foreach (var item in _items.Values.OrderBy(i => i.Title))
            Console.WriteLine($"{item.Title} — {item.LoanDays} days");
    }
}

var cat = new Catalog();
cat.Add(new Book("Dune"));
cat.Add(new AudioBook("Dune (audio)"));
Console.WriteLine(cat.FindByTitle("DUNE")?.LoanDays);   // 21
cat.PrintAll();
```

**Why it works:** the catalog never mentions `Book` or `AudioBook` — only the interface — so `class Magazine : ILibraryItem` slots in with zero catalog edits (the open/closed idea, concretely). The dictionary with `StringComparer.OrdinalIgnoreCase` handles case-insensitivity *structurally* instead of `.ToLower()` scattered around; `TryAdd` makes the duplicate check and the insert one atomic step. `FindByTitle` returning `ILibraryItem?` is the honest signature: a miss is normal, so it's a null, not an exception — and the caller's `?.` handles it cleanly.

**Extension:** add `IEnumerable<ILibraryItem> Overdue(DateTime borrowedOn, DateTime today)` — and note you can test the whole catalog with a fake item: `record FakeItem(string Title, int LoanDays) : ILibraryItem` works because records can implement interfaces.

---

## Exercise 4 — Robust Config Loader (exceptions, TryParse, nullability)

**Task:** Write `LoadPort(string? raw)` for an env-var port: null/empty → default 8080; non-numeric → throw `ArgumentException` with the offending text; out of range (1–65535) → throw `ArgumentOutOfRangeException`; otherwise the parsed port. Then write `TryLoadPort` — same logic, exception-free, returning `bool` + `out int`.

<details><summary>Hints</summary>

1. Guard order: missing first (return default), then parse, then range.
2. `int.TryParse` is the no-throw parse.
3. The Try version returns false instead of throwing — but the *default* case still succeeds.
</details>

**Solution:**

```csharp
public static int LoadPort(string? raw)
{
    if (string.IsNullOrWhiteSpace(raw)) return 8080;          // absent = fine

    if (!int.TryParse(raw, out var port))
        throw new ArgumentException($"PORT is not a number: '{raw}'", nameof(raw));

    if (port is < 1 or > 65535)
        throw new ArgumentOutOfRangeException(nameof(raw), port, "PORT must be 1–65535");

    return port;
}

public static bool TryLoadPort(string? raw, out int port)
{
    port = 8080;
    if (string.IsNullOrWhiteSpace(raw)) return true;          // default counts as success
    return int.TryParse(raw, out port) && port is >= 1 and <= 65535;
}

Console.WriteLine(LoadPort(null));      // 8080
Console.WriteLine(LoadPort("3000"));    // 3000
// LoadPort("abc")  → ArgumentException: PORT is not a number: 'abc'
// LoadPort("99999")→ ArgumentOutOfRangeException
```

**Why it works:** the throwing version is for *startup* config — fail fast and loud with the actual offending value in the message (future-you debugging at 2 AM says thanks). The Try version is for callers where bad input is *expected* flow. Having both isn't redundancy; it's the exceptions-vs-results judgment made explicit: same rules, two error-reporting contracts. Note the pattern `port is < 1 or > 65535` — relational patterns read like the spec. And `string?` in the signature is the honest type for an env var: it forces the null branch to exist.

---

## Exercise 5 — Generic Cache With Expiry (generics, Func, Dictionary, time)

**Task:** Build `SimpleCache<TKey, TValue>` with `GetOrAdd(key, factory, ttl)`: a hit within TTL returns the cached value *without* calling the factory; a miss or expired entry calls the factory, stores, returns. Make time injectable so it's testable.

<details><summary>Hints</summary>

1. Store `(TValue Value, DateTime Expires)` per key — a tuple value works.
2. `factory` is a `Func<TValue>` — only invoke on miss.
3. Inject `Func<DateTime>` (defaulting to `() => DateTime.UtcNow`) instead of calling the clock directly.
</details>

**Solution:**

```csharp
public class SimpleCache<TKey, TValue>(Func<DateTime>? clock = null)
    where TKey : notnull
{
    private readonly Dictionary<TKey, (TValue Value, DateTime Expires)> _store = new();
    private readonly Func<DateTime> _now = clock ?? (() => DateTime.UtcNow);

    public TValue GetOrAdd(TKey key, Func<TValue> factory, TimeSpan ttl)
    {
        if (_store.TryGetValue(key, out var entry) && entry.Expires > _now())
            return entry.Value;                            // hit — factory NOT called

        var value = factory();                             // miss/expired — compute
        _store[key] = (value, _now() + ttl);
        return value;
    }
}

// Testable time:
var fakeNow = new DateTime(2026, 1, 1);
var cache = new SimpleCache<string, int>(() => fakeNow);

var calls = 0;
int Load() { calls++; return 42; }

cache.GetOrAdd("answer", Load, TimeSpan.FromMinutes(5));   // computes
cache.GetOrAdd("answer", Load, TimeSpan.FromMinutes(5));   // cached
Console.WriteLine(calls);                                  // 1

fakeNow = fakeNow.AddMinutes(6);                           // time travels
cache.GetOrAdd("answer", Load, TimeSpan.FromMinutes(5));   // expired → recompute
Console.WriteLine(calls);                                  // 2
```

**Why it works:** this is the JS memoize exercise with types and a clock. Generics make one cache serve any key/value pair (`where TKey : notnull` because dictionary keys can't be null); the `Func<TValue>` factory defers the expensive work until a miss proves it necessary — passing a *value* instead would compute it every call (the same lazy-thunk reasoning as JS's "tasks as `() => promise`"). The injected `Func<DateTime>` is the testability move: the test *time-travels* instead of `Thread.Sleep`-ing — the lightweight version of injecting an `IClock`, and the gateway habit for DI thinking.

**Extension:** make it thread-safe — swap to `ConcurrentDictionary` and reason about whether the factory can run twice under race (it can; wrap values in `Lazy<TValue>` to prevent it).

---

## Exercise 6 — Async Page Fetcher (Task, WhenAll, error handling)

**Task:** Using `HttpClient`, write: (a) `GetTitleAsync(url)` returning the text between `<title>` and `</title>` (or null if absent / on HTTP failure — don't throw for expected failures); (b) `GetTitlesAsync(urls)` fetching **in parallel** and returning a `Dictionary<string, string?>` of url → title.

<details><summary>Hints</summary>

1. One shared `HttpClient` (static field) — never one per call.
2. Expected failures (bad status, no title) → return null; let *network exceptions* be caught and also yield null.
3. (b) `urls.Select(GetTitleAsync)` starts all; `Task.WhenAll` awaits; zip back with the urls.
</details>

**Solution:**

```csharp
public static class TitleFetcher
{
    private static readonly HttpClient Http = new()
    {
        Timeout = TimeSpan.FromSeconds(10),
    };

    public static async Task<string?> GetTitleAsync(string url)
    {
        try
        {
            var res = await Http.GetAsync(url);
            if (!res.IsSuccessStatusCode) return null;        // expected failure → null

            var html = await res.Content.ReadAsStringAsync();
            var start = html.IndexOf("<title>", StringComparison.OrdinalIgnoreCase);
            if (start < 0) return null;
            start += "<title>".Length;
            var end = html.IndexOf("</title>", start, StringComparison.OrdinalIgnoreCase);
            return end < 0 ? null : html[start..end].Trim();
        }
        catch (HttpRequestException) { return null; }          // DNS/conn errors → null
        catch (TaskCanceledException) { return null; }         // timeout → null
    }

    public static async Task<Dictionary<string, string?>> GetTitlesAsync(IEnumerable<string> urls)
    {
        var list = urls.ToList();
        var tasks = list.Select(GetTitleAsync).ToList();       // ALL started here
        var titles = await Task.WhenAll(tasks);                // one wait for all

        return list.Zip(titles)
                   .ToDictionary(p => p.First, p => p.Second);
    }
}

var result = await TitleFetcher.GetTitlesAsync(
    ["https://example.com", "https://httpbin.org/status/404"]);
foreach (var (url, title) in result)
    Console.WriteLine($"{url} → {title ?? "(no title)"}");
```

**Why it works:** (a) returns `Task<string?>` — the nullable return *is* the error contract for expected failures (404s, missing tags, dead hosts), so callers branch with `?? "(no title)"` instead of try/catch at every site; only truly unexpected exceptions would escape. (b) is the `Promise.all` lesson in C#: `Select(GetTitleAsync)` *starts* every request (calling an async method begins the work), `WhenAll` awaits them together — N urls take as long as the slowest, not the sum. The static `HttpClient` avoids the socket-exhaustion trap, and the range indexer `html[start..end]` is C#'s slice. Sequentially awaiting in a `foreach` here would be the classic 10×-slower bug — say why out loud.

**Extension:** add a `SemaphoreSlim(5)` so no more than 5 requests fly at once (the concurrency-limit pattern), and accept a `CancellationToken` threaded into `GetAsync`.

---

## What to do next

- Redo 1 and 5 from memory — records-with-invariants and the generic+Func combo are the two most transferable muscles.
- Port the JS workbook's event emitter to C# using `event Action<T>` — comparing the two implementations teaches both event systems at once.
