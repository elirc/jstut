# JavaScript — The Same Material, Other Angles

Every concept from Parts 1–5 and 10–14, re-taught through different learning styles: a story, analogies, diagrams, flashcards, cheat sheets, and spot-the-bug quizzes. Repetition is the point — each pass uses a different door into the same room.

---

## 1. The Story (read this like a tour, not a reference)

JavaScript is a **single worker in a kitchen**. One pair of hands (the call stack), one order at a time. The whole language is shaped by that constraint.

The worker handles two kinds of stuff: **little slips of paper** (primitives — numbers, strings, booleans) that get *photocopied* whenever handed around, and **big appliances** (objects, arrays, functions) that are too heavy to copy — so people pass around *claim tickets* (references) instead. Two people holding tickets to the same appliance will both see it change. That single fact — copies vs tickets — explains half of all JS bugs: spread (`...`) makes a new ticket *and* a new appliance, but only the top shelf of it (shallow copy); `structuredClone` rebuilds the whole thing.

Variables are labeled boxes in rooms. `const` glues the label down (you can't re-point it, but an appliance behind it can still be modified inside). `let` is a normal label. `var` is an old cursed label that leaks out of whatever room (`{}` block) you put it in and pretends to exist before you wrote it (hoisting). Rooms nest: an inner room can see all outer rooms' boxes (lexical scope) — and here's the magic trick: if a function is created in a room, **it keeps a key to that room forever**, even after everyone else has left. That key is a **closure**. A counter function remembering its count, a debounce remembering its timer — same key, same trick.

Functions themselves are just appliances — you can hand them to other functions (callbacks), return them, store them. A function that takes or returns functions is a **higher-order function**; `map`, `filter`, and `reduce` are the famous trio: *transform each*, *keep some*, *boil down to one*. Arrow functions are shorthand appliances with one quirk: they don't have their own `this` — they borrow it from the room they were written in. `this` for normal functions is decided *at the moment of the call* by what's left of the dot: `account.deposit()` → `this` is `account`. Detach the method and the dot is gone — `this` is lost (fix with `bind` or an arrow wrapper).

Objects are filing cabinets with labeled drawers. Miss a drawer? You get `undefined`, not an error — convenient and treacherous. Each cabinet has a hidden string attached to a **parent cabinet** (the prototype): ask for a drawer it doesn't have, and the lookup walks up the string. That's why every array can `.map()` — the method lives in one shared cabinet, `Array.prototype`. `class` is just polite paperwork over this string-following system.

Now the kitchen's secret: the single worker never waits. Slow jobs — the oven (timers), deliveries (network) — get handed to **kitchen assistants** (the browser/Node runtime). When an assistant finishes, the result goes in a queue, and only when the worker's hands are empty does the **event loop** hand over queued work. There are two queues: a VIP line (microtasks — promise callbacks) that gets fully emptied first, and the regular line (macrotasks — timers, clicks). A **Promise** is a receipt for a future value: pending → kept (resolved) or broken (rejected), and `async/await` is syntax that lets you write "wait for the receipt" as if it were ordinary prose — while the worker actually goes off and does other orders. `await` in a row = jobs done one-by-one; `Promise.all` = start them all, wait once.

The browser pages themselves are the **DOM** — a live tree the worker can prune and decorate — and events **bubble** up that tree like air bubbles in water, which is why one listener on a list can hear clicks from every row inside it (delegation). `fetch` is the worker's phone to other restaurants: the call connecting is one wait, the food arriving (`res.json()`) is another, and a busy signal (404) still counts as a "successful call" — check `res.ok` yourself.

That's the whole kitchen. Everything else — Map/Set (better containers), generators (a chef who pauses mid-recipe and resumes exactly there), Proxies (a fake cabinet front that intercepts every drawer pull), WeakMap (sticky notes that fall off when the appliance is thrown out, so the trash can actually be collected) — is refinement on these pictures.

---

## 2. One Analogy Per Concept

| Concept | Analogy |
|---|---|
| `const` / `let` / `var` | Glued label / normal label / cursed label that escapes its room |
| Primitives vs objects | Photocopied slips vs claim tickets to one appliance |
| Shallow copy (spread) | New box, but the inner boxes are still the *same* inner boxes |
| `==` vs `===` | A judge who "interprets" your evidence vs one who reads it literally |
| Truthy/falsy | A bouncer with a short blacklist (8 falsy values); everyone else gets in — even `[]` and `"0"` |
| `??` vs `\|\|` | `??` only replaces *missing* (null/undefined); `\|\|` replaces anything the bouncer rejects (so it wrongly replaces `0` and `""`) |
| Template literals | Mad Libs: a sentence with fill-in-the-blank slots |
| Scope | Nested rooms; inner rooms see outward, never inward |
| Hoisting | The stage crew reads the whole script before the play; function declarations get props ready early |
| Closure | A function leaves home but keeps the house key |
| Higher-order function | A manager who doesn't do the work — hires the function you hand them |
| `this` | A name tag filled in *at the door*, based on who escorted you in (what's left of the dot) |
| Arrow function `this` | A child using their parent's name tag — they never get their own |
| Prototype chain | "Ask your manager. No? Ask *their* manager." Up to `null` (the CEO has no boss) |
| `class` | A factory blueprint; `new` runs the assembly line |
| Destructuring | Unpacking a suitcase straight into labeled drawers |
| Spread / rest | Pouring a box out / sweeping crumbs into one box |
| JSON | Flat-pack furniture: disassembled for shipping (`stringify`), rebuilt on arrival (`parse`) — but motors (functions) and live plants (Dates) don't survive shipping |
| Event loop | One barista; finished orders wait on the counter until their hands are free |
| Microtask vs macrotask | VIP line (drained completely) vs regular line (one per turn) |
| Promise | A bakery receipt for bread that isn't baked yet |
| `.then` chain | A relay race — each runner hands the baton (value) to the next |
| `async/await` | Writing "wait here" in the recipe, while the chef actually multitasks |
| `Promise.all` | Ordering all dishes at once; the meal arrives when the *slowest* is done |
| `fetch` + `res.ok` | The phone call connected ≠ the answer was yes |
| AbortController | A leash — yank it and the dog (request) stops mid-run |
| DOM | The page as a family tree of boxes |
| Event bubbling | A complaint passed up the management chain — anyone along the way can handle it |
| Event delegation | One receptionist for the whole floor instead of a doorman per office |
| Map vs object | A real ledger (any key type, knows its size) vs a form with fixed printed fields |
| WeakMap | Sticky notes on objects that vanish when the object is trashed — no hoarding |
| Generator (`yield`) | A chef who pauses mid-recipe, hands you a dish, and resumes at the same step later |
| Proxy | A fake cabinet front — every drawer pull goes through your interceptor first |
| Debounce vs throttle | Wait until the toddler *stops* asking (debounce) vs answer at most once a minute (throttle) |
| Memoization | A maître d' who remembers every answer they've ever given |
| Currying | A vending machine that takes coins one at a time and dispenses when paid in full |
| Pure function | A math formula: same inputs, same output, no side gossip |
| Memory leak | The garbage truck skips anything *someone still points at* — leaks are forgotten pointers, not forgotten trash |
| Web Worker | Hiring a second cook in a separate kitchen — you can only pass notes (messages), not share pans |
| WebSocket vs SSE vs polling | Phone call (both talk) vs radio broadcast (server talks) vs knocking every 5 minutes |

---

## 3. Diagrams (visual learners)

### The event loop — the one diagram to memorize

```text
            ┌──────────────────────┐
            │   CALL STACK          │  ← your code runs here, one frame at a time
            │   (one thread!)       │
            └─────────▲────────────┘
                      │ stack empty? take next job:
        ┌─────────────┴──────────────┐
        │ 1) drain ALL microtasks    │  ← promise .then / await continuations
        │ 2) take ONE macrotask      │  ← setTimeout, clicks, I/O
        │ 3) (browser may paint)     │
        └─────────────▲──────────────┘
                      │ done waiting
        ┌─────────────┴──────────────┐
        │  RUNTIME (browser/Node)    │  ← timers, fetch, fs run OUT HERE,
        │  does the actual waiting   │     off the thread
        └────────────────────────────┘

console.log("A");  setTimeout(→"D");  Promise.resolve().then(→"C");  console.log("B");
output: A B C B?  → A, B, C, D   (sync → microtasks → macrotasks)
```

### Value vs reference

```text
let a = 5;  let b = a;          let x = {n: 5};  let y = x;
┌───┐  ┌───┐                    ┌───┐    ┌───┐
│ 5 │  │ 5 │  two slips         │ ●─┼──┐ │ ●─┼──┐   two tickets,
└───┘  └───┘  (independent)     └───┘  │ └───┘  │   ONE object
  a      b                        x    ▼   y    ▼
                                     ┌─────────┐
b = 9 → a still 5                    │ { n: 5 }│  y.n = 9 → x.n is 9 too!
                                     └─────────┘
```

### The prototype chain

```text
const arr = [1, 2, 3];

arr ──proto──▶ Array.prototype ──proto──▶ Object.prototype ──proto──▶ null
 │                  │                          │
 owns: 0,1,2     owns: map, filter,        owns: toString,
 length          push, slice...            hasOwnProperty...

arr.map(...)  → not on arr → walk up → found on Array.prototype ✓
ONE map function shared by every array ever created.
```

### A closure, drawn

```text
function makeCounter() {          The box that "should" die when
  let count = 0;  ◀─────────┐    makeCounter returns...
  return () => ++count;      │
}                            │    ...survives, because the returned
const inc = makeCounter();   │    arrow still holds a key to it.
                             │
   inc ──[key]───────────────┘    inc() → 1   inc() → 2
   (each makeCounter() call = a fresh box)
```

### Promise states

```text
              ┌─────────────┐
   created →  │   PENDING   │
              └──────┬──────┘
            resolve  │  reject
          ┌──────────┴───────────┐
          ▼                      ▼
   ┌────────────┐         ┌────────────┐
   │ FULFILLED  │         │  REJECTED  │     settled = forever.
   │  (value)   │         │  (error)   │     A promise never changes
   └─────┬──────┘         └─────┬──────┘     its mind.
       .then(fn)             .catch(fn)
```

---

## 4. Flashcards (cover the right column, answer aloud)

**Core language**

| Q | A |
|---|---|
| The 8 falsy values? | `false, 0, -0, 0n, "", null, undefined, NaN` — everything else is truthy (yes, `[]` and `{}`) |
| `0 || 50` vs `0 ?? 50`? | `50` vs `0` — `??` only falls back on null/undefined |
| Why does `b = a; b.x = 9` change `a`? | Objects assign by reference — one object, two names |
| Spread copy `{...obj}` protects nested objects? | No — shallow. Nested objects still shared. Deep: `structuredClone` |
| `typeof null`? | `"object"` — historic bug; check with `value === null` |
| `NaN === NaN`? | `false` — use `Number.isNaN()` |
| `var` in a loop with setTimeout prints? | The final value N times (one shared variable); `let` prints 0,1,2 (fresh per iteration) |
| What survives `JSON.parse(JSON.stringify(x))`? | Strings/numbers/booleans/null/plain objects/arrays. Dates → strings, functions/undefined → gone, Set/Map → `{}` |

**Functions, scope, `this`**

| Q | A |
|---|---|
| What decides `this` in a regular function? | The call site: `new` > `bind/call/apply` > `obj.method()` > default (undefined in strict) |
| Why do arrows fix `this` in callbacks? | They have no own `this` — they inherit it from where they were *written* |
| A closure is...? | A function plus the variables of its birth scope, kept alive |
| Debounce vs throttle in one line each? | Debounce: fire once *after the burst stops*. Throttle: fire at most once *per interval during* the burst |
| `fn.length` in the curry implementation means? | Declared parameter count — used to know when enough args have accumulated |
| Memoize is only safe for...? | Pure functions (same input → same output, no side effects) |
| Implement bind's essence? | `(fn, self, ...pre) => (...later) => fn.apply(self, [...pre, ...later])` |

**Async**

| Q | A |
|---|---|
| Order: sync, `setTimeout(0)`, `.then`? | sync → then (microtask) → timeout (macrotask) |
| What does `await` do to the rest of the function? | Turns it into a microtask continuation; everything before the first await is synchronous |
| Two sequential awaits on independent calls — wrong because? | They serialize: 2× the latency. Fix: `Promise.all` |
| `Promise.all` vs `allSettled` vs `race` vs `any`? | all: fail-fast, all results · allSettled: never rejects, statuses · race: first to *settle* · any: first to *fulfill* |
| Does `fetch` reject on a 404? | No — only network failure. Check `res.ok` |
| Cancel a fetch? | `AbortController`; pass `signal`, call `.abort()`; catch `AbortError` |
| In `Promise.all` implementation, why `results[i] = value`? | Completion order ≠ input order — index keeps results aligned |
| The "latest wins" guard solves...? | Out-of-order responses (stale search results overwriting fresh ones) |

**Structures & advanced**

| Q | A |
|---|---|
| When Map over object? | Dynamic/unknown keys, non-string keys, need size/order — object = fixed record shape |
| Why WeakMap for object-keyed caches? | Doesn't block GC — entries vanish with their keys; a normal Map pins keys forever (leak) |
| `[10, 9, 100].sort()` gives? | `[10, 100, 9]` — default sorts as strings; pass `(a,b) => a-b` |
| `flatMap` is for...? | Each input → 0..n outputs, flattened one level (also filter+map in one pass via `[]`) |
| Index keys to a `key` prop... wait, wrong deck. `for...of` vs `for...in`? | of = *values* of an iterable; in = *keys* of an object (inherited too — avoid) |
| What makes any object spreadable/`for...of`-able? | Implementing `[Symbol.iterator]` (easiest as a generator method) |
| `yield` does what? | Pauses the generator, emits a value; `next()` resumes exactly there with state intact |
| Top 4 memory leaks? | Forgotten timers/listeners, listeners on long-lived targets, unbounded module caches, detached DOM kept in variables |
| `0.1 + 0.2 === 0.3`? | False — binary floats can't represent .1/.2 exactly. Compare with epsilon; money in integer cents |
| Big DB IDs get corrupted in JS because? | Integers lose precision past 2⁵³−1 (`MAX_SAFE_INTEGER`) — APIs should send them as strings |

---

## 5. Cheat Sheets

### Array methods by question they answer

```text
"transform each"            map(fn)
"keep some"                 filter(fn)
"boil to one value"         reduce((acc, x) => ..., seed)
"first match / its index"   find(fn) / findIndex(fn)
"does any / do all"         some(fn) / every(fn)
"is it in there"            includes(x)
"each → many, flat"         flatMap(fn)
"sorted COPY (multi-key)"   toSorted((a,b) => a.x - b.x || a.y.localeCompare(b.y))
"last element"              at(-1)
"dedupe"                    [...new Set(arr)]
"array ← anything iterable" Array.from(thing, mapFn)   |  [...thing]
"group into buckets"        Object.groupBy(arr, x => x.key)
"lookup table by id"        Object.fromEntries(arr.map(x => [x.id, x]))
```

### Immutable update patterns (the React diet)

```text
add to array        [...arr, item]
remove from array   arr.filter(x => x.id !== id)
update one item     arr.map(x => x.id === id ? { ...x, done: true } : x)
update object       { ...obj, field: value }
update nested       { ...obj, inner: { ...obj.inner, field: value } }
deep copy           structuredClone(obj)
```

### Async toolbox

```text
sleep               new Promise(r => setTimeout(r, ms))
parallel            await Promise.all([a(), b()])
parallel, tolerant  await Promise.allSettled([...])
timeout a fetch     fetch(url, { signal: AbortSignal.timeout(5000) })
combine cancels     AbortSignal.any([userSignal, AbortSignal.timeout(10000)])
retry w/ backoff    for loop + try/catch + await sleep(2 ** i * 1000)
limit concurrency   N worker-loops pulling from a shared index (tasks as () => promise!)
dedupe in-flight    Map<key, promise>; .finally(() => map.delete(key))
```

### Equality & checks

```text
array?              Array.isArray(x)        null?      x === null
NaN?                Number.isNaN(x)         missing key vs undefined value?  "k" in obj
both null/undef?    x == null  (the one acceptable ==)
own property?       Object.hasOwn(obj, k)
safe deep access    a?.b?.[i]?.c ?? fallback
```

---

## 6. Spot the Bug (answers below — try first)

```js
// ① Why is the total wrong?
const total = items.reduce((sum, i) => { sum + i.price; });

// ② Why does every row alert the same id?
for (var i = 0; i < rows.length; i++)
  rows[i].onclick = () => alert(ids[i]);

// ③ Why is the cart empty after this "worked"?
function addItem(cart, item) { cart = [...cart, item]; return true; }

// ④ Why does this render "0" on the page?
{messages.length && <MessageList />}

// ⑤ Why does the user see someone else's search results?
input.oninput = async (e) => {
  const results = await search(e.target.value);
  render(results);
};

// ⑥ Why does the app slowly eat memory?
setInterval(() => widget.refresh(), 1000);
// ...widget gets removed from the page later

// ⑦ Why is `data` undefined here?
const data = fetch("/api/x").then(r => r.json());

// ⑧ Why is the discount sometimes a string like "1010"?
const total = basePrice + form.discount;
```

**Answers:**
① Arrow with braces needs explicit `return` — and reduce has no seed; `(sum, i) => sum + i.price` plus `, 0`.
② `var` = one shared `i`, equal to `rows.length` by click time. Use `let` (per-iteration binding).
③ Reassigning the *parameter* doesn't touch the caller's array — references are copied tickets, not linked labels. Return the new array (or push).
④ `0` is falsy but renderable — `&&` returns it. Use `messages.length > 0 &&` or a ternary.
⑤ Race: an older, slower response can resolve *after* a newer one. Guard with a sequence number or abort the previous request.
⑥ The interval's closure holds `widget` forever; nothing clears it. Keep the id, `clearInterval` on teardown.
⑦ `fetch(...).then(...)` *is a promise*, not the data. `await` it (and the `.json()` too).
⑧ Form values are strings; `+` with a string concatenates. Convert at the boundary: `Number(form.discount)`.

---

## 7. Mnemonics & One-Liners (the things to be able to say in your sleep)

- **"Copies vs tickets."** Primitives copy; objects share. All spread copies are *shallow*.
- **"Left of the dot."** That's `this`. No dot, no `this`. Arrows don't play — they inherit.
- **"Functions keep their birth room key."** Closures in five words.
- **"Sync, then VIPs, then one regular."** Stack → all microtasks → one macrotask.
- **"A promise is a receipt."** And `await` is standing at the counter without blocking the kitchen.
- **"Eight falsy things."** `false 0 -0 0n "" null undefined NaN` — chant it.
- **"`??` for missing, `||` for falsy."** Volume `0` deserves to live.
- **"fetch lies politely."** 404 fulfills. Check `res.ok`.
- **"Ask up the chain."** Property lookup = prototype walk. `class` is paperwork over it.
- **"Don't await in a row what you can `all` at once."**
- **"Sort takes a number, not a boolean."** `(a, b) => a - b`.
- **"The GC keeps what you point at."** Leaks are pointers you forgot you had.

---

*Pairs with: Parts [1](01-core-language.md)–[5](05-async-and-browser.md) and [10](10-advanced-core-language.md)–[14](14-advanced-async-and-browser.md).*
