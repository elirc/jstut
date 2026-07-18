# Part 3 — Data Structures

---

## 11. Objects

### Definition

Objects are JavaScript's fundamental data structure: collections of key–value pairs (properties), where keys are strings or symbols and values can be anything, including functions (then called methods). Almost everything in JS is an object or behaves like one. Object **literals** (`{ }`) create them directly without classes.

### Use case 1: literals, access, and dynamic keys

```js
const user = {
  name: "Ada",
  "favorite-language": "JS",     // keys with special chars need quotes
  address: { city: "London" },   // nesting
};

user.name                        // "Ada"          — dot access
user["favorite-language"]        // "JS"           — bracket access (required here)

const field = "name";
user[field]                      // "Ada"          — bracket access with a VARIABLE

const key = "score_" + 2026;
const stats = { [key]: 99 };     // computed property name
stats.score_2026                 // 99
```

**Explanation:** Dot access is for keys you know at write-time; bracket access is for dynamic keys (user input, loop variables, config-driven lookups). Computed property names (`[expr]: value`) let you build keys inside a literal.

### Use case 2: shorthand, methods, and iteration

```js
const name = "Grace";
const role = "admin";
const account = {
  name,                          // shorthand for name: name
  role,
  describe() {                   // method shorthand
    return `${this.name} (${this.role})`;
  },
};

// Iterating an object:
Object.keys(account)    // ["name", "role", "describe"]
Object.values(account)  // ["Grace", "admin", ƒ]
Object.entries(account) // [["name","Grace"], ["role","admin"], ...]

for (const [key, value] of Object.entries(account)) {
  console.log(key, "=", value);
}
```

**Explanation:** Property shorthand (`{ name }`) is everywhere in modern code — especially in return values and function arguments. `Object.entries` + `for...of` with destructuring is the cleanest way to loop over an object's pairs.

### Use case 3: checking and safely reading properties

```js
const config = { retries: 0, debug: undefined };

"retries" in config              // true
config.hasOwnProperty("debug")   // true  — exists, value is undefined
config.timeout                   // undefined — does NOT exist; same result!

// So distinguish "missing" from "set to undefined" with `in`:
"timeout" in config              // false

// Merging with defaults:
const defaults = { retries: 3, timeout: 5000, debug: false };
const finalConfig = { ...defaults, ...config };
// { retries: 0, timeout: 5000, debug: undefined }  — later spread wins
```

**Explanation:** Reading a missing property returns `undefined` rather than throwing — convenient but ambiguous, since an *existing* property can also hold `undefined`. The defaults-merge pattern (`{...defaults, ...overrides}`) is the standard way to build configuration: later spreads overwrite earlier ones.

---

## 12. Arrays & Essential Array Methods (`map`, `filter`, `reduce`)

### Definition

Arrays are ordered lists (technically objects with numeric keys and a `length`). The modern way to work with them is **declarative iteration methods** — `map` (transform each element), `filter` (keep some), `reduce` (boil down to one value), plus `find`, `some`, `every`, `includes`, `sort`, `flat` — instead of manual `for` loops.

### Use case 1: the big three

```js
const products = [
  { name: "Laptop", price: 1200, inStock: true },
  { name: "Mouse", price: 25, inStock: true },
  { name: "Monitor", price: 300, inStock: false },
];

// map: same length, each element transformed
const names = products.map(p => p.name);
// ["Laptop", "Mouse", "Monitor"]

// filter: same elements, only those passing the test
const available = products.filter(p => p.inStock);
// [Laptop, Mouse]

// reduce: collapse to a single value (here: a sum)
const inventoryValue = products.reduce((sum, p) => sum + p.price, 0);
// 1525   (0 is the starting value for sum)
```

**Explanation:** Each method takes a callback and returns a **new array/value without mutating the original**. `reduce` is the most general: the first parameter (`sum`) is the "accumulator" carried between iterations, and the second argument (`0`) seeds it. Anything you can do with a loop, you can do with `reduce` — but prefer the specific method when one fits.

### Use case 2: chaining into pipelines

```js
const top = products
  .filter(p => p.inStock)
  .map(p => ({ ...p, price: p.price * 0.9 }))   // 10% sale, no mutation
  .sort((a, b) => b.price - a.price)            // descending by price
  .slice(0, 2);                                  // top 2
```

**Explanation:** Because each method returns an array, they chain into readable left-to-right pipelines: "in-stock items, discounted, most expensive first, top two." Two cautions: `sort` **mutates** the array it's called on (here that's fine — `map` already made a new one; otherwise use `toSorted`), and its callback must return a negative/zero/positive *number*, not a boolean.

### Use case 3: searching and testing

```js
const nums = [3, 7, 12, 18];

nums.find(n => n > 10)        // 12        — first match (or undefined)
nums.findIndex(n => n > 10)   // 2         — its index (or -1)
nums.some(n => n > 15)        // true      — does ANY pass?
nums.every(n => n > 0)        // true      — do ALL pass?
nums.includes(7)              // true      — simple membership

// reduce beyond sums — grouping:
const byStock = products.reduce((groups, p) => {
  const key = p.inStock ? "in" : "out";
  (groups[key] ??= []).push(p);     // ??= assigns only if null/undefined
  return groups;
}, {});
// { in: [Laptop, Mouse], out: [Monitor] }
```

**Explanation:** `find`/`some`/`every` express *intent* — a reader knows instantly you're searching, not transforming. The grouping example shows `reduce` building an object: a constant pattern in real code (grouping rows by category, indexing by id). `??=` initializes the bucket array on first use.

---

## 13. Destructuring

### Definition

Destructuring is syntax for **unpacking** values from arrays and properties from objects into distinct variables in one statement. It supports renaming, default values, nesting, and works in function parameters — where it's most valuable.

### Use case 1: object and array destructuring basics

```js
const response = { status: 200, data: { id: 7, name: "Ada" }, error: null };

const { status, data } = response;          // pick properties by name
const { name: userName } = response.data;   // rename: userName === "Ada"
const { retries = 3 } = response;           // default when property is undefined

const rgb = [255, 128, 0];
const [red, green] = rgb;                   // by position: red=255, green=128
const [, , blue] = rgb;                     // skip with commas: blue=0
const [first, ...rest] = rgb;               // first=255, rest=[128, 0]

let a = 1, b = 2;
[a, b] = [b, a];                            // swap without a temp variable
```

**Explanation:** Object destructuring matches by *name*, array destructuring by *position*. Renaming (`name: userName`) avoids collisions; defaults (`= 3`) kick in only for `undefined`. These four lines replace a dozen `const x = obj.x` statements.

### Use case 2: function parameters — named arguments

```js
// ❌ positional args: what do these mean at the call site?
// createUser("Ada", true, null, 3);

// ✅ an options object, destructured in the signature:
function createUser({ name, isAdmin = false, team = "default" }) {
  return { name, isAdmin, team };
}

createUser({ name: "Ada", isAdmin: true });
// call site is self-documenting; order doesn't matter; omitted fields get defaults
```

**Explanation:** Destructuring in the parameter list gives JavaScript de-facto **named arguments**. Any function with 3+ parameters, boolean flags, or optional values reads dramatically better this way — it's the dominant convention in modern APIs and React props.

### Use case 3: nested destructuring and loops

```js
const event = {
  type: "click",
  target: { id: "save-btn", dataset: { itemId: "42" } },
};

const { target: { dataset: { itemId } } } = event;   // itemId === "42"
// (don't go deeper than ~2 levels — it gets unreadable; split it up instead)

// Destructuring in loops:
const scores = { ada: 95, grace: 98 };
for (const [person, score] of Object.entries(scores)) {
  console.log(`${person}: ${score}`);
}

// In callbacks:
const users = [{ name: "Ada", age: 36 }, { name: "Grace", age: 45 }];
const names = users.map(({ name }) => name);   // ["Ada", "Grace"]
```

**Explanation:** Destructuring composes with everything: `for...of` over entries, callback parameters (`({ name }) =>`), even caught errors. The `map` example is idiomatic — pulling just the field you need right in the parameter list. Caution: destructuring a nested path throws if an intermediate is `null`/`undefined`; guard with defaults (`{ target = {} } = event`) when data may be incomplete.

---

## 14. Spread & Rest Operators

### Definition

The same `...` syntax plays two opposite roles. **Spread** *expands* an iterable or object into individual elements/properties (used in calls, array literals, object literals). **Rest** *collects* multiple items into an array/object (used in parameter lists and destructuring). Mnemonic: spread unpacks, rest packs.

### Use case 1: copying and combining without mutation

```js
const base = ["a", "b"];
const extended = [...base, "c"];          // ["a","b","c"] — base untouched
const merged = [...base, ...extended];    // concat without .concat()

const defaults = { theme: "dark", fontSize: 14 };
const userPrefs = { fontSize: 18 };
const settings = { ...defaults, ...userPrefs };
// { theme: "dark", fontSize: 18 } — later spread wins conflicts
```

**Explanation:** Spread builds *new* arrays/objects instead of mutating existing ones — the backbone of immutable-update style (Topic 5). The merge order rule (rightmost wins) makes layered config — defaults, then environment, then user overrides — a one-liner.

### Use case 2: spread in function calls & converting iterables

```js
const nums = [5, 3, 9, 1];
Math.max(...nums)            // 9 — spreads array into separate arguments

const unique = [...new Set([1, 2, 2, 3, 3])];  // [1, 2, 3] — dedupe idiom
const chars = [..."hello"];                     // ["h","e","l","l","o"]
const items = [...document.querySelectorAll("li")];  // NodeList → real array
```

**Explanation:** Spread works on any *iterable* (arrays, strings, Sets, Maps, NodeLists). The `[...new Set(arr)]` dedupe trick and the NodeList conversion are everyday idioms worth memorizing.

### Use case 3: rest — variadic functions and "everything else"

```js
function sum(...numbers) {                 // rest: packs all args into an array
  return numbers.reduce((t, n) => t + n, 0);
}
sum(1, 2, 3, 4);   // 10

// Rest in destructuring — separate one field from the rest:
const { password, ...safeUser } = { id: 1, name: "Ada", password: "hunter2" };
console.log(safeUser);   // { id: 1, name: "Ada" } — password omitted

// Forwarding arguments in a wrapper (see Topic 9):
const logged = (fn) => (...args) => {
  console.log("calling with", args);
  return fn(...args);                      // rest packs, spread unpacks
};
```

**Explanation:** Rest must be the *last* parameter and gives you a real array (unlike the legacy `arguments` object). The `{ password, ...safeUser }` pattern — destructure out the fields to *exclude*, keep the rest — is the standard way to omit properties, e.g. stripping secrets before sending data to a client. The wrapper shows both roles in one line: `...args` collects, `fn(...args)` re-expands.

---

## 15. JSON & Serialization

### Definition

**JSON** (JavaScript Object Notation) is a text format for data exchange — the lingua franca of web APIs. `JSON.stringify(value)` converts a JS value to a JSON string; `JSON.parse(text)` converts back. JSON looks like JS literals but is stricter: keys must be double-quoted strings; no functions, `undefined`, comments, or trailing commas.

### Use case 1: API payloads — the round trip

```js
const order = { id: 42, items: ["mouse", "keyboard"], total: 75.5 };

const body = JSON.stringify(order);
// '{"id":42,"items":["mouse","keyboard"],"total":75.5}'

// → typically sent with fetch (Topic 24):
// fetch("/api/orders", { method: "POST", headers: {"Content-Type": "application/json"}, body })

const received = JSON.parse(body);
received.items[0];   // "mouse" — a real JS object again
```

**Explanation:** HTTP transports text, not objects, so every API call serializes on the way out and parses on the way in. `JSON.parse` throws a `SyntaxError` on malformed input — always be ready to catch it when parsing data you don't control (Topic 20).

### Use case 2: what survives serialization (and what doesn't)

```js
const tricky = {
  fn: () => {},            // dropped
  missing: undefined,      // dropped
  date: new Date("2026-06-11"),   // becomes a STRING
  nan: NaN,                // becomes null
  set: new Set([1, 2]),    // becomes {} (!)
};

JSON.parse(JSON.stringify(tricky));
// { date: "2026-06-11T00:00:00.000Z", nan: null, set: {} }

// Round-tripped dates need reviving:
const revived = new Date(JSON.parse(JSON.stringify({ d: new Date() })).d);
```

**Explanation:** JSON has only six types: string, number, boolean, null, object, array. Everything else is dropped or mangled — the classic bug is a `Date` silently becoming a string after a round trip (e.g. through an API or `localStorage`). Know this table, and use `structuredClone` (Topic 5) when you want a *copy* rather than a *serialization*.

### Use case 3: pretty-printing, storage, and selective serialization

```js
// Pretty-print for logs/files — third arg is indentation:
console.log(JSON.stringify(order, null, 2));
// {
//   "id": 42,
//   "items": [...],
//   ...

// localStorage only stores strings — JSON makes it store objects:
localStorage.setItem("cart", JSON.stringify(order));
const cart = JSON.parse(localStorage.getItem("cart") ?? "null");

// Second arg (replacer) whitelists keys:
JSON.stringify(user, ["id", "name"]);     // omits password, tokens, etc.
```

**Explanation:** `stringify`'s extra parameters are underused: the third (indent) makes debug output readable, and the second (replacer — an array of allowed keys or a transform function) controls exactly what gets serialized. The `localStorage` pattern (stringify in, parse out, with a fallback for missing keys) is universal in frontend code.

---

**Next:** [Part 4 — OOP & Modern JavaScript](04-oop-and-modern-js.md)
