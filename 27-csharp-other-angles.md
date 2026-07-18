# C# — The Same Material, Other Angles

Everything from Parts 19 and 20, re-taught as a story, analogies, diagrams, flashcards, cheat sheets, and quizzes. If the JS file's metaphors stuck, you'll find them deliberately reused here — C# mostly *formalizes* what JS leaves loose.

---

## 1. The Story

If JavaScript is a kitchen run on trust, C# is the same kitchen run with **signed contracts**. Every container is labeled with what it may hold, and a compiler-inspector reads every order *before service begins*. Most of what you learned in JS transfers — the new part is that the rules are written down and enforced.

Start with the deepest split: every type is either a **value type** or a **reference type** — and this time it's not "primitives vs objects" by category, it's a choice the *type author* makes. `struct` = a slip of paper, photocopied on every assignment. `class` = an appliance with claim tickets. Same copy-vs-share story as JS, but `DateTime`, `decimal`, and your own structs are full-blown objects that still copy like slips. One wrinkle JS doesn't have: put a slip where an appliance ticket is expected (`object boxed = 42`) and the runtime *gift-wraps the slip in a box on the heap* — **boxing** — which costs an allocation and is why generic collections exist.

Classes wear **properties** instead of bare fields — drawers with optional inspection logic on the way in and out. `get; set;` is a plain drawer; `get; init;` welds it shut after construction; `required` refuses to build the object without it; an expression-bodied getter is a drawer that *computes* its contents. For pure data, skip the ceremony: a **record** is a one-line declaration that gets you value equality (two `Money(10, "USD")` are *equal*, like slips, even though they're appliances), printing, deconstruction, and `with` — the spread-and-override of JS, blessed by the language.

Methods come with a contract vocabulary: optional parameters with defaults, **named arguments** (the options-object readability of JS, no object needed), `params` (rest), and the explicit handoffs — `ref` (I may swap your variable), `out` (I *will* fill your variable: the `TryParse` idiom, .NET's "failure is normal" pattern). Strings are immutable slips with value equality; gluing them in a loop photocopies the whole chain every pass — hence **StringBuilder**, one growing buffer.

Collections map one-to-one from JS: `List<T>` ≈ array, `Dictionary<K,V>` ≈ Map, `HashSet<T>` ≈ Set — with the strictness dialed up (missing dictionary key *throws*; use `TryGetValue`). Above them sits an interface ladder — `IEnumerable<T>` (just iterable) → `ICollection<T>` → `IList<T>` — and good C# asks for the *lowest rung it needs*: take `IEnumerable<T>` when you only loop; return `IReadOnlyList<T>` so callers can't reach into your guts.

**LINQ** is the array-method trio with SQL's vocabulary: `Select` = map, `Where` = filter, `Sum/Aggregate` = reduce, plus `GroupBy`, `OrderBy.ThenBy`, `First/Single` (where your *choice* documents your assumption — `Single` throws on duplicates on purpose). And LINQ inherits the generator secret: it's **lazy**. A query is a recipe, not a meal; every enumeration cooks it again. That's charming with lists and *load-bearing* with Entity Framework, where the same recipe compiles to SQL.

OOP is where C# is most explicit. **Interfaces** are capability contracts — the seams where testing and dependency injection plug in. Inheritance is single, and polymorphism is opt-in: methods are sealed-by-default until the author writes `virtual`, the child writes `override`. `abstract` classes are half-built blueprints. The modern center of gravity: **interfaces + composition**, inheritance for the rare shared-workflow case. Then come **delegates** — typed claim tickets *for methods* (`Func<Order, bool>` is "a function from Order to bool"); lambdas close over variables exactly like JS; **events** are delegate fields with house rules (outsiders may only `+=`/`-=`) — the EventEmitter with a compiler-enforced etiquette, and the same leak: a subscription is the publisher gripping the subscriber.

Failure handling is exception-first with house style: throw *specific* types, catch by type (most specific first, with `when` filters), wrap with the original as `InnerException` (the `Error.cause` of .NET), `throw;` not `throw ex;` (the latter torches the stack trace). The complementary rule: *expected* failures (parsing user input) use `Try___` patterns; exceptions are for broken promises. And the modern null story is a victory lap: **nullable reference types** make `string` mean *never null* and `string?` mean *maybe* — TypeScript's `strictNullChecks` arriving in C#, with `?.`, `??`, pattern checks, and the same dangerous `!` escape hatch.

Two power tools close the tour. **Equality has a contract**: `==` on classes is reference, on records value; override `Equals` and you *must* override `GetHashCode` to match, or hash collections silently lose your objects (they search by hash bucket *first*). And **attributes + reflection** are how the magic works everywhere: attributes are inert sticky notes on your code; frameworks *read* them at runtime (that's how xUnit finds `[Fact]`s and ASP.NET finds `[HttpGet]`s) — slow per-call, fine at startup, increasingly replaced by **source generators** that do the same work at compile time.

---

## 2. One Analogy Per Concept

| Concept | Analogy |
|---|---|
| Static typing | The inspector reads every order before service opens |
| Value type (`struct`) | A slip of paper — photocopied on every handoff |
| Reference type (`class`) | An appliance — claim tickets get copied, the appliance doesn't |
| Boxing | Gift-wrapping a slip in a heap box so it can sit on the appliance shelf |
| `default` | What's in an untouched container: 0 for slips, null for tickets |
| Property | A drawer with optional inspection on the way in/out |
| Auto-property | A plain drawer the compiler builds for you |
| `init` | A drawer welded shut after move-in day |
| `required` | The building inspector won't sign off without it |
| Expression-bodied getter | A drawer that computes its contents on each open |
| Record | A pre-fab data box: equality, printing, `with` — included |
| `with` expression | "Same box, one drawer different" — JS spread-and-override, blessed |
| `out` + TryParse | "Hand me an empty cup; I'll fill it and tell you if I succeeded" |
| `ref` | Letting the method reach into *your* pocket, declared on both ends |
| Named arguments | Labeling each ingredient at the call site — no options object needed |
| String immutability | Slips can't be edited, only re-printed |
| StringBuilder | A whiteboard you keep appending to; print once at the end |
| `List<T>` / `Dictionary` / `HashSet` | Array / Map / Set with a strictness upgrade |
| `IEnumerable<T>` parameter | "I only need something I can walk through" — the humblest ask |
| `IReadOnlyList<T>` return | A display case: look, don't touch |
| LINQ | The array-method trio wearing SQL's name badges |
| Deferred execution | A recipe, not a meal — every enumeration cooks it again |
| `First` vs `Single` | "The first match will do" vs "there had better be exactly one" |
| Interface | A signed capability contract — the socket where fakes and DI plug in |
| `virtual`/`override` | Extension points the author *chose* to open |
| `abstract` class | A half-built blueprint: shared walls, rooms you must finish |
| `sealed` | "No further extensions" — the author closes the door |
| Delegate / `Func` / `Action` | A claim ticket for a *method* |
| Event | A bulletin board where outsiders may only pin and unpin (+=/−=) |
| Event leak | The bulletin board gripping every subscriber so the janitor can't collect them |
| Pattern matching | A customs officer checking shape and contents in one glance |
| Switch expression | A vending machine of outcomes: pattern in, value out |
| Extension method | Teaching an old class new tricks without opening it up |
| `yield return` | The chef who pauses mid-recipe and resumes at the same step (JS generators) |
| Exception filter `when` | "I'll take this call, but only if..." |
| `throw;` vs `throw ex;` | Passing the evidence along vs photographing it and shredding the original |
| InnerException | The Russian doll of causes — `Error.cause` in .NET |
| `string?` (NRT) | An honest label: "may be empty inside" — TS strict nulls, in C# |
| `!` null-forgiving | "Trust me" scribbled over the inspector's warning |
| Equals/GetHashCode contract | The library files books by shelf number first — wrong shelf, never found |
| Attribute | An inert sticky note on your code |
| Reflection | A librarian who reads the sticky notes at runtime |
| Source generator | The same librarian working at *print time* instead — zero runtime cost |

---

## 3. Diagrams

### Value vs reference vs boxing

```text
int a = 5;  int b = a;            var o1 = new Order(); var o2 = o1;
┌───┐ ┌───┐                       ┌───┐   ┌───┐
│ 5 │ │ 5 │  STACK (copies)       │ ●─┼─┐ │ ●─┼─┐    HEAP
└───┘ └───┘                       └───┘ │ └───┘ │   ┌─────────┐
                                        └───────┴──▶│  Order  │ one object
object boxed = 42;                                  └─────────┘
┌───┐        ┌──────────┐
│ ●─┼───────▶│ box: 42  │  ← boxing: slip gift-wrapped on the heap
└───┘        └──────────┘    (allocation! why List<int> beats ArrayList)
```

### The collection interface ladder

```text
IEnumerable<T>     "can walk through it"        foreach, LINQ
      ▲
ICollection<T>     + Count, Add, Remove
      ▲
IList<T>           + indexer [i]
      ▲
List<T>            the concrete workhorse

ACCEPT low (IEnumerable — humble ask, max reuse)
RETURN guarded (IReadOnlyList — display case)
```

### LINQ deferred execution

```text
var q = orders.Where(o => o.Total > 100)      ┐
              .Select(o => o.Id);             ├─ RECIPE ONLY — nothing ran
                                              ┘
q.ToList()   → cooks NOW (one pass)
q.Count()    → cooks AGAIN (second pass!)         materialize once:
foreach (q)  → cooks AGAIN                        var list = q.ToList();

With EF Core: the recipe compiles to SQL at the moment of cooking —
what you chain BEFORE ToListAsync() decides what the DATABASE does.
```

### The equality matrix

```text
                      ==                    .Equals
primitives/string     value ✓               value ✓
class (default)       reference             reference
record                value ✓ (generated)   value ✓
object-typed boxes    reference (!)         value (virtual dispatch)

Override Equals  ⇒  MUST override GetHashCode to match
   because: Dictionary/HashSet search by hash bucket FIRST —
   equal objects in different buckets are simply never found.
```

### Exception flow

```text
throw ─▶ unwind stack ─▶ first matching catch (most specific first)
            │
            ├─ catch (FileNotFoundException)   ← expected: handle (fallback)
            ├─ catch (JsonException ex) when (...)  ← filtered
            ├─ catch (Exception ex) { throw; } ← rethrow: stack PRESERVED
            │                       { throw ex; } ✗ stack RESET
            └─ finally / using ─▶ cleanup runs regardless
```

---

## 4. Flashcards

**Types & data**

| Q | A |
|---|---|
| struct vs class — copy behavior? | struct: copied on assignment (independent). class: reference copied (shared object) |
| When do you choose a struct? | Small, immutable, data-only values (Point, Money, DateRange) — not "for speed" by default |
| What is boxing and why care? | Value type wrapped in a heap object to be treated as object/interface — allocation; the reason `List<int>` beats `ArrayList` |
| `int` default vs `string` default? | `0` vs `null` — value types always have a value |
| record vs class in one line? | Record: value equality + immutability ergonomics for *data*. Class: identity + behavior |
| What does `with` do? | Clone a record with selected properties changed — non-destructive update |
| `required` + `init` gives you? | Objects that must be born complete and can't change after — compiler-enforced |
| Why StringBuilder in loops? | Each `+=` copies the whole accumulated string — O(n²); SB appends to one buffer |

**Collections & LINQ**

| Q | A |
|---|---|
| Dictionary read that can't throw? | `TryGetValue(key, out var v)` (or `GetValueOrDefault`) |
| `List.Contains` vs `HashSet.Contains`? | O(n) scan vs O(1) hash — same lesson as JS Set |
| Why accept `IEnumerable<T>` instead of `List<T>`? | Humbler contract: works for arrays, sets, queries; documents read-only intent |
| LINQ ⇄ JS: Select/Where/Aggregate? | map / filter / reduce |
| `First` vs `FirstOrDefault` vs `Single`? | throws if none / null if none / throws unless exactly one — your choice documents the assumption |
| When does a LINQ query execute? | At enumeration: ToList, Count, foreach, First — not at definition. Each enumeration re-runs it |
| Multi-key ordering? | `OrderBy(x => a).ThenBy(x => b)` — not two OrderBys |

**OOP & functions**

| Q | A |
|---|---|
| Interface vs abstract class? | Contract, no state, many per class vs shared implementation + state, single inheritance. Default to interface |
| Why are C# methods not overridable by default? | Author opts in with `virtual`; child marks `override`; `sealed` closes — extension is a design decision |
| `override` vs `new` on a method? | override = real polymorphism; new = hides the base method (base-typed calls see the old one) — almost always a bug |
| `Func<int, string>` means? | A method taking int, returning string — delegate claim ticket |
| What can outsiders do to an `event`? | Only `+=` and `-=`. Only the declaring class invokes it |
| The event memory leak? | Publisher's list references subscribers — long-lived publisher pins them; unsubscribe in Dispose |
| What's an extension method really? | A static method with `this` on param 1 — instance-call *syntax*, no special access. How LINQ exists |
| What does `yield return` compile to? | A lazy state machine — values produced on demand; the engine of LINQ's deferral |

**Errors, nulls, equality, reflection**

| Q | A |
|---|---|
| `throw;` vs `throw ex;`? | `throw;` preserves the stack trace; `throw ex;` resets it — classic trivia with real consequences |
| Wrapping an exception properly? | `throw new HigherLevelException("context", innerException)` — keep the cause chain |
| Exceptions vs TryParse — the rule? | Expected failures (user input) → Try patterns; broken invariants/bugs → throw specific exceptions |
| `string` vs `string?` under NRT? | Never null (compiler-enforced) vs maybe null (must check before use) |
| What is `!` and its cost? | Null-forgiving assertion — silences the compiler, changes nothing at runtime; each one is a potential NRE |
| `int?` vs `string?` — same thing? | No: `int?` is a real wrapper struct (`Nullable<int>`, HasValue/Value); `string?` is annotation only |
| The GetHashCode contract? | Equal objects ⇒ equal hash codes — break it and hash collections lose items silently |
| Multi-field hash, easy mode? | `HashCode.Combine(a, b, c)` |
| How does xUnit find `[Fact]`s? | Reflection: scan assembly types/methods, read attributes, invoke — the universal framework pattern |
| Why are source generators replacing reflection? | Same metadata work at compile time: faster, AOT-friendly, errors surface at build |

---

## 5. Cheat Sheets

### JS → C# phrasebook

```text
const x = {...}                  var x = new Thing { ... };  (object initializer)
{...obj, a: 1}                   record + (obj with { A = 1 })
arr.map(f)                       list.Select(f)
arr.filter(f)                    list.Where(f)
arr.reduce((s,x)=>s+x, 0)        list.Sum(x => x)  /  Aggregate(seed, f)
arr.find(f)                      list.FirstOrDefault(f)
arr.some(f) / every(f)           list.Any(f) / All(f)
new Map()                        new Dictionary<K, V>()
new Set()                        new HashSet<T>()
`${a} and ${b}`                  $"{a} and {b}"
a?.b ?? c                        a?.B ?? c        (identical!)
JSON.parse / stringify           JsonSerializer.Deserialize / Serialize
[a, b] = [b, a]                  (a, b) = (b, a)
export function                  public method on a class (or static class)
closure                          closure (lambdas capture the same way)
```

### Pattern matching gallery

```csharp
if (x is null) ...                          // null check
if (x is string s) ...                      // type + bind
if (order is { Total: > 100 }) ...          // property + relational
if (e is { Customer.Address: { } addr })    // nested non-null + bind

var fee = order switch
{
    { Total: >= 100 }       => 0m,
    { Items.Count: 0 }      => throw new InvalidOperationException(),
    Rect(var w, var h)      => w * h,       // positional (records)
    null                    => 0m,
    _                       => 9.99m,
};

var label = list switch
{
    []              => "empty",             // list patterns
    [var only]      => $"one: {only}",
    [var first, ..] => $"starts {first}",
};
```

### Exception style guide

```text
throw specific types         ArgumentNullException, InvalidOperationException...
guard fast                   ArgumentException.ThrowIfNullOrWhiteSpace(x)
catch specific first         FileNotFound before IOException before Exception
add context, keep cause      new AppException("ctx", inner)
rethrow correctly            throw;   (never throw ex;)
expected failures            TryParse / Result shapes — not exceptions
cleanup                      using / finally — always runs
```

### Equality decision card

```text
need value equality on data?         → make it a record. done.
hand-rolling anyway?                 → Equals + GetHashCode + IEquatable<T>, together
hashing multiple fields?             → HashCode.Combine(...)
object used as Dictionary key?       → fields in the hash must be IMMUTABLE
comparing object-typed values?       → .Equals (virtual), not == (reference)
```

---

## 6. Spot the Bug

```csharp
// ① Compiles, prints 1. Why didn't the struct update?
var points = new List<Point>();          // struct Point { public int X; }
points.Add(new Point { X = 1 });
var p = points[0];
p.X = 99;
Console.WriteLine(points[0].X);

// ② Why does this query hit the database three times?
var query = db.Orders.Where(o => o.Total > 100);
var count = query.Count();
var first = query.First();
var list  = query.ToList();

// ③ Why is the item never found?
class Sku { public string Code = ""; public override bool Equals(object? o)
            => o is Sku s && s.Code == Code; }
var set = new HashSet<Sku> { new() { Code = "A1" } };
Console.WriteLine(set.Contains(new Sku { Code = "A1" }));   // False?!

// ④ Why is the stack trace useless in the logs?
catch (Exception ex) { logger.LogError(ex, "failed"); throw ex; }

// ⑤ Why does the widget never get garbage-collected?
public Widget(StockTicker ticker) { ticker.PriceChanged += OnPrice; }

// ⑥ Why does this throw at 2 AM but not in tests?
var name = dict["customer"];

// ⑦ Why does Describe print the BASE message for derived objects?
class Base { public string Describe() => "base"; }
class Kid : Base { public new string Describe() => "kid"; }
Base b = new Kid();
Console.WriteLine(b.Describe());
```

**Answers:**
① `points[0]` returned a *copy* (structs copy on access); you mutated the copy. Make the struct immutable, or use a class.
② Deferred execution — each terminal operation re-runs the query (3 SQL round trips). Materialize once: `var list = query.ToList();` then count/first the list.
③ `Equals` overridden without `GetHashCode` — the new Sku hashes to a different bucket; `Equals` is never even called. Override both.
④ `throw ex;` resets the stack trace to this line. Use `throw;`.
⑤ Event subscription: the long-lived ticker holds a reference to the widget via the handler list. Unsubscribe (`-=`) in `Dispose`.
⑥ Indexer throws `KeyNotFoundException` on missing keys. Use `TryGetValue` for keys that might be absent.
⑦ `new` *hides* instead of overriding — base-typed references call the base method. Make it `virtual`/`override` (or you've found a design smell).

---

## 7. One-Liners to Keep

- **"Struct copies; class shares."** Decide by the data's nature, not by performance folklore.
- **"Boxing is gift-wrapping a slip."** It's why generics won.
- **"Records for data, classes for behavior."**
- **"`with` is spread-and-override with a license."**
- **"Ask for IEnumerable, return IReadOnlyList."** Humble in, guarded out.
- **"LINQ is a recipe — every enumeration cooks it again."**
- **"`Single` is an assertion with a database bill."** Choose First/Single to document assumptions.
- **"Interfaces are the sockets; DI and tests are the plugs."**
- **"Equal objects must hash equal."** Or the hash table files them on the wrong shelf forever.
- **"`throw;` passes the evidence; `throw ex;` shreds it."**
- **"`string?` is a confession; `!` is a dare."**
- **"Attributes are sticky notes; reflection reads them; source generators read them at print time."**

---

*Pairs with: Parts [19](19-csharp-fundamentals.md) and [20](20-advanced-csharp.md).*
