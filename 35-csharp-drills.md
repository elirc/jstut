# C# Drills — Fundamentals Through Many Small Examples

Predict the output (or the compile error), then check. Run any of them with `dotnet run` in a console project — `Console.WriteLine` is the answer key.

---

## A. Value vs Reference Types

**A1.**
```csharp
int a = 5;
int b = a;
b = 9;
Console.WriteLine(a);
```
**Output:** `5` — value types copy on assignment; `b` is independent.

**A2.**
```csharp
var list1 = new List<int> { 1, 2 };
var list2 = list1;
list2.Add(3);
Console.WriteLine(list1.Count);
```
**Output:** `3` — classes copy the *reference*; one list, two names. (Identical to the JS drill — same rule, enforced by type kind.)

**A3.**
```csharp
struct Point { public int X; }
var p1 = new Point { X = 1 };
var p2 = p1;
p2.X = 9;
Console.WriteLine(p1.X);
```
**Output:** `1` — structs copy on assignment, so `p2` is a clone. Swap `struct` for `class` and it prints `9`. The declaration decides the semantics.

**A4.**
```csharp
var points = new List<Point> { new() { X = 1 } };
var p = points[0];
p.X = 99;
Console.WriteLine(points[0].X);
```
**Output:** `1` — indexing a struct out of a list returns a *copy*; you mutated the copy. This is why mutable structs are considered evil: make them immutable (`readonly struct`) or use a class.

**A5.**
```csharp
int n = default;
string? s = default;
Console.WriteLine($"[{n}] [{s ?? "null"}]");
```
**Output:** `[0] [null]` — value types default to zeroed values (never null); reference types default to null.

**A6.**
```csharp
object box1 = 42;
object box2 = 42;
Console.WriteLine(box1 == box2);
Console.WriteLine(box1.Equals(box2));
```
**Output:** `False True`. Each assignment *boxed* 42 into its own heap object; `==` on `object` is reference comparison (two boxes), `Equals` is virtual and compares the values. The boxing trap in one drill.

---

## B. Strings & Properties

**B1.**
```csharp
var s = "hello";
s.ToUpper();
Console.WriteLine(s);
```
**Output:** `hello` — strings are immutable; `ToUpper()` *returns* a new string you discarded. `s = s.ToUpper();` is the fix. (Same trap as JS's `arr.toSorted()` vs `sort()` — read the docs for "returns" vs "mutates"; for strings it's always "returns".)

**B2.**
```csharp
var a = "abc";
var b = string.Concat("ab", "c");
Console.WriteLine(a == b);
Console.WriteLine(ReferenceEquals(a, b));
```
**Output:** `True False` — string `==` is *value* equality (unlike most classes); `ReferenceEquals` shows they're different objects. Strings are the deliberate exception.

**B3.**
```csharp
class Product
{
    public required string Name { get; init; }
    public decimal Price { get; private set; }
    public bool IsFree => Price == 0;
}
var p = new Product { Name = "Mouse" };
// p.Name = "X";
// var q = new Product();
Console.WriteLine($"{p.Name} free={p.IsFree}");
```
**Output:** `Mouse free=True`. The commented lines are compile errors: `init` blocks post-construction writes; `required` blocks construction without `Name`. `IsFree` is computed on each read — a property that's secretly a method.

**B4.**
```csharp
var sb = new StringBuilder();
for (var i = 0; i < 3; i++) sb.Append(i).Append(',');
Console.WriteLine(sb.ToString().TrimEnd(','));
```
**Output:** `0,1,2`. In a loop, `+=` on a string copies the whole accumulated text every pass (O(n²)); StringBuilder appends into one buffer. (Honest alternative here: `string.Join(",", Enumerable.Range(0, 3))`.)

---

## C. Collections

**C1.**
```csharp
var stock = new Dictionary<string, int> { ["mouse"] = 5 };
Console.WriteLine(stock.GetValueOrDefault("webcam"));
Console.WriteLine(stock["webcam"]);
```
**Output:** `0`, then **throws `KeyNotFoundException`**. Unlike JS's quiet `undefined`, the indexer throws on missing keys — use `TryGetValue`/`GetValueOrDefault` for maybe-missing keys, the indexer when absence is a bug.

**C2.**
```csharp
var set = new HashSet<int> { 1, 2 };
Console.WriteLine(set.Add(2));
Console.WriteLine(set.Count);
```
**Output:** `False 2` — `Add` reports whether it inserted; sets silently keep uniques. O(1) `Contains` is the reason to reach for it over `List.Contains` (O(n)) in loops.

**C3.**
```csharp
decimal Total(IEnumerable<decimal> prices) => prices.Sum();
Console.WriteLine(Total(new List<decimal> { 1m, 2m }));
Console.WriteLine(Total(new decimal[] { 3m }));
Console.WriteLine(Total(new HashSet<decimal> { 4m }));
```
**Output:** `3 3 4` — accepting `IEnumerable<T>` makes one function serve list, array, set, and any LINQ query. Ask for the least you need.

**C4.**
```csharp
var nums = new List<int> { 1, 2, 3 };
foreach (var n in nums)
    if (n == 2) nums.Remove(n);
```
**Output:** **throws `InvalidOperationException`** — collections can't be modified during enumeration. Fix: `nums.RemoveAll(n => n == 2)` or iterate a copy. (JS arrays let you do this and silently skip elements — C# throws instead; arguably kinder.)

---

## D. LINQ

**D1.**
```csharp
var nums = new[] { 1, 2, 3, 4 };
Console.WriteLine(string.Join(",", nums.Where(n => n % 2 == 0).Select(n => n * 10)));
Console.WriteLine(nums.Sum());
Console.WriteLine(nums.Any(n => n > 3));
Console.WriteLine(nums.All(n => n > 0));
```
**Output:** `20,40` · `10` · `True` · `True`. The JS dictionary: Where=filter, Select=map, Sum≈reduce, Any=some, All=every.

**D2.**
```csharp
var q = nums.Where(n => { Console.Write("·"); return n > 1; });
Console.WriteLine("defined");
var count = q.Count();
var list = q.ToList();
```
**Output:** `defined` first (no dots!), then dots print **twice** — once for `Count`, once for `ToList`. Queries are recipes; every terminal operation re-cooks. Materialize once (`ToList`) if you'll consume twice.

**D3.**
```csharp
var threshold = 2;
var q2 = nums.Where(n => n > threshold);
threshold = 3;
Console.WriteLine(q2.Count());
```
**Output:** `1` (only 4 passes). The lambda *closed over the variable* — it reads `threshold` at execution (3), not definition (2). Deferred execution + closures: the combo that surprises everyone once.

**D4.**
```csharp
var people = new[] { ("Ada", 36), ("Bob", 25), ("Cy", 36) };
var byAge = people.OrderByDescending(p => p.Item2).ThenBy(p => p.Item1);
Console.WriteLine(string.Join(" ", byAge.Select(p => p.Item1)));
```
**Output:** `Ada Cy Bob` — `OrderBy...ThenBy` is the multi-key sort (two `OrderBy`s in a row would re-sort and discard the first).

**D5.**
```csharp
var empty = new int[0];
Console.WriteLine(empty.FirstOrDefault());
Console.WriteLine(empty.First());
```
**Output:** `0`, then **throws `InvalidOperationException`**. `First` asserts non-emptiness; `FirstOrDefault` returns `default` (0 for int — note you can't tell "missing" from "actually 0"; for classes you get null). `Single` additionally throws if there's *more than one* — pick the one that documents your assumption.

**D6.**
```csharp
var words = new[] { "apple", "avocado", "banana" };
var groups = words.GroupBy(w => w[0])
                  .ToDictionary(g => g.Key, g => g.Count());
Console.WriteLine(string.Join(",", groups.Select(kv => $"{kv.Key}:{kv.Value}")));
```
**Output:** `a:2,b:1` — `GroupBy` + `ToDictionary` is the groupBy/keyBy reshape (the JS reduce-into-object drill, built in).

---

## E. OOP

**E1.**
```csharp
class Base { public virtual string Who() => "base"; }
class KidA : Base { public override string Who() => "kidA"; }
class KidB : Base { public new string Who() => "kidB"; }

Base a = new KidA(); Base b = new KidB();
Console.WriteLine(a.Who() + " " + b.Who());
```
**Output:** `kidA base`. `override` participates in polymorphism (the base-typed call dispatches to the child); `new` *hides* — base-typed references see the base method. `new` on a method is almost always an accident.

**E2.**
```csharp
interface IShape { double Area(); }
class Circle(double r) : IShape { public double Area() => Math.PI * r * r; }
class Square(double s) : IShape { public double Area() => s * s; }

IShape[] shapes = [new Circle(1), new Square(2)];
Console.WriteLine(shapes.Sum(s => s.Area()).ToString("F2"));
```
**Output:** `7.14` — code against the contract (`IShape`), iterate uniformly, dispatch polymorphically. Primary constructors (`Circle(double r)`) keep it terse.

**E3.**
```csharp
abstract class Job
{
    public void Run() { Console.Write("start→"); Execute(); Console.Write("→done"); }
    protected abstract void Execute();
}
class Cleanup : Job { protected override void Execute() => Console.Write("cleaning"); }
new Cleanup().Run();
```
**Output:** `start→cleaning→done` — the template method: the base owns the workflow, the child fills the hole. The legitimate inheritance use case.

**E4.**
```csharp
record Money(decimal Amount, string Currency);
var m1 = new Money(10m, "USD");
var m2 = new Money(10m, "USD");
var m3 = m1 with { Amount = 9m };
Console.WriteLine(m1 == m2);
Console.WriteLine(m1 == m3);
Console.WriteLine(m1);
```
**Output:** `True False Money { Amount = 10, Currency = USD }`. Records get value equality, `with` cloning, and readable `ToString` — for free. A `class` here would print `False` on line one (reference equality).

---

## F. Exceptions & Null

**F1.**
```csharp
try
{
    Console.Write("a ");
    throw new InvalidOperationException("boom");
}
catch (ArgumentException) { Console.Write("arg "); }
catch (InvalidOperationException e) { Console.Write($"inv:{e.Message} "); }
finally { Console.Write("fin"); }
```
**Output:** `a inv:boom fin` — first *matching* catch wins (by type), `finally` always runs.

**F2.**
```csharp
int.TryParse("42px", out var n1);
var ok = int.TryParse("42", out var n2);
Console.WriteLine($"{n1} {ok} {n2}");
```
**Output:** `0 True 42` — TryParse never throws; failure leaves `default` in the out var and returns false. (Contrast `parseInt("42px")` in JS = 42 — C# is stricter; `int.Parse("42px")` would throw.)

**F3.**
```csharp
string? nick = null;
Console.WriteLine(nick?.Length);
Console.WriteLine(nick ?? "(none)");
Console.WriteLine(nick!.Length);
```
**Output:** *(empty line — null)*, `(none)`, then **throws `NullReferenceException`**. `?.` and `??` behave exactly like JS; `!` silences the compiler and changes nothing at runtime — the crash it warned about happens on schedule.

**F4.**
```csharp
string Display(object? o) => o switch
{
    null            => "(null)",
    int n when n > 9 => $"big {n}",
    int n           => $"int {n}",
    string s        => $"str {s}",
    _               => "other",
};
Console.WriteLine(Display(null) + " " + Display(12) + " " + Display(3) + " " + Display("x"));
```
**Output:** `(null) big 12 int 3 str x` — switch expressions test type + condition + bind in one arm, top to bottom, first match wins.

**F5.**
```csharp
catch (Exception ex)
{
    // Version A: throw;
    // Version B: throw ex;
}
```
**Difference:** A rethrows with the *original stack trace* intact; B resets the trace to this line — the log now points at your catch block instead of the actual failure site. Always `throw;`.

---

## G. Generics & Delegates

**G1.**
```csharp
T Pick<T>(T a, T b, bool first) => first ? a : b;
Console.WriteLine(Pick(1, 2, true));
Console.WriteLine(Pick("x", "y", false));
```
**Output:** `1 y` — `T` inferred per call; one implementation, every type, no boxing for the int case (reified generics).

**G2.**
```csharp
T Largest<T>(T a, T b) where T : IComparable<T> => a.CompareTo(b) >= 0 ? a : b;
Console.WriteLine(Largest(3, 7));
Console.WriteLine(Largest("apple", "pear"));
```
**Output:** `7 pear` — the constraint unlocks `CompareTo`; without it `T` only has `object`'s members.

**G3.**
```csharp
Func<int, int> dbl = n => n * 2;
Action<string> log = s => Console.Write(s + " ");
Func<int, bool> isEven = n => n % 2 == 0;

log(dbl(21).ToString());
Console.WriteLine(new[] { 1, 2, 3 }.Count(isEven));
```
**Output:** `42 1` — `Func<in..., out>` returns a value, `Action` returns void. Read `Func<int, bool>` as "int in, bool out" — then every LINQ signature becomes legible.

**G4.**
```csharp
int counter = 0;
Action bump = () => counter++;
bump(); bump();
Console.WriteLine(counter);
```
**Output:** `2` — lambdas close over variables exactly like JS. Same closure rules, same power, same leak potential (a stored lambda keeps `counter`'s home alive).

---

## Scorecard

Misses in: A → Topic 111 · B → 112/114 · C → 115 · D → 116 · E → 117/122 · F → 119/120 · G → 118/121.
The four to overtrain: **A4** (struct copy from a list), **D2/D3** (deferred execution + closure), **E1** (override vs new), **F5** (`throw;`). They're the classic C# interview discriminators.
