# C# & .NET — The Very Basics (From Zero)

This file is the ground floor of the C#/.NET track. Parts 19–23 assume you can already read C# and jump straight to the type system and the platform; this file assumes **nothing** — it starts at "what is .NET", walks through your first program, and builds up every basic construct (variables, control flow, loops, methods, classes) one at a time. Work through it before [Part 19](19-csharp-fundamentals.md) if C# is brand new to you, or skim it as a syntax reference. Examples target modern C# (.NET 8+).

---

## 1. What Is C#? What Is .NET? (And How They Relate)

### Definition

**C#** ("C sharp") is a programming language — the thing you write. **.NET** is the platform that runs it: a **runtime** (the CLR, which executes your compiled code and manages memory), a huge **standard library** (the BCL — strings, collections, files, HTTP, dates, all built in), and an **SDK** (the `dotnet` command-line tool that creates, builds, and runs projects). You write C#; .NET makes it go.

### Use case 1: the pieces, mapped out

```text
You write:        Program.cs            (C# source code — human-readable text)
The compiler:     turns it into IL      (intermediate language, stored in a .dll)
The runtime:      the CLR loads the IL, compiles it to machine code, runs it,
                  and cleans up memory automatically (garbage collection)
The SDK:          the `dotnet` CLI — your entry point for everything:
                  dotnet new / run / build / test / publish
```

**Explanation:** Unlike JavaScript (interpreted from source by the browser or Node) or C (compiled straight to machine code), C# takes a middle path: compiled ahead of time to IL, then translated to machine code as it runs. You don't need this detail to write code, but it explains two things you'll notice immediately: there *is* a build step (typos are caught before anything runs), and the output is a `.dll` file, not an `.exe` with raw machine code in it.

### Use case 2: which ".NET" people mean

```text
.NET (8, 9, 10...)      → the modern one. Cross-platform (Windows/Mac/Linux),
                          open source. This is what you learn and what new
                          projects use. Sometimes called ".NET Core" (its old name).

.NET Framework (4.x)    → the legacy Windows-only version. Maintained but frozen.
                          You'll meet it in old codebases, not new ones.

ASP.NET Core            → .NET's web framework (like Express for Node).
                          For APIs and websites. Built on .NET, not separate.
```

**Explanation:** The naming history is genuinely confusing, so settle it now: when this tutorial (or a job posting, or a doc page) says ".NET", it means the modern cross-platform one. ".NET Framework" with a version like 4.8 is the old line. "ASP.NET Core" is not a different platform — it's the web part of .NET, the way Express is a library on top of Node.

---

## 2. Install the SDK & Run Your First Program

### Definition

The **SDK** (Software Development Kit) gives you the `dotnet` command. `dotnet new console` scaffolds a minimal project, `dotnet run` compiles and executes it. A brand-new console project is two files: `Program.cs` (your code) and a `.csproj` (project settings).

### Use case 1: hello world, end to end

```bash
# 1. Install the SDK from https://dotnet.microsoft.com/download  (then verify:)
dotnet --version          # e.g. 8.0.404

# 2. Create a project in a new folder
dotnet new console -n HelloApp
cd HelloApp

# 3. Run it
dotnet run                # prints: Hello, World!
```

```csharp
// Program.cs — the entire generated program is one line:
Console.WriteLine("Hello, World!");
```

**Explanation:** That one line is a complete C# program thanks to **top-level statements** (more in Topic 3). `Console.WriteLine` prints a line of text to the terminal — it's C#'s `console.log`. The edit-run loop you'll repeat hundreds of times: change `Program.cs`, save, `dotnet run`. If the code doesn't compile, `dotnet run` prints the errors with file and line numbers instead of running — read the *first* error first; later ones are often knock-on effects.

### Use case 2: the project file you got for free

```xml
<!-- HelloApp.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>      <!-- which .NET version -->
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
</Project>
```

**Explanation:** The `.csproj` is the project's settings file (Node's `package.json` plays the same role). You rarely edit it by hand at this stage — just know what it is: it says "this is an executable, targeting .NET 8" and turns on two modern defaults. Every `.cs` file in the folder is automatically part of the project; there's no list of source files to maintain.

---

## 3. Anatomy of a C# Program

### Definition

C# code lives in **namespaces** (folders for code), inside **classes** (containers for data and behavior), as **methods** (named blocks of code). Traditionally every program needed a class with a `Main` method as the entry point; modern **top-level statements** let one file skip the ceremony. **`using` directives** import namespaces so you can use short names.

### Use case 1: the classic form vs. the modern form

```csharp
// CLASSIC (what you'll see in older code and most tutorials):
using System;                          // import the System namespace

namespace HelloApp                     // this code's "address"
{
    class Program                      // a class to hold the method
    {
        static void Main(string[] args)   // the entry point — runs first
        {
            Console.WriteLine("Hello!");
        }
    }
}

// MODERN (top-level statements — exactly equivalent):
Console.WriteLine("Hello!");
```

**Explanation:** The compiler generates the class-and-Main wrapper for you in the modern form — it's still there, just invisible. Learn to read both: new project templates use top-level statements, but the vast majority of existing code (and Stack Overflow answers) uses the classic form. Only **one** file per project can use top-level statements; every other file uses classes explicitly.

### Use case 2: usings, and why `Console` works without one

```csharp
// Without a using, you'd write the full name every time:
System.Console.WriteLine("verbose");

// With `using System;` at the top of the file:
Console.WriteLine("short");

// Modern projects enable "implicit usings" — the common ones
// (System, System.Collections.Generic, System.Linq, ...) are
// imported automatically, which is why new projects need no usings at all.
```

**Explanation:** `using System;` means "let me say `Console` instead of `System.Console`" — same idea as a JS `import`, except it imports a whole namespace of names at once and there's no file path: the compiler already knows about every type in your project and its libraries. When you use a type the compiler can't find, the fix is usually a missing `using` at the top of the file — your editor will offer to add it.

### Use case 3: statements, blocks, comments, and the semicolon

```csharp
int x = 5;                 // a statement — ends with a semicolon. Not optional.

if (x > 3)                 // a block — curly braces group statements
{
    Console.WriteLine("big");
}

// single-line comment
/* multi-line
   comment */

/// <summary>XML doc comment — shows up in editor tooltips.</summary>
void Documented() { }
```

**Explanation:** Three mechanical rules that JS lets you be sloppy about: every statement ends with `;` (the compiler errors if you forget — it won't guess); names are case-sensitive and `Console.writeline` does not exist; and code outside a method (other than the one top-level file) won't compile — everything lives in a method in a class.

---

## 4. Variables & Basic Types

### Definition

A **variable** is a named storage slot **with a declared type** — the type says what kind of data fits, and it never changes. The everyday types: `int` (whole numbers), `double` (decimals, fast but approximate), `decimal` (decimals, exact — money), `bool` (`true`/`false`), `string` (text), `char` (a single character). `var` asks the compiler to **infer** the type from the right-hand side — it's still just as fixed.

### Use case 1: declaring and assigning

```csharp
int age = 34;                  // type, name, value
string name = "Ada";
bool isAdmin = false;
double temperature = 98.6;
decimal price = 19.99m;        // m suffix = decimal literal (required)
char grade = 'A';              // single quotes for char, double for string

age = 35;                      // reassigning is fine — same type
// age = "old";                // ❌ compile error — wrong type
// int height;
// Console.WriteLine(height);  // ❌ compile error — used before assigned

const double Pi = 3.14159;     // const: fixed forever, must be set here
```

**Explanation:** This is the central difference from JavaScript: the type is part of the variable, checked at compile time. A whole category of JS bugs — passing a string where a number was expected, typo'ing a property name — simply fails to compile in C#. Also note the compiler tracks *definite assignment*: you cannot read a local variable before giving it a value, so there is no `undefined`.

### Use case 2: `var` — inference, not dynamism

```csharp
var count = 10;                // compiler infers int — identical to: int count = 10;
var label = "items";           // string
var ready = true;              // bool

// count = "ten";              // ❌ still a compile error — count IS an int

var nums = new List<int>();    // var shines here: avoids writing List<int> twice
// var mystery;                // ❌ var needs an initializer to infer from
```

**Explanation:** `var` is *not* JS's `var` and is nothing like dynamic typing — it's purely shorthand: the compiler writes the type in for you. Idiomatic C# uses `var` when the type is obvious from the right side (`var user = new User()`) and the explicit type when it isn't (`int timeout = GetConfigValue()`). Either way you get full compile-time checking.

### Use case 3: picking a number type

```csharp
int items = 42;                    // default whole-number type (±2.1 billion)
long views = 8_000_000_000;        // bigger whole numbers (underscores = readability)
double ratio = 0.1 + 0.2;          // 0.30000000000000004 — binary floating point!
decimal money = 0.1m + 0.2m;       // 0.3 exactly — use decimal for money. Always.
```

**Explanation:** `double` has the same floating-point quirks as every JS number (`0.1 + 0.2 != 0.3`) because it *is* the same format. `decimal` stores base-10 fractions exactly at the cost of speed — the rule worth memorizing on day one: **money is `decimal`**, measurements and math are `double`, counts are `int`. Unlike JS, integer types are true integers — no `.0`, no precision loss until they overflow their range.

---

## 5. Console Input & Output

### Definition

`Console.WriteLine(text)` prints a line; `Console.Write(text)` prints without the newline; `Console.ReadLine()` waits for the user to type a line and returns it **as a string**. To treat typed input as a number you must convert it — `int.Parse` (throws on bad input) or `int.TryParse` (returns false instead).

### Use case 1: a complete interactive program

```csharp
Console.Write("What's your name? ");      // Write = no newline; cursor stays on the line
string? name = Console.ReadLine();        // returns what was typed (or null at end-of-input)

Console.Write("What year were you born? ");
string? input = Console.ReadLine();
int year = int.Parse(input!);             // string "1990" → int 1990

Console.WriteLine($"Hi {name}, you turn {DateTime.Now.Year - year} this year.");
```

**Explanation:** Everything `ReadLine` gives you is a string — `"1990"` is text, and `"1990" - 1` doesn't compile (C# never silently coerces like JS's `"5" - 1`). `int.Parse` does the conversion explicitly and *throws an exception* if the text isn't a number, which crashes the program — fine for scratch programs, not for real input. The `$"..."` syntax is string interpolation (Topic 6).

### Use case 2: `TryParse` — the safe way to read numbers

```csharp
Console.Write("Enter a quantity: ");
string? raw = Console.ReadLine();

if (int.TryParse(raw, out int qty))       // true if it parsed; result lands in qty
{
    Console.WriteLine($"Ordering {qty} units.");
}
else
{
    Console.WriteLine($"'{raw}' is not a whole number.");
}
```

**Explanation:** `TryParse` is the standard pattern for "this might not be valid": it returns `bool` for success and delivers the parsed value through the `out` parameter, so bad input becomes an `if` branch instead of a crash. You'll see this try-pattern all over .NET (`Dictionary.TryGetValue`, `DateTime.TryParse`). The `out int qty` declares the variable right at the call site.

---

## 6. Strings: The Essentials

### Definition

A `string` is text — double-quoted, made of characters, **immutable** (every "change" produces a new string). **String interpolation** (`$"...{expr}..."`) embeds values directly in text. Strings come with a large built-in method set: `Length`, `Contains`, `ToUpper`, `Trim`, `Split`, `Replace`, and more.

### Use case 1: building text

```csharp
string first = "Ada";
string last = "Lovelace";

string full = first + " " + last;              // concatenation works...
string better = $"{first} {last}";             // ...interpolation is idiomatic
string report = $"{full} would be {DateTime.Now.Year - 1815} years old.";

string path = "C:\\Users\\Ada";                // \ must be escaped...
string easier = @"C:\Users\Ada";               // ...or use a verbatim string @""
string quote = "She said \"hello\".";          // escaped quotes
string multi = """
    Triple-quoted raw strings (C# 11+)
    span lines, no escapes needed: C:\Users\Ada, "quotes" fine.
    """;
```

**Explanation:** Interpolation is JS template literals with `$"` instead of backticks — any expression goes inside `{}`. The three quoting styles each solve an annoyance: `@""` turns off backslash-escaping (file paths, regexes), `"""` handles multi-line text with quotes in it. One coercion note: `"Total: " + 42` compiles (the number is converted to text), but `"5" - 1` does not — `-` has no string meaning.

### Use case 2: the everyday method toolkit

```csharp
string s = "  Hello, World  ";

s.Length;                       // 16 — a property, not a method (no parens)
s.Trim();                       // "Hello, World"  — strips outer whitespace
s.ToUpper();                    // "  HELLO, WORLD  "
s.Contains("World");            // true
s.StartsWith("  He");           // true
s.Replace("World", "C#");       // "  Hello, C#  "
s.IndexOf("World");             // 9   (-1 if not found)
s.Substring(2, 5);              // "Hello" — start index, length

string csv = "red,green,blue";
string[] parts = csv.Split(',');           // ["red", "green", "blue"]
string joined = string.Join(" | ", parts); // "red | green | blue"

s == "  Hello, World  ";        // true — == compares CONTENT for strings
```

**Explanation:** Two things to fix in your mental model coming from JS: methods that "change" the string actually return a new one (`s.Trim()` alone does nothing — assign the result: `s = s.Trim()`), and `==` on strings compares the characters, not object identity, so it works the way you'd hope. Indexing works too — `s[0]` is the `char` `' '` — and strings are zero-indexed like everything else.

---

## 7. Operators, Conditions & Boolean Logic

### Definition

C# has the operator set you expect: arithmetic (`+ - * / %`), comparison (`== != < > <= >=`), logical (`&&` and, `||` or, `!` not), and compound assignment (`+= -= *= ++ --`). Conditions must be **actual `bool` values** — there is no truthy/falsy.

### Use case 1: arithmetic, with the one big trap

```csharp
int a = 7, b = 2;

a + b;        // 9
a % b;        // 1  — remainder (modulo)
a / b;        // 3  — ⚠️ INTEGER division: int / int drops the fraction!
7.0 / 2;      // 3.5 — make either side a double and you get real division
(double)a / b;// 3.5 — or cast explicitly

int n = 5;
n++;          // n is 6  (n-- to decrement)
n += 10;      // n is 16 (shorthand for n = n + 10)
```

**Explanation:** Integer division is the classic day-one bug: `total / count` for an average silently truncates `3.5` to `3` when both are `int`s. The fix is making one operand floating-point — `(double)total / count`. Everything else behaves like JS, minus the weirdness: there's no `===` because `==` doesn't coerce types in the first place (`5 == "5"` is a compile error, not `true`).

### Use case 2: no truthy/falsy — conditions are bools, period

```csharp
int count = 0;
string name = "";

// if (count) { }            // ❌ compile error — int is not bool
if (count > 0) { }           // ✅ say what you mean
if (name.Length == 0) { }    // ✅ or: string.IsNullOrEmpty(name)

bool canEdit = isAdmin || (isOwner && !isLocked);   // && and || short-circuit, like JS

string label = count == 1 ? "item" : "items";       // ternary — same as JS

// ?? : null-coalescing — fallback when the left side is null
string display = nickname ?? "anonymous";
```

**Explanation:** JS's "is `0` falsy? is `''` falsy? is `[]` truthy?" quiz simply doesn't exist — `if` takes a `bool` and nothing else, so every condition states its actual test. `??` looks like JS's nullish coalescing and is: left side if non-null, otherwise the right. `&&`/`||` only work on bools though — `name || "default"` doesn't compile; use `??` for null fallbacks.

---

## 8. Control Flow: `if` / `else` and `switch`

### Definition

`if` / `else if` / `else` runs the first branch whose condition is true. `switch` matches one value against many possible cases — as a **statement** (run code per case) or, in modern C#, as an **expression** (produce a value per case).

### Use case 1: if/else chains

```csharp
int score = 87;

if (score >= 90)
{
    Console.WriteLine("A");
}
else if (score >= 80)
{
    Console.WriteLine("B");      // ← this runs; the chain stops at the first match
}
else
{
    Console.WriteLine("C or below");
}

// Braces are optional for a single statement — but always using them
// prevents the classic "added a second line, forgot it's outside the if" bug.
if (score > 100) Console.WriteLine("impossible");
```

**Explanation:** Identical shape to JavaScript. The conditions run top to bottom and exactly one branch executes. Worth internalizing early: since conditions must be `bool` (Topic 7), there's no `if (user)` to check for null — write `if (user != null)`.

### Use case 2: switch, both forms

```csharp
// Statement form — classic, each case needs break:
switch (day)
{
    case "Sat":
    case "Sun":                          // fall-through allowed only for EMPTY cases
        Console.WriteLine("Weekend");
        break;                           // required — no silent fall-through
    case "Fri":
        Console.WriteLine("Almost!");
        break;
    default:
        Console.WriteLine("Weekday");
        break;
}

// Expression form (modern) — each arm produces a value:
string mood = day switch
{
    "Sat" or "Sun" => "Weekend!",
    "Fri"          => "Almost!",
    _              => "Weekday",         // _ = default, like default:
};
```

**Explanation:** The statement form is JS's `switch` with one safety upgrade: forgetting `break` is a compile error rather than a silent fall-through bug. The expression form is the one modern C# prefers when each case maps to a value — more compact, and the compiler warns if your arms don't cover every possible input. Start with whichever reads clearer; you'll see both everywhere.

---

## 9. Loops: `for`, `while`, `do-while`, `foreach`

### Definition

`for` loops a counter through a range; `while` repeats while a condition holds; `do-while` is `while` but always runs at least once; **`foreach` visits each element of a collection** and is the loop you'll write most. `break` exits a loop early; `continue` skips to the next iteration.

### Use case 1: the counting loops

```csharp
for (int i = 0; i < 5; i++)              // start; keep-going-while; step
{
    Console.WriteLine($"i = {i}");       // 0, 1, 2, 3, 4
}

int countdown = 3;
while (countdown > 0)                    // check first, then run
{
    Console.WriteLine(countdown);
    countdown--;                          // forget this → infinite loop
}

string? answer;
do
{
    Console.Write("Type yes: ");          // runs at least once — good for input prompts
    answer = Console.ReadLine();
} while (answer != "yes");
```

**Explanation:** Byte-for-byte the same syntax as JavaScript. The choice heuristic: known count or need the index → `for`; repeat until something changes → `while`; must run once before you can check (like prompting) → `do-while`. The loop variable `i` only exists inside the loop.

### Use case 2: `foreach`, `break`, and `continue`

```csharp
string[] colors = { "red", "green", "blue", "stop", "violet" };

foreach (string color in colors)         // no index, no bounds — just each element
{
    if (color == "stop") break;          // exit the loop entirely
    if (color == "green") continue;      // skip this one, move to the next
    Console.WriteLine(color);            // red, blue
}

// Need the index too? Use for, or track it yourself:
for (int i = 0; i < colors.Length; i++)
    Console.WriteLine($"{i}: {colors[i]}");
```

**Explanation:** `foreach` is JS's `for...of` and the default choice for collections — no off-by-one errors, no index bookkeeping, works on arrays, lists, dictionaries, anything iterable. Two rules it enforces: you can't reassign the loop variable, and you can't add/remove items in the collection you're looping over (that throws). When you genuinely need the position, fall back to `for`.

---

## 10. Arrays

### Definition

An **array** (`T[]`) is a fixed-length, zero-indexed sequence where every element has the same type. The length is set at creation and never changes — for a growable sequence you'll use `List<T>` (Topic 11), but arrays are the foundation and appear everywhere (`string[] args`, `Split` results).

### Use case 1: creating and using arrays

```csharp
int[] scores = new int[3];               // [0, 0, 0] — sized, filled with defaults
scores[0] = 90;
scores[2] = 75;                          // indexes 0..Length-1
// scores[3] = 1;                        // 💥 runtime IndexOutOfRangeException

string[] names = { "Ada", "Linus", "Grace" };   // literal — size inferred (3)
int[] primes = [2, 3, 5, 7];                    // collection expression (C# 12+)

names.Length;                            // 3 — property, like JS .length
names[names.Length - 1];                 // "Grace" — classic last-element
names[^1];                               // "Grace" — index-from-end shorthand

foreach (string n in names)
    Console.WriteLine(n);
```

**Explanation:** Two differences from JS arrays: the length is **fixed** (no `push` — that's `List<T>`'s job) and the element type is **enforced** (`names[0] = 42` won't compile). Reading past the end throws an exception at runtime instead of returning `undefined` — louder, but the bug surfaces immediately at the broken line. The `^1` "from the end" index is a nice modern convenience.

### Use case 2: built-in helpers and sorting

```csharp
int[] nums = [5, 1, 4, 2, 3];

Array.Sort(nums);                        // [1,2,3,4,5] — sorts IN PLACE
Array.Reverse(nums);                     // [5,4,3,2,1]
Array.IndexOf(nums, 4);                  // 1
nums.Contains(3);                        // true
nums.Sum();                              // 15  ┐ these come from LINQ
nums.Max();                              // 5   ┘ (Part 19, Topic 116 — the map/filter/reduce of C#)
```

**Explanation:** `Array.Sort` sorts numbers numerically by default — no JS-style `[10, 9].sort()` → `[10, 9]` surprise from string comparison. The `Sum`/`Max`/`Contains` family comes from LINQ, C#'s equivalent of JS's `map`/`filter`/`reduce` array methods, which gets full treatment in Part 19. Note `Sort` mutates the array rather than returning a new one.

---

## 11. `List<T>` and `Dictionary<K,V>`: The Workhorse Collections

### Definition

`List<T>` is a growable array — `Add`, `Remove`, index access, `Count` — and is the default collection for "a bunch of things in order." `Dictionary<TKey, TValue>` stores key → value pairs with fast lookup — the default for "find a thing by its key." The `<T>` syntax is a **generic type parameter**: `List<int>` holds ints, `List<string>` holds strings, checked at compile time.

### Use case 1: List — the everyday sequence

```csharp
var todo = new List<string>();           // empty, grows as needed
todo.Add("write code");
todo.Add("test code");
todo.Add("ship it");

todo.Count;                              // 3 (Count, not Length, for lists)
todo[0];                                 // "write code" — same indexing as arrays
todo.Remove("test code");                // remove by value (first match)
todo.RemoveAt(0);                        // remove by index
todo.Contains("ship it");                // true
todo.Insert(0, "plan");                  // insert at position

var nums = new List<int> { 3, 1, 2 };    // collection initializer
nums.Sort();                             // [1, 2, 3]

foreach (var item in todo)
    Console.WriteLine(item);
```

**Explanation:** `List<T>` is the closest thing to a JS array: it grows (`Add` ≈ `push`), indexes, and iterates. The generic parameter is doing real work — `todo.Add(42)` is a compile error because `todo` is a `List<string>`, a guarantee JS arrays never give you. Habit to build: reach for `List<T>` by default; use a raw array only when the size is truly fixed or an API hands you one.

### Use case 2: Dictionary — lookup by key

```csharp
var stock = new Dictionary<string, int>
{
    ["apple"] = 5,
    ["banana"] = 12,
};

stock["cherry"] = 30;                    // add or overwrite by key
stock["apple"];                          // 5 — fast lookup
// stock["mango"];                       // 💥 KeyNotFoundException — missing key THROWS

if (stock.TryGetValue("mango", out int qty))   // the safe lookup pattern
    Console.WriteLine(qty);
else
    Console.WriteLine("no mangoes");

stock.ContainsKey("banana");             // true
stock.Remove("apple");
stock.Count;                             // 2

foreach (var (fruit, amount) in stock)   // iterate key/value pairs
    Console.WriteLine($"{fruit}: {amount}");
```

**Explanation:** This is JS's `Map` (or a plain object used as a lookup), with one behavioral difference that bites everyone once: reading a missing key **throws** instead of returning `undefined`. The idiomatic guard is `TryGetValue` — the same try-pattern as `int.TryParse` from Topic 5. Keys are unique; assigning to an existing key replaces its value.

---

## 12. Methods: Defining Your Own

### Definition

A **method** is a named, reusable block: a **return type** (or `void` for "returns nothing"), a name, **typed parameters**, and a body. Callers pass **arguments** matching the parameter types; the compiler rejects wrong types or wrong counts. Parameters can have **defaults**, and arguments can be passed by **name**.

### Use case 1: defining and calling

```csharp
// return type → int        parameters: two ints
int Add(int a, int b)
{
    return a + b;                        // must return an int on every path
}

void Greet(string name)                  // void = no return value
{
    Console.WriteLine($"Hello, {name}!");
}

int Square(int n) => n * n;              // expression-bodied — shorthand for one-liners

int sum = Add(2, 3);                     // 5
Greet("Ada");
// Add("2", 3);                          // ❌ compile error — string is not int
// Add(2);                               // ❌ compile error — missing argument
```

**Explanation:** The signature is a contract the compiler enforces both ways: callers must pass an `int` and an `int`, and the body must `return` an `int` on every code path (forgetting a return in some branch is a compile error, not an `undefined` at runtime). The `=>` form is just shorthand — same method, one expression. In a top-level-statements file you can declare methods like this directly; inside classes they get an access modifier (Topic 13).

### Use case 2: defaults, named arguments & overloading

```csharp
decimal Total(decimal price, int qty = 1, decimal taxRate = 0.08m)
    => price * qty * (1 + taxRate);

Total(10m);                              // 10.80 — defaults fill in qty and taxRate
Total(10m, 3);                           // positional
Total(10m, taxRate: 0.2m);               // named — skip qty, stay readable

// Overloading: same name, different parameter lists — the compiler picks by arguments
void Log(string message) => Console.WriteLine(message);
void Log(string message, int severity) => Console.WriteLine($"[{severity}] {message}");

Log("started");                          // calls the first
Log("disk full", 3);                     // calls the second
```

**Explanation:** Defaults work like JS default parameters. Named arguments (`taxRate: 0.2m`) have no JS equivalent and shine when a call would otherwise be a row of unexplained literals. **Overloading** — multiple methods sharing a name, distinguished by their parameters — is also new territory coming from JS (where a second `function Log` would overwrite the first); .NET's own libraries use it heavily (`Console.WriteLine` has ~18 overloads).

---

## 13. Classes & Objects: The Basics

### Definition

A **class** is a blueprint that bundles data (**properties**) and behavior (**methods**); an **object** is one instance created from it with `new`. A **constructor** runs at creation to set the object up. **Access modifiers** control visibility: `public` (anyone), `private` (this class only — the default).

### Use case 1: a complete small class

```csharp
public class BankAccount
{
    public string Owner { get; set; }            // property — data the object holds
    public decimal Balance { get; private set; } // readable by all, changed only in here

    public BankAccount(string owner, decimal opening)   // constructor
    {
        Owner = owner;
        Balance = opening;
    }

    public void Deposit(decimal amount)          // method — behavior
    {
        if (amount <= 0) throw new ArgumentException("Deposit must be positive.");
        Balance += amount;
    }
}

var acct = new BankAccount("Ada", 100m);         // construct an instance
acct.Deposit(50m);
Console.WriteLine($"{acct.Owner}: {acct.Balance}");   // Ada: 150
// acct.Balance = 1_000_000m;                    // ❌ compile error — private set
```

**Explanation:** Conceptually identical to a JS class, with the type system woven through: properties have types, the constructor's parameters are checked, and `private set` makes "balance only changes through `Deposit`" a *compiler-enforced* rule rather than a convention. `{ get; set; }` is an **auto-property** — a typed data slot with room to add validation later without changing callers (the full property story is Part 19, Topic 112).

### Use case 2: each instance is independent; objects are references

```csharp
var a = new BankAccount("Ada", 100m);
var b = new BankAccount("Bob", 100m);
a.Deposit(50m);
Console.WriteLine(b.Balance);            // 100 — separate objects, separate data

var alias = a;                           // copies the REFERENCE, not the object
alias.Deposit(25m);
Console.WriteLine(a.Balance);            // 175 — same object, two names

BankAccount? none = null;                // a reference can be null...
// none.Deposit(1m);                     // 💥 NullReferenceException at runtime
if (none != null) none.Deposit(1m);      // guard it (more in Topic 16)
```

**Explanation:** Same mental model as JS objects: variables hold references, assignment shares, and two `new` calls give two independent objects. `NullReferenceException` — calling a member on a `null` reference — is .NET's most famous runtime error (JS's "cannot read properties of undefined"); modern C# has compiler help for it covered in Topic 16. The deeper value-vs-reference story (structs vs classes) opens Part 19.

---

## 14. `static`: Belonging to the Class, Not the Instance

### Definition

A **static** member belongs to the class itself rather than to any instance — accessed as `ClassName.Member`, no `new` required. A **static class** can *only* contain static members and can't be instantiated at all — the standard shape for utility/helper code.

### Use case 1: static vs instance, side by side

```csharp
public class Counter
{
    public static int TotalCreated { get; private set; }   // ONE shared slot for the class
    public int Value { get; private set; }                 // one slot PER instance

    public Counter() => TotalCreated++;                    // every construction bumps the shared count
    public void Increment() => Value++;
}

var c1 = new Counter();
var c2 = new Counter();
c1.Increment(); c1.Increment();

Console.WriteLine(c1.Value);             // 2  — instance state
Console.WriteLine(c2.Value);             // 0  — independent
Console.WriteLine(Counter.TotalCreated); // 2  — accessed via the CLASS name
```

**Explanation:** Ask "does this data/behavior describe *one object* or *the concept as a whole*?" Per-object → instance member; whole-concept → static. You've been using statics all along: `Console.WriteLine`, `int.Parse`, `Math.Max` are all static methods — that's why you never write `new Console()`.

### Use case 2: static classes for helpers

```csharp
public static class TemperatureConverter            // static class: a bag of functions
{
    public static double ToFahrenheit(double c) => c * 9 / 5 + 32;
    public static double ToCelsius(double f) => (f - 32) * 5 / 9;
}

TemperatureConverter.ToFahrenheit(100);  // 212 — no instance, no state
// new TemperatureConverter();           // ❌ compile error — can't instantiate
```

**Explanation:** A static class is C#'s version of a JS module that just exports functions — pure input→output helpers with no per-object state. `Math` and `Console` are exactly this. Rule of thumb: if a method never touches instance properties, it can be static; if a class is all such methods, make the class static so the compiler documents that fact.

---

## 15. Enums: Named Sets of Options

### Definition

An **enum** defines a type whose values are a fixed set of named constants — `OrderStatus.Shipped` instead of magic numbers or strings. Under the hood each name maps to an integer, but the point is the *type*: a variable of type `OrderStatus` can only hold one of its declared values.

### Use case 1: declaring and using

```csharp
public enum OrderStatus
{
    Pending,        // 0 (auto-numbered)
    Paid,           // 1
    Shipped,        // 2
    Delivered,      // 3
    Cancelled,      // 4
}

OrderStatus status = OrderStatus.Paid;

// status = "shipped";                   // ❌ compile error — strings need not apply
// status = OrderStatus.Refunded;        // ❌ compile error — not a declared value

string message = status switch          // enums + switch are a natural pair
{
    OrderStatus.Pending   => "Awaiting payment",
    OrderStatus.Paid      => "Preparing shipment",
    OrderStatus.Shipped   => "On its way",
    OrderStatus.Delivered => "Enjoy!",
    OrderStatus.Cancelled => "Order cancelled",
    _ => "Unknown",
};
```

**Explanation:** Where JS code passes `"shipped"` strings and hopes nobody typos `"shiped"`, an enum makes the set of valid values a compile-time fact — typos don't compile, and your editor autocompletes the options. The switch expression pairs perfectly: the compiler warns when you forget a case.

### Use case 2: converting to/from strings and ints

```csharp
status.ToString();                        // "Paid"
(int)status;                              // 1
(OrderStatus)2;                           // OrderStatus.Shipped

Enum.Parse<OrderStatus>("Shipped");       // string → enum (throws on bad input)
Enum.TryParse<OrderStatus>("Nope", out var s);   // false — the safe version
```

**Explanation:** The string/int conversions matter at the program's edges — JSON payloads, database columns, query strings all arrive as text or numbers and need parsing into the enum. Inside the program, keep things typed as the enum. (Same try-pattern again — third time now: `int.TryParse`, `TryGetValue`, `Enum.TryParse`.)

---

## 16. `null` and the Question Marks: `?`, `?.`, `??`

### Definition

`null` means "no value here." In modern C# the compiler tracks nullability: `string` means "never null," `string?` means "might be null — check before use." `?.` (null-conditional) accesses a member only if the target isn't null; `??` supplies a fallback; `!` (null-forgiving) tells the compiler "trust me, it's not null."

### Use case 1: nullable annotations and the compiler's nagging

```csharp
string name = "Ada";          // contract: never null
string? middle = null;        // contract: might be null — the ? is part of the type

name.Length;                  // fine — compiler knows it's not null
// middle.Length;             // ⚠️ compiler warning: possible null dereference

if (middle != null)
{
    middle.Length;            // fine now — the compiler SAW your check (flow analysis)
}

int len = middle?.Length ?? 0;   // ?. → null if middle is null; ?? → then use 0
```

**Explanation:** This is C#'s answer to the billion-dollar `NullReferenceException` problem: the type states whether null is possible, and the compiler warns wherever you use a maybe-null value unchecked. It even understands your `if` checks. JS's optional chaining `?.` and nullish coalescing `??` carried over with identical meaning, so these read naturally.

### Use case 2: the patterns you'll actually write

```csharp
// Guard clause at the top of a method:
void Process(Order? order)
{
    if (order is null) return;               // `is null` — idiomatic null test
    Console.WriteLine(order.Total);          // safe below the guard
}

// Chained navigation that won't blow up:
string? city = customer?.Address?.City;      // null if ANY link is null

// Fallback values:
string display = nickname ?? "anonymous";

// The escape hatch — use sparingly:
string input = Console.ReadLine()!;          // ! = "I promise it's not null"
```

**Explanation:** The guard-and-return shape keeps null handling at the edges so the body stays clean. The `!` operator silences the warning without checking anything — it's appropriate when *you* know something the compiler can't (a console app's `ReadLine` won't be null interactively), but every `!` is a place a `NullReferenceException` can still happen. Full treatment in Part 19, Topic 120.

---

## 17. Exceptions: When Things Go Wrong

### Definition

An **exception** is a runtime error object that **throws** — abandoning normal execution and unwinding up the call stack until a **`try`/`catch`** handles it (or the program crashes with a stack trace). `finally` runs cleanup either way. You throw your own with `throw new SomeException("message")`.

### Use case 1: try / catch / finally

```csharp
try
{
    Console.Write("Number please: ");
    int n = int.Parse(Console.ReadLine()!);     // throws FormatException on "abc"
    Console.WriteLine(100 / n);                 // throws DivideByZeroException on 0
}
catch (FormatException)
{
    Console.WriteLine("That wasn't a number.");
}
catch (DivideByZeroException)
{
    Console.WriteLine("Can't divide by zero.");
}
catch (Exception ex)                             // catch-all — last resort, most general LAST
{
    Console.WriteLine($"Unexpected: {ex.Message}");
}
finally
{
    Console.WriteLine("Runs no matter what.");   // cleanup: close files, etc.
}
```

**Explanation:** Same machinery as JS's try/catch with one upgrade: catch blocks filter **by exception type**, checked top to bottom, so expected failures get specific handling and surprises fall through to the general handler. The exception object carries `.Message` and `.StackTrace` — the file/line breadcrumb trail that makes .NET errors very debuggable.

### Use case 2: throwing your own, and when not to catch

```csharp
public void Withdraw(decimal amount)
{
    if (amount <= 0)
        throw new ArgumentOutOfRangeException(nameof(amount), "Must be positive.");
    if (amount > Balance)
        throw new InvalidOperationException("Insufficient funds.");
    Balance -= amount;
}

// Caller chooses what to do:
try { acct.Withdraw(1_000_000m); }
catch (InvalidOperationException ex) { Console.WriteLine(ex.Message); }
```

**Explanation:** Throwing is how a method refuses bad input or impossible states — the standard types (`ArgumentException` family for bad parameters, `InvalidOperationException` for "not now") cover most needs before you ever write a custom one. Two habits worth forming from day one: don't catch exceptions you can't actually do something about (let them surface — a hidden error is worse than a loud one), and never use exceptions for normal flow — that's what `TryParse`-style patterns are for. Full story in Part 19, Topic 119.

---

## 18. Organizing Code: Files, Namespaces & Access

### Definition

Real projects spread classes across files — by convention **one public class per file, file named after the class**. **Namespaces** group related types under a dotted name (usually mirroring the folder path); `using` imports them elsewhere. Access modifiers scale up: `public` (everyone), `internal` (this project only — the default for classes), `private` (this class only — the default for members).

### Use case 1: a small multi-file project

```text
HelloApp/
├── HelloApp.csproj
├── Program.cs              ← entry point (top-level statements)
├── Models/
│   └── Order.cs            ← namespace HelloApp.Models
└── Services/
    └── OrderService.cs     ← namespace HelloApp.Services
```

```csharp
// Models/Order.cs
namespace HelloApp.Models;               // file-scoped namespace — applies to whole file

public class Order
{
    public int Id { get; set; }
    public decimal Total { get; set; }
}

// Program.cs
using HelloApp.Models;                   // now `Order` resolves

var order = new Order { Id = 1, Total = 99.95m };
```

**Explanation:** Unlike JS there are **no file imports** — every `.cs` file in the project compiles together, and `using` only shortens names (no `../models/order` paths to maintain). The `namespace X;` line with a semicolon (file-scoped, modern) replaces wrapping the whole file in braces. Convention: namespace = project name + folder path, so a type's full name tells you where it lives.

### Use case 2: choosing visibility

```csharp
public class OrderService          // public: usable from other projects too
{
    private readonly List<Order> _orders = [];   // private: implementation detail
                                                 // (convention: _camelCase for private fields)

    public void Place(Order order)               // public: the API of this class
    {
        Validate(order);
        _orders.Add(order);
    }

    private void Validate(Order order)           // private: helper, hidden from callers
    {
        if (order.Total < 0) throw new ArgumentException("Negative total.");
    }
}
```

**Explanation:** Default to the *most restrictive* modifier that works: members start `private` and get promoted to `public` only when something outside genuinely needs them. This isn't bureaucracy — every `public` member is a promise you have to keep when refactoring, while `private` ones you can rewrite freely. `readonly` on a field means it's assigned once (at declaration or in the constructor) and never reassigned.

---

## 19. The `dotnet` CLI & NuGet: Your Daily Tools

### Definition

The `dotnet` CLI drives the whole workflow: `new` (scaffold), `run` (compile + execute), `build` (compile only), `watch` (rerun on save), `test`, `add package` (install a library), `publish` (production output). **NuGet** is .NET's package registry — the npm of this world — and installed packages are recorded in the `.csproj`.

### Use case 1: the commands you'll use this week

```bash
dotnet new list                       # see available templates
dotnet new console -n MyApp           # console app (also: webapi, classlib, xunit)
cd MyApp

dotnet run                            # compile + run
dotnet watch                          # rerun automatically on every save — great while learning
dotnet build                          # just compile — fast way to check for errors

dotnet add package Newtonsoft.Json    # install a NuGet package
dotnet new gitignore                  # proper .gitignore (bin/ and obj/ are build output — never commit)
```

**Explanation:** The Node mapping is one-to-one: `dotnet new` ≈ `npm init` + scaffolding, `dotnet add package` ≈ `npm install <pkg>`, `dotnet watch` ≈ `nodemon`, the auto-generated `bin/` + `obj/` folders ≈ build artifacts (like `dist/`; `node_modules` has no equivalent — packages live in a shared global cache). Restore happens automatically on build; you almost never run it by hand.

### Use case 2: what installing a package actually does

```xml
<!-- After `dotnet add package Newtonsoft.Json` the .csproj gains: -->
<ItemGroup>
  <PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
</ItemGroup>
```

```csharp
using Newtonsoft.Json;                    // and now its namespaces are available

var json = JsonConvert.SerializeObject(new { Name = "Ada", Year = 1815 });
Console.WriteLine(json);                  // {"Name":"Ada","Year":1815}

// (Note: modern .NET has System.Text.Json BUILT IN — no package needed:
//  JsonSerializer.Serialize(...) — the BCL covers a lot before you reach for NuGet.)
```

**Explanation:** A package reference is one line in the project file — versioned, committed to git, restored on any machine with `dotnet build`. A difference from npm culture worth noticing: the built-in BCL is enormous (JSON, HTTP, file I/O, dates, crypto all included), so .NET projects typically have a handful of dependencies, not hundreds.

---

## 20. Putting It Together — and Where to Go Next

### Definition

Everything above combines into the basic shape of any C# program: typed data modeled as classes/enums, logic in methods, collections holding the data, control flow and exceptions steering execution, all organized in namespaces and driven by the `dotnet` CLI.

### Use case 1: a capstone mini-program (every topic in ~40 lines)

```csharp
// Program.cs — a tiny task tracker. dotnet run and play with it.
var tasks = new List<TaskItem>();                            // T11: List
int nextId = 1;

while (true)                                                  // T9: loop
{
    Console.Write("\ncommand (add/done/list/quit): ");        // T5: console I/O
    string? cmd = Console.ReadLine()?.Trim().ToLower();       // T6: strings, T16: ?.

    if (cmd == "quit") break;

    switch (cmd)                                              // T8: switch
    {
        case "add":
            Console.Write("title: ");
            string title = Console.ReadLine() ?? "";          // T16: ??
            tasks.Add(new TaskItem(nextId++, title));         // T13: new + constructor
            break;

        case "done":
            Console.Write("id: ");
            if (int.TryParse(Console.ReadLine(), out int id)) // T5: TryParse
            {
                var t = tasks.Find(x => x.Id == id);          // lambda — preview of Part 19
                if (t is null) Console.WriteLine("not found");
                else t.Complete();                            // T13: method call
            }
            break;

        case "list":
            foreach (var t in tasks)                          // T9: foreach
                Console.WriteLine(t.Describe());
            break;

        default:
            Console.WriteLine("unknown command");
            break;
    }
}

public class TaskItem                                         // T13: class
{
    public int Id { get; }                                    // get-only: set in ctor, immutable
    public string Title { get; }
    public TaskStatus Status { get; private set; } = TaskStatus.Open;

    public TaskItem(int id, string title)
    {
        if (string.IsNullOrWhiteSpace(title))
            throw new ArgumentException("Title required.");   // T17: throw
        Id = id;
        Title = title;
    }

    public void Complete() => Status = TaskStatus.Done;
    public string Describe() => $"[{(Status == TaskStatus.Done ? "x" : " ")}] {Id}: {Title}";
}

public enum TaskStatus { Open, Done }                         // T15: enum
```

**Explanation:** Type this in (don't paste), run it, then break it on purpose: remove a `break` from the switch, read a missing dictionary key, pass `null` somewhere — and read each compiler error or exception carefully. Recognizing the errors is half the skill. The `x => x.Id == id` lambda is your bridge to the next file: it's a function-as-value, exactly like a JS arrow function.

### Use case 2: the road from here

```text
You are here ──► Part 19: C# Fundamentals      structs vs classes, LINQ (the big one),
                                               interfaces & inheritance, generics in depth
             ──► Part 21: .NET Fundamentals    async/await, dependency injection,
                                               building real web APIs with ASP.NET Core
             ──► Parts 20/22/23                advanced language, advanced platform,
                                               and the ecosystem (EF Core, xUnit, Serilog)
```

**Explanation:** This file gave you the vocabulary; Part 19 starts the real conversation — it revisits several topics from here (properties, null, exceptions, collections) at the depth interviews expect, and introduces the features that make C# feel powerful rather than just strict: LINQ, generics, pattern matching. If anything in Part 19 feels too fast, the corresponding basic topic here is the prerequisite to re-read.
