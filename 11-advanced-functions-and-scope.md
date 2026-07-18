# Part 11 — Advanced Functions & Scope

Companion to [Part 2](02-functions-and-scope.md). Functional patterns and `this`-mechanics that appear constantly in interviews ("implement bind", "implement memoize", "debounce vs throttle") and in library source code.

---

## 71. `call`, `apply`, `bind` — and Implementing `bind`

### Definition

Every function has three methods for controlling `this` explicitly: `fn.call(thisArg, a, b)` invokes immediately with arguments listed; `fn.apply(thisArg, [a, b])` is the same with an array; `fn.bind(thisArg, ...presets)` returns a *new function* permanently bound (and optionally pre-filled). "Implement your own `bind`" is a canonical interview exercise because it tests closures, rest/spread, and `this` in one question.

### Use case 1: the three in practice

```js
function introduce(greeting, punctuation) {
  return `${greeting}, I'm ${this.name}${punctuation}`;
}
const ada = { name: "Ada" };

introduce.call(ada, "Hi", "!");          // "Hi, I'm Ada!"
introduce.apply(ada, ["Hi", "!"]);       // same — args as array

const greetAsAda = introduce.bind(ada, "Hello");   // bound + partially applied
greetAsAda("?");                          // "Hello, I'm Ada?"

// Borrowing methods — the classic real use:
Array.prototype.slice.call(arguments);    // array-like → array (pre-spread era)
Math.max.apply(null, [3, 7, 2]);          // pre-spread; today: Math.max(...nums)
```

**Explanation:** `call`/`apply` answer "run this function as if it were a method of that object." Modern code needs them less (spread replaced most `apply` uses), but they're everywhere in older code and library internals — and `bind` remains current for event handlers and callbacks (Topic 10). Note a bound function's `this` can never be re-bound — `bind` wins over later `call`.

### Use case 2: implementing `bind` (the interview classic)

```js
function myBind(fn, thisArg, ...preset) {
  return function (...later) {
    return fn.apply(thisArg, [...preset, ...later]);
  };
}

const bound = myBind(introduce, ada, "Hey");
bound("!!");          // "Hey, I'm Ada!!"
```

**Explanation:** Walk through what each piece tests: the returned function closes over `fn`, `thisArg`, and `preset` (closures, Topic 8); `...preset`/`...later` handle partial application (rest/spread, Topic 14); `apply` performs the explicit binding. A follow-up interviewers like: real `bind` also works with `new` (the bound `this` is ignored when constructing) — mentioning that edge shows senior-level depth without needing to implement it.

---

## 72. Currying & Partial Application

### Definition

**Currying** transforms `f(a, b, c)` into `f(a)(b)(c)` — a chain of single-argument functions, each returning the next. **Partial application** fixes *some* arguments now and takes the rest later (what `bind` and closures-as-factories do). Both create specialized functions from general ones, and both are common interview exercises and library idioms.

### Use case 1: specialization through partial application

```js
const fetchJson = (baseUrl) => (path) => async (params = {}) => {
  const qs = new URLSearchParams(params).toString();
  const res = await fetch(`${baseUrl}${path}${qs ? "?" + qs : ""}`);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
};

const api = fetchJson("https://api.example.com");   // fix layer 1
const getUsers = api("/users");                      // fix layer 2
await getUsers({ active: 1 });                       // supply the rest
await getUsers({ page: 2 });                         // reuse the specialization
```

**Explanation:** Each call peels off one configuration layer and returns a function remembering it (closures doing the storage). The payoff is at the call sites: `getUsers({ page: 2 })` instead of repeating base URL and path everywhere. This is Topic 8's factory pattern taken one level further — and the shape behind Redux middleware (`store => next => action => ...`), which interviewers expect you to be able to read.

### Use case 2: implement `curry` (interview staple)

```js
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) return fn(...args);     // enough args — run it
    return (...more) => curried(...args, ...more);        // else keep collecting
  };
}

const add3 = curry((a, b, c) => a + b + c);
add3(1)(2)(3);     // 6
add3(1, 2)(3);     // 6 — partial calls work too
add3(1)(2, 3);     // 6

// Practical payoff with array methods:
const prop = curry((key, obj) => obj[key]);
users.map(prop("name"));            // vs users.map(u => u["name"])
```

**Explanation:** `fn.length` is the declared parameter count; `curried` accumulates arguments across calls until there are enough, then executes. The recursion + closure combination is exactly what the question is probing. Practically, curried helpers put the *data last*, so partially-applied versions slot directly into `map`/`filter` — the design convention of FP libraries like Ramda and `fp-ts`.

---

## 73. Function Composition & Pure Functions

### Definition

A **pure function** always returns the same output for the same input and has no side effects (no mutation, I/O, or reliance on external mutable state). **Composition** builds pipelines from small pure functions: `pipe(f, g, h)(x)` = `h(g(f(x)))`. Pure cores with side effects pushed to the edges is the architecture behind testable code, Redux reducers, and React rendering.

### Use case 1: pure vs impure — and why tests care

```js
// ❌ impure: mutates input, depends on external state, has a side effect
let taxRate = 0.08;
function addTaxBad(order) {
  order.total = order.subtotal * (1 + taxRate);   // mutates caller's object!
  logToServer(order);                              // hidden I/O
  return order;
}

// ✅ pure: new object out, everything needed comes in
function addTax(order, rate) {
  return { ...order, total: order.subtotal * (1 + rate) };
}

// pure ⇒ trivially testable, no mocks, no setup:
expect(addTax({ subtotal: 100 }, 0.08)).toEqual({ subtotal: 100, total: 108 });
```

**Explanation:** The impure version can't be tested without mocking the logger and controlling `taxRate`, and its mutation can break distant code holding the same reference (Topic 5). The pure version is a fact you can verify in one line. Real apps need side effects — the discipline is *segregation*: pure logic in plain functions, effects (fetch, DB, DOM) in a thin outer layer. This is also why React requires components and reducers to be pure.

### Use case 2: pipe — composing transformations

```js
const pipe = (...fns) => (input) => fns.reduce((acc, fn) => fn(acc), input);

const normalize  = (s) => s.trim().toLowerCase();
const splitWords = (s) => s.split(/\s+/);
const dropStop   = (ws) => ws.filter(w => !["the", "a", "of"].includes(w));
const count      = (ws) => ws.length;

const significantWords = pipe(normalize, splitWords, dropStop, count);
significantWords("  The Art of Computer Programming  ");   // 3
```

**Explanation:** `pipe` itself is three lines of `reduce` (Topic 12) — worth being able to write cold. The win is that each step is independently testable and reusable, and the pipeline reads top-to-bottom like a description of the transformation. When you see a 40-line function doing five things to one value, this is the refactor. (Method chaining on arrays, Topic 12, is the same idea with a fixed vocabulary.)

---

## 74. Recursion & Memoization

### Definition

**Recursion** — a function calling itself on smaller input until a base case — is the natural fit for nested/tree-shaped data (file systems, org charts, DOM, JSON). **Memoization** caches a function's results by argument, trading memory for speed — only valid for *pure* functions. Both are core interview material.

### Use case 1: recursion over tree data (the realistic kind)

```js
const fileTree = {
  name: "src", type: "dir",
  children: [
    { name: "index.ts", type: "file", size: 1200 },
    { name: "utils", type: "dir", children: [
      { name: "math.ts", type: "file", size: 800 },
    ]},
  ],
};

function totalSize(node) {
  if (node.type === "file") return node.size;                       // base case
  return node.children.reduce((sum, c) => sum + totalSize(c), 0);   // recurse
}
totalSize(fileTree);   // 2000

function findNode(node, name) {
  if (node.name === name) return node;
  for (const child of node.children ?? []) {
    const hit = findNode(child, name);
    if (hit) return hit;                 // propagate the find up the stack
  }
  return null;
}
```

**Explanation:** Trees have unknown depth, so loops can't traverse them without an explicit stack — recursion *is* the stack. Every recursive function needs (1) a base case that doesn't recurse and (2) progress toward it; missing either gives `RangeError: Maximum call stack size exceeded`. For very deep/huge structures, convert to an iterative version with an explicit array-as-stack — a standard follow-up question.

### Use case 2: implement `memoize`

```js
function memoize(fn) {
  const cache = new Map();
  return (...args) => {
    const key = JSON.stringify(args);          // fine for primitives/simple args
    if (!cache.has(key)) cache.set(key, fn(...args));
    return cache.get(key);
  };
}

// Fibonacci: the canonical demo — exponential → linear:
const fib = memoize((n) => (n <= 1 ? n : fib(n - 1) + fib(n - 2)));
fib(40);    // instant; unmemoized naive version takes ~1s of redundant work
```

**Explanation:** A closure-held `Map` keyed by arguments — Topics 8 and 66 combined. Note `fib` must call the *memoized* name for intermediate results to hit the cache. Discussion points interviewers want: only memoize pure functions (cached side effects don't re-run); `JSON.stringify` keys break on object-argument order and non-serializable values (a `WeakMap` keyed on the object is the fix for single-object args); unbounded caches leak — production versions add LRU eviction. React's `useMemo` (Topic 55) is this concept with a one-render cache.

---

## 75. Throttle, Debounce & Scheduling Patterns

### Definition

Both limit how often an expensive function runs in response to rapid events, but differently: **debounce** waits for a *pause* — fires once after events stop (search input, autosave); **throttle** fires at most once per *interval* during continuous activity (scroll position, mousemove, resize). Knowing which to use when — and being able to implement both — is a classic frontend interview pair.

### Use case 1: throttle (compare Topic 8's debounce)

```js
function throttle(fn, intervalMs) {
  let last = 0;
  let trailing;
  return (...args) => {
    const now = Date.now();
    if (now - last >= intervalMs) {
      last = now;
      fn(...args);                              // leading call: fire immediately
    } else {
      clearTimeout(trailing);                   // trailing call: don't lose the
      trailing = setTimeout(() => {             // final event of a burst
        last = Date.now();
        fn(...args);
      }, intervalMs - (now - last));
    }
  };
}

window.addEventListener("scroll", throttle(() => {
  updateProgressBar(window.scrollY);            // runs ~every 100ms while scrolling
}, 100));
```

**Explanation:** During a continuous scroll, debounce would fire only *after scrolling stops* — useless for a progress bar that should track movement. Throttle guarantees regular updates during activity. The trailing-call handling ensures the *final* position isn't dropped when the burst ends mid-interval. Decision rule: "react to the *result* of a burst" → debounce; "keep up *during* a burst" → throttle.

### Use case 2: `requestAnimationFrame` for visual work

```js
let scheduled = false;
window.addEventListener("scroll", () => {
  if (scheduled) return;                  // coalesce: one update per frame
  scheduled = true;
  requestAnimationFrame(() => {
    updateParallax(window.scrollY);       // runs right before the browser paints
    scheduled = false;
  });
});
```

**Explanation:** For DOM updates, time-based throttling has a flaw: 100ms ≈ 10fps — visibly janky. `requestAnimationFrame` schedules work to run exactly once before the next paint (~60fps, automatically paused in background tabs), which is the correct cadence for anything visual. The `scheduled` flag coalesces a burst of events into one frame's worth of work — the same batching idea as Topic 21's microtask pattern, applied to rendering. Rule: timers for *logic* rate-limiting, rAF for *visual* rate-limiting.

---

**Next:** [Part 12 — Advanced Data Structures](12-advanced-data-structures.md) · **Back to:** [Table of Contents](README.md)
