# Part 12 — Advanced Data Structures & Transformations

Companion to [Part 3](03-data-structures.md). The data-wrangling skills that fill real tickets: sorting correctly, reshaping collections, comparing and copying deeply, and surviving dates.

---

## 76. Sorting Deep Dive

### Definition

`array.sort(comparator)` sorts using a comparator returning negative/zero/positive numbers. The traps: the default (no comparator) sorts **as strings**, `sort` **mutates** in place (use `toSorted` for a copy), and human-friendly text ordering needs `localeCompare`. Multi-key sorting chains comparators.

### Use case 1: the traps and the fixes

```js
[10, 9, 80, 100].sort();                  // [10, 100, 80, 9] — STRING sort!
[10, 9, 80, 100].sort((a, b) => a - b);   // [9, 10, 80, 100] — numeric

const names = ["Émile", "adam", "Zoë", "Ben"];
names.sort();                              // capital-letters-first nonsense
names.sort((a, b) => a.localeCompare(b)); // ["adam", "Ben", "Émile", "Zoë"]

// "file10" vs "file9" — numeric-aware text sort:
files.sort((a, b) => a.localeCompare(b, undefined, { numeric: true }));

const sorted = items.toSorted(byPrice);    // ✅ copy — original untouched
// also: toReversed(), toSpliced(), with() — immutable variants (ES2023)
```

**Explanation:** Default sort converting numbers to strings is a rite-of-passage bug. `localeCompare` handles case, accents, and (with `numeric: true`) embedded numbers — anything user-facing should use it. The `toSorted` family matters in React (Topic 48): `state.sort()` mutates state in place, breaking change detection; `toSorted` returns the new reference React needs.

### Use case 2: multi-key sorting

```js
const employees = [
  { dept: "Eng", level: 3, name: "Ada" },
  { dept: "Eng", level: 5, name: "Grace" },
  { dept: "Design", level: 5, name: "Dieter" },
];

employees.toSorted((a, b) =>
  a.dept.localeCompare(b.dept)        // primary: dept A→Z
  || b.level - a.level                // tiebreak: level high→low
  || a.name.localeCompare(b.name)     // tiebreak: name A→Z
);
```

**Explanation:** Each comparator returns `0` for ties, and `||` (Topic 3) falls through to the next criterion — the idiomatic multi-key sort, no library needed. Direction is controlled by operand order: `a - b` ascending, `b - a` descending. JS's sort is guaranteed *stable* (equal elements keep their original order), which is why sorting twice by different keys also works — but the chained comparator says it in one pass.

---

## 77. Modern Array Methods & Reshaping

### Definition

Beyond the big three: `flatMap` (map + flatten one level), `flat` (un-nest), `at` (negative indexing), `findLast`/`findLastIndex`, `Array.from` (build arrays from anything), and `with` (immutable index replacement). These turn common multi-step manipulations into one expressive call.

### Use case 1: `flatMap` — one-to-many transforms

```js
const orders = [
  { id: 1, items: ["mouse", "pad"] },
  { id: 2, items: ["keyboard"] },
];

// All items across all orders:
orders.map(o => o.items);          // [["mouse","pad"], ["keyboard"]] — nested 😕
orders.flatMap(o => o.items);      // ["mouse", "pad", "keyboard"] ✅

// filter + map in one pass — return [] to drop, [x] to keep:
const parsed = lines.flatMap(line => {
  const n = Number(line);
  return Number.isNaN(n) ? [] : [n];
});

[1, [2, [3, [4]]]].flat(Infinity);  // [1, 2, 3, 4] — fully flatten
```

**Explanation:** `flatMap` is for "each input produces zero-or-more outputs" — expanding order line-items, tokenizing strings, or the filter-and-transform-in-one-pass trick (empty array = drop this element). It flattens exactly one level, which is almost always what you want; `flat(depth)` handles arbitrary nesting.

### Use case 2: `Array.from`, `at`, and immutable updates

```js
// Generate a range:
Array.from({ length: 5 }, (_, i) => i + 1);   // [1, 2, 3, 4, 5]

// Build a grid:
const grid = Array.from({ length: 3 }, () => Array(3).fill(0));
// ⚠️ NOT Array(3).fill([0,0,0]) — that's THREE REFERENCES TO ONE ARRAY (Topic 5)

const last = items.at(-1);          // last element — vs items[items.length - 1]

// Immutable replace-at-index (React-friendly):
const next = scores.with(2, 99);    // copy of scores with index 2 replaced
```

**Explanation:** `Array.from({ length }, mapper)` is the idiomatic range/sequence builder (e.g., generating pagination buttons or test data). The grid warning is a real bug: `fill` with an object fills every slot with the *same reference*, so writing to `grid[0][0]` changes every row. `at(-1)` finally gives JS clean negative indexing; `with` completes the immutable-update toolkit from Topic 76.

---

## 78. Object Transformation Patterns

### Definition

Real code constantly reshapes objects: object → entries → transform → object again. The toolkit is `Object.entries` / `Object.fromEntries` (Topic 11) plus `reduce`, and the named patterns — **groupBy**, **keyBy/indexBy**, **pick/omit**, **invert** — that interviewers and code reviews expect you to produce on demand.

### Use case 1: the entries round trip

```js
const prices = { mouse: 25, keyboard: 80, monitor: 300 };

// Transform VALUES (apply 10% discount):
const sale = Object.fromEntries(
  Object.entries(prices).map(([k, v]) => [k, v * 0.9])
);

// FILTER an object by its values:
const cheap = Object.fromEntries(
  Object.entries(prices).filter(([, v]) => v < 100)
);   // { mouse: 25, keyboard: 80 }

// Useful for cleaning API params:
const params = { q: "cable", page: 2, sort: undefined };
const clean = Object.fromEntries(
  Object.entries(params).filter(([, v]) => v !== undefined)
);
```

**Explanation:** Objects lack `map`/`filter`, but `entries` converts to an array of pairs, the full array toolkit applies, and `fromEntries` converts back. This three-step round trip is the universal object-transformation idiom — memorize it as a unit. The params-cleaning example is its most common production sighting (don't send `undefined`s to an API).

### Use case 2: groupBy and keyBy — the two essential reshapes

```js
const users = [
  { id: 7, name: "Ada",   team: "core" },
  { id: 9, name: "Grace", team: "infra" },
  { id: 12, name: "Alan", team: "core" },
];

// keyBy: array → lookup map (O(1) access by id):
const byId = Object.fromEntries(users.map(u => [u.id, u]));
byId[9].name;                       // "Grace" — no .find() scan

// groupBy: array → buckets (built-in since ES2024):
const byTeam = Object.groupBy(users, u => u.team);
// { core: [Ada, Alan], infra: [Grace] }

// pick / omit via destructuring (Topic 14):
const { id, ...withoutId } = users[0];
```

**Explanation:** **keyBy** turns repeated `array.find(x => x.id === id)` scans (O(n) each) into object lookups (O(1)) — the right move whenever you'll look items up more than once, e.g. joining two API responses client-side. **groupBy** is the rows→buckets reshape behind every "X per category" UI; `Object.groupBy` is now native (the `reduce` version from Topic 12 is its polyfill and still a common interview ask).

---

## 79. Deep Clone & Deep Equality

### Definition

JS has no `==` for structural equality and (until `structuredClone`) had no built-in deep copy — so "implement `deepEqual`" and "implement `deepClone`" are two of the most-asked interview exercises. Both are recursion (Topic 74) over object structure, and both have edge cases (cycles, types) that distinguish good answers.

### Use case 1: implement `deepEqual`

```js
function deepEqual(a, b) {
  if (a === b) return true;                          // identical or same primitive
  if (Number.isNaN(a) && Number.isNaN(b)) return true;   // NaN !== NaN edge case
  if (typeof a !== "object" || typeof b !== "object"
      || a === null || b === null) return false;
  if (Array.isArray(a) !== Array.isArray(b)) return false;

  const keysA = Object.keys(a), keysB = Object.keys(b);
  if (keysA.length !== keysB.length) return false;
  return keysA.every(k => k in b && deepEqual(a[k], b[k]));
}

deepEqual({ a: [1, { b: 2 }] }, { a: [1, { b: 2 }] });   // true
deepEqual({ a: 1 }, { a: 1, b: undefined });              // false — key counts differ
```

**Explanation:** The structure interviewers look for: fast-path `===` first, then disqualify non-objects/null, then compare key sets, then recurse per key. Edge cases worth naming aloud: `NaN`, arrays vs objects, `null` (its `typeof` is `"object"`, Topic 2), and — for a senior answer — circular references (track visited pairs in a `WeakMap`) and special types (`Date` via `getTime()`, `Map`/`Set` need their own branches). In production, use a library or compare `JSON.stringify` only when key order is guaranteed (it usually isn't).

### Use case 2: implement `deepClone` — and when not to

```js
function deepClone(value, seen = new WeakMap()) {
  if (typeof value !== "object" || value === null) return value;  // primitives as-is
  if (seen.has(value)) return seen.get(value);                    // handle CYCLES
  if (value instanceof Date) return new Date(value);

  const copy = Array.isArray(value) ? [] : {};
  seen.set(value, copy);
  for (const [k, v] of Object.entries(value)) {
    copy[k] = deepClone(v, seen);
  }
  return copy;
}

// In real code, prefer the built-in (handles Map/Set/Date/cycles):
const clone = structuredClone(original);
// …but it throws on functions and class instances lose their prototype.
```

**Explanation:** The `WeakMap` (Topic 66) maps original→copy so a structure that references itself doesn't recurse forever — *the* differentiating detail in interviews. Know the production hierarchy: shallow spread when one level suffices (Topic 5) → `structuredClone` for plain data → a hand-rolled or library clone only when you need functions/prototypes preserved. And question the need: in immutable-update style you clone only the changed path, never the whole tree.

---

## 80. Dates, Times & `Intl`

### Definition

JavaScript's `Date` is a single number — milliseconds since the Unix epoch (UTC) — wrapped in an API with infamous traps: zero-based months, local-vs-UTC parsing ambiguity, and silent mutation. The **`Intl`** APIs handle formatting (dates, numbers, relative time) correctly for any locale without a library. Date bugs are a perennial source of production incidents — this is "advanced" because getting it *right* is.

### Use case 1: the traps

```js
new Date(2026, 0, 15);              // Jan 15 — months are 0-BASED (0 = January!)
new Date("2026-06-11");             // parsed as UTC midnight…
new Date("2026-06-11T00:00");       // …but this is LOCAL midnight — different instant!

const d = new Date("2026-06-11T10:00:00Z");
d.getTime();                        // 1781172000000 — the one honest value
d.toISOString();                    // "2026-06-11T10:00:00.000Z" — for APIs/DBs

// Comparing dates: === compares references!
const a2 = new Date(0), b2 = new Date(0);
a2 === b2;                          // false
a2.getTime() === b2.getTime();      // true ✅

// Date math without mutation surprises:
const tomorrow = new Date(d);       // copy first — setDate MUTATES
tomorrow.setDate(tomorrow.getDate() + 1);   // handles month/year rollover correctly
```

**Explanation:** The rules that prevent incidents: store and transmit **UTC ISO strings** (or epoch ms), convert to local time only at display; compare via `getTime()`; copy before mutating; and remember the 0-based months whenever constructing dates numerically. The date-only vs date-time parsing difference (UTC vs local!) causes real "off by one day" bugs for users west of Greenwich. For heavy date logic use a library (`date-fns`, Luxon — or the upcoming `Temporal` standard), but these fundamentals still apply underneath.

### Use case 2: `Intl` — formatting without a library

```js
const d = new Date("2026-06-11T15:30:00Z");

new Intl.DateTimeFormat("en-US", { dateStyle: "medium", timeStyle: "short" })
  .format(d);                               // "Jun 11, 2026, 5:30 PM" for a viewer in UTC+2

new Intl.DateTimeFormat("de-DE", { dateStyle: "full" }).format(d);
// "Donnerstag, 11. Juni 2026" — locale handled for free

new Intl.NumberFormat("en-US", { style: "currency", currency: "EUR" })
  .format(1234.5);                          // "€1,234.50"

new Intl.RelativeTimeFormat("en", { numeric: "auto" })
  .format(-1, "day");                       // "yesterday"

new Intl.DateTimeFormat("en-GB", { timeZone: "Asia/Tokyo", timeStyle: "short" })
  .format(d);                               // "00:30" — render in any zone
```

**Explanation:** Hand-rolled formatting (`${d.getMonth()+1}/${d.getDate()}`) breaks the moment you have non-US users; `Intl` does locale-correct dates, currencies, plurals, and "2 hours ago" natively in every modern runtime. The `timeZone` option solves "show this in the *event's* timezone, not the viewer's." Performance note: constructing a formatter is expensive — create once, call `.format()` many times.

---

**Next:** [Part 13 — Advanced OOP & Modern JS](13-advanced-oop-and-modern-js.md) · **Back to:** [Table of Contents](README.md)
