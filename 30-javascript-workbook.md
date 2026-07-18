# JavaScript Workbook — Build the Fundamentals

Eight exercises that *use* every fundamental. Each has: the task, a hint ladder (read one hint at a time), a full solution, and a line-by-line explanation. Type the solutions out — don't paste.

---

## Exercise 1 — Shopping Cart Math (arrays, immutability)

**Task:** Given the cart below, write four functions — `addItem(cart, item)`, `removeItem(cart, id)`, `changeQty(cart, id, qty)`, `cartTotal(cart)` — **none of which mutate the input**.

```js
const cart = [
  { id: 1, name: "Mouse",    price: 25,  qty: 1 },
  { id: 2, name: "Keyboard", price: 80,  qty: 2 },
];
```

<details><summary>Hints</summary>

1. "Don't mutate" means every function returns a **new array** — which three array tools build new arrays?
2. Add → spread. Remove → `filter`. Update one → `map` with a conditional spread.
3. Total → `reduce` with a seed of `0`; each item contributes `price * qty`.
</details>

**Solution:**

```js
const addItem   = (cart, item)     => [...cart, item];
const removeItem = (cart, id)      => cart.filter(i => i.id !== id);
const changeQty = (cart, id, qty)  =>
  cart.map(i => (i.id === id ? { ...i, qty } : i));
const cartTotal = (cart) =>
  cart.reduce((sum, i) => sum + i.price * i.qty, 0);
```

**Why it works:** `[...cart, item]` copies the array and appends — the original is untouched (verify: `cartTotal(cart)` is the same before and after). `filter` returns only survivors. The `map` line is the most important idiom in the file: untouched items pass through *as-is*; the matching item is rebuilt with `{ ...i, qty }` — a new object with one field replaced. `reduce` starts at `0` and folds each line item in. These four shapes are 90% of state updates you'll ever write (and the *required* style in React).

**Check yourself:** after `const c2 = changeQty(cart, 2, 5)`, what is `cart[1].qty`? (Answer: still `2` — and if it isn't, your map is mutating `i` instead of spreading.)

---

## Exercise 2 — `groupBy` From Scratch (reduce, objects)

**Task:** Implement `groupBy(items, keyFn)` so that:

```js
groupBy(["one", "two", "three", "ten"], s => s.length);
// → { 3: ["one", "two", "ten"], 5: ["three"] }
```

<details><summary>Hints</summary>

1. Accumulate into an object: `reduce(..., {})`.
2. For each item: compute the key, ensure the bucket exists, push.
3. `(acc[k] ??= []).push(item)` does steps 2–3 in one line.
</details>

**Solution:**

```js
function groupBy(items, keyFn) {
  return items.reduce((acc, item) => {
    const k = keyFn(item);
    (acc[k] ??= []).push(item);
    return acc;
  }, {});
}
```

**Why it works:** the accumulator is the result object being built. `keyFn(item)` makes the function generic — the caller decides the grouping (by length, by `user.team`, by `Math.floor(price / 100)`...). `??=` assigns `[]` only when the bucket is `undefined`, so the first member of each group creates its bucket. Returning `acc` keeps the fold going — forgetting that `return` is the #1 reduce bug (you'd get `undefined.push` on the second item).

**Extension:** write `keyBy(items, keyFn)` that maps key → *single item* (last wins). One line: `Object.fromEntries(items.map(i => [keyFn(i), i]))`. Use it whenever you'd otherwise call `.find(...)` in a loop.

---

## Exercise 3 — A Bank Account With Truly Private Balance (closures)

**Task:** Write `createAccount(initial)` returning `{ deposit, withdraw, balance }` where:
- `deposit(n)` / `withdraw(n)` reject non-positive amounts (throw);
- `withdraw` throws on insufficient funds;
- the balance is **impossible to modify** except through these functions.

<details><summary>Hints</summary>

1. Where can a variable live so that only returned functions can reach it?
2. A `let balance` inside `createAccount`, captured by the three closures.
3. `balance` should be a function (`() => balance`) — a property would be a stale copy.
</details>

**Solution:**

```js
function createAccount(initial = 0) {
  let balance = initial;                       // private — exists only in this scope

  return {
    deposit(amount) {
      if (amount <= 0) throw new Error("Deposit must be positive");
      balance += amount;
      return balance;
    },
    withdraw(amount) {
      if (amount <= 0) throw new Error("Withdrawal must be positive");
      if (amount > balance) throw new Error("Insufficient funds");
      balance -= amount;
      return balance;
    },
    balance: () => balance,
  };
}

const acct = createAccount(100);
acct.deposit(50);          // 150
acct.withdraw(30);         // 120
acct.balance();            // 120
acct.balance = 9999;       // overwrites the FUNCTION, not the money
createAccount(5).balance(); // 5 — every account independent
```

**Why it works:** `balance` lives in `createAccount`'s scope. That scope "should" die when the function returns — but the three returned functions keep it alive (closure), and *nothing else in the program can name it*. Each `createAccount` call makes a fresh scope, so accounts can't interfere. Note `balance` as a getter-function: if you returned `{ balance }` as a value, callers would get a snapshot frozen at creation time. The guard clauses keep validation at the top, happy path unindented — the standard shape.

---

## Exercise 4 — `debounce`, Then Use It (closures, timers, HOFs)

**Task:** (a) Implement `debounce(fn, ms)`. (b) Use it so `expensiveSearch(text)` runs only after the user pauses typing for 300ms. (c) Explain why one `timerId` per *debounced function* is exactly right.

<details><summary>Hints</summary>

1. Return a new function — debounce is a higher-order function.
2. Each call: cancel the pending timer, schedule a new one.
3. Where must `timerId` live so it survives *between* calls but isn't global?
</details>

**Solution:**

```js
function debounce(fn, ms) {
  let timerId;                                  // shared across calls via closure
  return (...args) => {
    clearTimeout(timerId);                      // cancel the pending run
    timerId = setTimeout(() => fn(...args), ms); // schedule a fresh one
  };
}

const onInput = debounce((text) => expensiveSearch(text), 300);
input.addEventListener("input", (e) => onInput(e.target.value));
```

**Why it works:** the returned arrow closes over `timerId`. A burst of keystrokes is a series of cancel-and-reschedule operations; only the final timer survives long enough to fire, with the *latest* arguments (rest/spread forwards them). (c) `timerId` is per-closure: two debounced functions (`onSearch`, `onResize`) each get their own — `debounce` was called twice, two scopes. If `timerId` were global, debouncing one would cancel the other.

**Extension:** add a `flush()` method on the returned function that runs the pending call immediately (store the latest `args` in the closure too).

---

## Exercise 5 — Reshape an API Response (destructuring, map, optional chaining)

**Task:** From this (realistically messy) response, produce `[{ id, name, city, orderCount }]`, with `"Unknown"` for missing cities and `0` for missing orders — no crashes on missing fields.

```js
const response = {
  data: {
    users: [
      { id: 1, profile: { name: "Ada",  address: { city: "London" } }, orders: [{}, {}] },
      { id: 2, profile: { name: "Grace" },                              orders: null },
      { id: 3, profile: null },
    ],
  },
};
```

<details><summary>Hints</summary>

1. Reach safely with `?.`, default with `??`.
2. Destructure in the `map` callback parameter for `id`.
3. `orders?.length ?? 0` handles both `null` and missing.
</details>

**Solution:**

```js
const users = (response.data?.users ?? []).map(({ id, profile, orders }) => ({
  id,
  name: profile?.name ?? "Unknown",
  city: profile?.address?.city ?? "Unknown",
  orderCount: orders?.length ?? 0,
}));
// [ {id:1, name:"Ada", city:"London", orderCount:2},
//   {id:2, name:"Grace", city:"Unknown", orderCount:0},
//   {id:3, name:"Unknown", city:"Unknown", orderCount:0} ]
```

**Why it works:** the outer `?? []` means "no users array → empty result," protecting the whole pipeline. Parameter destructuring (`({ id, profile, orders })`) names exactly the fields used. Every deep reach uses `?.` (stop at null, yield undefined) followed by `??` (turn undefined into a sensible default) — the reach-then-default pair. Note the arrow returns an object literal wrapped in parens — `=> ({...})` — without them the braces parse as a function body.

**The lesson:** boundary code (API responses, user input) is exactly where defensive access belongs. *Inside* your app, after this normalization, code can assume the shape.

---

## Exercise 6 — Sequential vs Parallel Fetching (async/await, Promise.all)

**Task:** Given `getUser(id)` and `getOrders(id)` (each ~1s, independent), write `getDashboard(id)` that fetches both. First write the *slow* version, then the *fast* one, and explain the timing difference. Then: fetch dashboards for `[1, 2, 3]` in parallel.

<details><summary>Hints</summary>

1. Slow: two `await`s in a row. Total time?
2. Fast: start both first (call without await), then `Promise.all`.
3. For the list: `ids.map(...)` produces promises; `all` awaits them together.
</details>

**Solution:**

```js
// ~2s — the second await doesn't start until the first finishes:
async function getDashboardSlow(id) {
  const user = await getUser(id);
  const orders = await getOrders(id);
  return { user, orders };
}

// ~1s — both in flight simultaneously:
async function getDashboard(id) {
  const [user, orders] = await Promise.all([getUser(id), getOrders(id)]);
  return { user, orders };
}

// All three dashboards in parallel (~1s total, not 3):
const dashboards = await Promise.all([1, 2, 3].map(id => getDashboard(id)));
```

**Why it works:** calling an async function *starts* the work and returns a promise immediately; `await` only controls when *you* wait. The slow version awaits before starting the second call — serialization. The fast version starts both, then waits once; total time = the slower call, not the sum. The list version composes: `map` kicks off three dashboards at once. **The rule:** only await sequentially when step 2 *needs* step 1's result (e.g., `getOrders(user.accountId)`).

**Extension:** make the list version failure-tolerant with `Promise.allSettled`, returning only the fulfilled dashboards.

---

## Exercise 7 — A Robust `getJson` (fetch, errors, finally)

**Task:** Write `getJson(url)` that: throws a useful error on HTTP failure (status + url), parses JSON on success, and never leaves the caller guessing. Then write a caller that shows a spinner during the call and hides it *no matter what*.

<details><summary>Hints</summary>

1. `fetch` does NOT throw on 404/500 — what do you check?
2. Include `res.status` and the url in the thrown Error's message.
3. Spinner: `try { ... } finally { hide() }`.
</details>

**Solution:**

```js
async function getJson(url) {
  const res = await fetch(url);
  if (!res.ok) {
    throw new Error(`HTTP ${res.status} ${res.statusText} for ${url}`);
  }
  return res.json();                  // also async — caller's await covers it
}

async function loadProducts() {
  showSpinner();
  try {
    const products = await getJson("/api/products");
    render(products);
  } catch (err) {
    showErrorBanner(err.message);     // network errors AND HTTP errors land here
  } finally {
    hideSpinner();                    // success, failure, or thrown — always runs
  }
}
```

**Why it works:** the helper converts fetch's two failure modes (network → rejection; HTTP error → `ok: false`) into one: a thrown Error with enough context to debug from a log line. Every caller now gets uniform `try/catch` semantics. `finally` is the cleanup guarantee — spinner logic written once, correct on every path. This tiny wrapper is the first thing most real codebases build; everything else calls it.

**Extension:** add a second parameter `{ timeoutMs = 8000 }` using `AbortSignal.timeout(timeoutMs)` passed as `fetch(url, { signal })` — and catch the `TimeoutError` distinctly.

---

## Exercise 8 — Mini Event Emitter (objects, arrays of functions, HOFs)

**Task:** Build `createEmitter()` with `on(event, fn)` (returns an *unsubscribe* function), `emit(event, ...args)`, and `once(event, fn)`. No classes needed.

<details><summary>Hints</summary>

1. State: an object mapping event name → array of listeners — hidden in a closure.
2. `on` pushes; the returned unsubscribe filters that exact `fn` back out.
3. `once`: wrap `fn` in a function that calls it, then unsubscribes itself.
</details>

**Solution:**

```js
function createEmitter() {
  const listeners = {};                          // { eventName: [fn, fn, ...] }

  function on(event, fn) {
    (listeners[event] ??= []).push(fn);
    return () => {                               // unsubscribe — a closure over fn
      listeners[event] = listeners[event].filter(f => f !== fn);
    };
  }

  function emit(event, ...args) {
    for (const fn of listeners[event] ?? []) fn(...args);
  }

  function once(event, fn) {
    const off = on(event, (...args) => {
      off();                                     // remove BEFORE calling — re-entry safe
      fn(...args);
    });
    return off;
  }

  return { on, emit, once };
}

// Drive it:
const bus = createEmitter();
const off = bus.on("order", (o) => console.log("email for", o.id));
bus.once("order", (o) => console.log("first order ever!", o.id));
bus.emit("order", { id: 1 });   // email for 1 · first order ever! 1
bus.emit("order", { id: 2 });   // email for 2
off();
bus.emit("order", { id: 3 });   // (nothing — unsubscribed)
```

**Why it works:** every fundamental in one toy. The `listeners` map is closure-private (Exercise 3's pattern). `on` returns an unsubscriber that *remembers which fn to remove* — a closure over the argument, and the same API React's `useEffect` cleanup expects. `emit` forwards arguments with rest/spread. `once` is a higher-order composition: a wrapper that self-destructs, built entirely from `on`. Comparing functions by identity (`f !== fn`) works because functions are reference values — the same lesson as Exercise 1's objects.

**Extension:** add `emit` return value = number of listeners called; then add a wildcard `"*"` event receiving `(eventName, ...args)`.

---

## What to do next

- Redo from memory in 2–3 days: Exercises 3, 4, 8 (the closure trio).
- Port Exercises 1–2 to TypeScript with full types (then check the TS workbook).
- Every one of these shapes reappears in React: Exercise 1 = state updates, 4 = debounced inputs, 6 = data fetching, 8 = the subscription contract of `useEffect`.
