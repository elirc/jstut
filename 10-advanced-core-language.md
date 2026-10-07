# Part 10 — Advanced Core Language

Companion to [Part 1](01-core-language.md). These are the language features that separate "writes JS" from "knows JS" — all common in real codebases and interviews.

---

## 66. Map, Set & Weak Collections

### Definition

**`Map`** is a real key–value collection: any value (including objects) as keys, guaranteed insertion order, a `size` property, and no prototype pollution. **`Set`** stores unique values. **`WeakMap`/`WeakSet`** hold object keys *weakly* — they don't prevent garbage collection — making them the right tool for attaching metadata to objects you don't own.

### Use case 1: when a Map beats a plain object

```js
// Objects coerce keys to strings — Map doesn't:
const el1 = document.querySelector("#a"), el2 = document.querySelector("#b");
const clickCounts = new Map();
clickCounts.set(el1, 5);
clickCounts.set(el2, 2);          // object keys, no stringification
clickCounts.get(el1);             // 5

// Frequency counting — the interview staple:
const counts = new Map();
for (const word of words) {
  counts.set(word, (counts.get(word) ?? 0) + 1);
}
const top = [...counts.entries()].sort((a, b) => b[1] - a[1])[0];
```

**Explanation:** Plain objects make poor maps: keys become strings (`obj[el1]` is `obj["[object HTMLElement]"]` — all elements collide!), inherited keys like `constructor` leak in, and you need `Object.keys().length` for size. Rule of thumb: object = fixed shape you know at write time (a record); `Map` = dynamic keys determined at runtime (a dictionary). Maps are iterable directly, so spread and `for...of` work (Topic 19).

### Use case 2: Set for membership and dedup logic

```js
const seen = new Set();
const unique = items.filter(item => {
  if (seen.has(item.id)) return false;   // O(1) lookup — array.includes is O(n)
  seen.add(item.id);
  return true;
});

// Set operations (ES2025 adds these natively):
const a = new Set([1, 2, 3]), b = new Set([2, 3, 4]);
const intersection = [...a].filter(x => b.has(x));    // [2, 3]
const difference   = [...a].filter(x => !b.has(x));   // [1]
```

**Explanation:** The performance point matters in interviews and in production: `array.includes` inside a loop is O(n²) overall; a `Set` makes each check O(1). "Dedupe by a property" (objects can't go straight into a Set — they're compared by reference) is the everyday variant shown here.

### Use case 3: WeakMap — metadata without memory leaks

```js
const metadata = new WeakMap();

function track(domNode, info) {
  metadata.set(domNode, info);     // does NOT keep the node alive
}
// When the node is removed from the DOM and dropped elsewhere,
// the GC can collect it — and its WeakMap entry vanishes with it.

// Classic use: private data per instance, caches keyed by objects:
const cache = new WeakMap();
function expensiveAnalysis(obj) {
  if (!cache.has(obj)) cache.set(obj, doExpensiveWork(obj));
  return cache.get(obj);
}
```

**Explanation:** A normal `Map` keyed by objects *pins them in memory forever* — a leak if objects come and go (DOM nodes, request objects). `WeakMap` entries disappear when their key is garbage-collected. The trade-off: weak collections aren't iterable (their contents are nondeterministic by design). "When would you use a WeakMap?" is a standard senior-level interview question; this caching pattern is the answer.

---

## 67. Regular Expressions

### Definition

Regular expressions (`/pattern/flags`) match text patterns. Core API: `regex.test(str)` (boolean), `str.match(regex)` / `str.matchAll(regex)` (extract), `str.replace(regex, replacement)` (transform). Key flags: `g` (all matches), `i` (case-insensitive), `m` (multiline `^$`). You don't need regex golf — you need the 20% used daily: character classes, quantifiers, groups, and anchors.

### Use case 1: validation and extraction with named groups

```js
const dateRe = /^(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})$/;

dateRe.test("2026-06-11");                       // true
const { groups } = "2026-06-11".match(dateRe);
groups.year;                                     // "2026"

// Extracting all matches:
const text = "Contact ada@example.com or grace@test.org";
const emails = [...text.matchAll(/[\w.+-]+@[\w-]+\.[\w.]+/g)].map(m => m[0]);
// ["ada@example.com", "grace@test.org"]
```

**Explanation:** Read the pattern: `^`/`$` anchor to the whole string (without them, `"x2026-06-11y"` would pass validation — a classic bug), `\d{4}` is exactly four digits, `(?<year>...)` is a *named* capture group — vastly more readable than numeric `match[1]`. `matchAll` (with the `g` flag) is the modern way to get every match with groups intact.

### Use case 2: replace with groups and functions

```js
// Reformat with group references:
"2026-06-11".replace(/(\d{4})-(\d{2})-(\d{2})/, "$3/$2/$1");   // "11/06/2026"

// Replacement FUNCTION — full logic per match:
const masked = "Card: 4111111111111111".replace(
  /\d{12}(\d{4})/,
  (match, last4) => "*".repeat(12) + last4
);  // "Card: ************1111"

// Escaping user input that goes INTO a regex (injection-adjacent bug):
const escapeRe = (s) => s.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
const safe = new RegExp(escapeRe(userSearchTerm), "i");
```

**Explanation:** `$1`-style backreferences handle reformatting; a replacement *function* handles anything conditional — masking, casing, lookups. The escape helper matters: building a `RegExp` from raw user input lets `.` or `(` break or subvert your pattern (and crafted input can cause catastrophic backtracking — "ReDoS"). Also note `g`-flagged regexes are *stateful* with `.test()` (they remember `lastIndex`) — a notorious gotcha when reusing one regex object in a loop.

---

## 68. Numbers, Floating Point & BigInt

### Definition

All JS numbers are IEEE-754 double-precision floats: integers are exact only up to `Number.MAX_SAFE_INTEGER` (2⁵³−1), and decimal fractions like 0.1 have no exact binary representation. **`BigInt`** (`123n`) provides arbitrary-precision integers. Knowing where floats break — money, IDs, equality — is required mid-level knowledge.

### Use case 1: the 0.1 + 0.2 problem and money

```js
0.1 + 0.2 === 0.3                 // false — it's 0.30000000000000004
0.1 + 0.2 - 0.3 < Number.EPSILON  // true — epsilon comparison for floats

// ✅ money: integer cents, format on display
const priceCents = 1999;
const qty = 3;
const totalCents = priceCents * qty;                       // exact: 5997
(totalCents / 100).toLocaleString("en-US",
  { style: "currency", currency: "USD" });                  // "$59.97"

// ❌ float money compounds errors:
4.35 * 100                         // 434.99999999999994 — dollars→cents in floats
```

**Explanation:** "Why is 0.1 + 0.2 !== 0.3?" is a top-five interview question; the answer is binary fractions, not a JS bug (Python and Java do the same). Practical rules: never compare floats with `===` (use an epsilon), and never *store or compute* money in floats — use integer minor units (cents) or a decimal library, mirroring SQL's `NUMERIC` rule (Topic 57).

### Use case 2: safe integers and BigInt

```js
Number.MAX_SAFE_INTEGER            // 9007199254740991
9007199254740993 === 9007199254740992   // true (!) — precision exhausted

// Why your 64-bit database ID got corrupted in JS:
JSON.parse('{"id": 9007199254740993}').id   // 9007199254740992 — silently wrong!
// fix: have the API send large IDs as STRINGS

const big = 9007199254740993n;     // BigInt: exact
big + 1n;                          // 9007199254740994n
// big + 1;                        // ❌ TypeError — no mixing with Number
Number.isSafeInteger(2 ** 53);     // false

parseInt("08", 10);                // always pass the radix
(1234.5678).toFixed(2);            // "1234.57" — returns a STRING (display only)
```

**Explanation:** Above 2⁵³−1, integers silently lose precision — the real-world casualty is 64-bit IDs (Twitter/Snowflake IDs, database BIGINTs) mangled by `JSON.parse`. The standard fix is string IDs over the wire. `BigInt` handles big-integer *math* but doesn't mix with `Number` and isn't JSON-serializable. Also remember `toFixed` returns a string — formatting, not arithmetic.

---

## 69. Property Descriptors, Getters/Setters & `Object.freeze`

### Definition

Every property has hidden attributes — **writable**, **enumerable**, **configurable** — plus either a value or a **getter/setter** pair. `Object.defineProperty` sets them; `Object.freeze` locks an object (shallowly) against any change. This machinery is how libraries make computed properties, read-only APIs, and reactive objects (Vue 2 was built on it).

### Use case 1: getters/setters — computed and validated properties

```js
const user = {
  first: "Ada",
  last: "Lovelace",
  get fullName() {                       // computed on read — no () to call
    return `${this.first} ${this.last}`;
  },
  set fullName(value) {                  // intercepts assignment
    [this.first, this.last] = value.split(" ");
  },
};

user.fullName;                  // "Ada Lovelace" — looks like a plain property
user.fullName = "Grace Hopper"; // runs the setter
user.first;                     // "Grace"
```

**Explanation:** Accessors make derived data look like data (callers don't know or care it's computed) and let assignment run validation or side effects. They work identically in classes (Topic 17's `get balance()`). Don't put expensive work in a getter — callers reasonably assume property reads are cheap.

### Use case 2: freezing and real immutability

```js
const config = Object.freeze({
  apiUrl: "https://api.example.com",
  flags: { darkMode: true },
});

config.apiUrl = "evil";          // silently ignored (TypeError in strict mode)
config.flags.darkMode = false;   // ⚠️ WORKS — freeze is SHALLOW

Object.isFrozen(config);         // true

// Hiding a property from iteration/JSON:
Object.defineProperty(user, "internalId", {
  value: "abc-123",
  enumerable: false,             // invisible to Object.keys, spread, JSON.stringify
});
JSON.stringify(user);            // no internalId
```

**Explanation:** `Object.freeze` is the runtime complement to TS's `readonly` (which is compile-time only) — good for module-level constants and catching accidental mutation in tests. But it's shallow: nested objects stay mutable unless you freeze recursively. `enumerable: false` explains things you've already seen — it's why class methods don't show up in `Object.keys` of an instance, and how libraries hide internal fields.

---

## 70. Proxy & Reflect

### Definition

A **Proxy** wraps an object and intercepts fundamental operations — property reads (`get`), writes (`set`), `has` (`in`), deletion — via handler "traps". **Reflect** provides the default behaviors as callable functions (`Reflect.get`, `Reflect.set`) so traps can do their extra work and then delegate. This is the mechanism behind Vue 3 reactivity, MobX, and many ORM/mocking libraries — interviewers ask about it to test depth.

### Use case 1: validation and change tracking

```js
function tracked(target, onChange) {
  return new Proxy(target, {
    set(obj, prop, value) {
      const old = obj[prop];
      const ok = Reflect.set(obj, prop, value);    // default behavior
      if (ok && old !== value) onChange(prop, old, value);
      return ok;
    },
  });
}

const state = tracked({ count: 0 }, (prop, oldV, newV) =>
  console.log(`${prop}: ${oldV} → ${newV}`)
);
state.count = 5;        // logs "count: 0 → 5"
state.count = 5;        // no log — unchanged
```

**Explanation:** The proxy is a transparent middleman: code using `state` writes normal property assignments, and the trap observes every one. Replace `console.log` with "re-render the UI" and you have the core of Vue 3's reactivity system — `reactive(obj)` returns exactly this kind of proxy. `Reflect.set` performs the real assignment so the trap only adds behavior, never reimplements it.

### Use case 2: useful defaults and guarded access

```js
// Default values for missing keys:
const counts = new Proxy({}, {
  get: (obj, prop) => (prop in obj ? obj[prop] : 0),
});
counts.apples++;                 // works! reads 0, writes 1 — no init needed

// Fail LOUDLY on typos instead of returning undefined:
function strict(obj) {
  return new Proxy(obj, {
    get(target, prop) {
      if (!(prop in target)) throw new Error(`No such property: ${String(prop)}`);
      return Reflect.get(target, prop);
    },
  });
}
const cfg = strict({ apiUrl: "..." });
cfg.apiUrI;                      // 💥 throws immediately — typo caught at the source
```

**Explanation:** JS's "missing property → `undefined`" (Topic 11) is forgiving until an `undefined` propagates three modules away from the typo that caused it. A strict proxy turns that silent failure into an immediate, located error — a handy pattern for config objects and test fixtures. Know the limits: proxies add per-access overhead (don't wrap hot-path objects) and some built-ins with internal slots (like `Map`) need extra care to proxy.

---

**Next:** [Part 11 — Advanced Functions & Scope](11-advanced-functions-and-scope.md) · **Back to:** [Table of Contents](README.md)
