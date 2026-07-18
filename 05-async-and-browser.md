# Part 5 — Asynchronous JavaScript & the Browser

---

## 21. The Event Loop & Asynchronous Model

### Definition

JavaScript runs on a **single thread**: one call stack, one statement at a time. Slow operations (network, timers, disk) are delegated to the host environment (browser/Node); when they finish, their callbacks wait in queues until the stack is empty, then the **event loop** runs them. Two queues matter: the **microtask queue** (promise callbacks — drained completely first) and the **macrotask queue** (timers, I/O, events). Nothing runs "in parallel" with your code — things run *later*.

### Use case 1: predicting execution order

```js
console.log("1: sync");

setTimeout(() => console.log("4: macrotask (timer)"), 0);

Promise.resolve().then(() => console.log("3: microtask (promise)"));

console.log("2: sync");

// Output: 1, 2, 3, 4
```

**Explanation:** Synchronous code always finishes first — the stack must empty before *any* queued callback runs. Then the event loop drains all microtasks (promise `.then`s) before taking one macrotask (the timer) — even though the timer was registered first with `0ms`. Being able to predict this order is the litmus test for understanding async JS, and a frequent interview question.

### Use case 2: why blocking the thread freezes everything

```js
function blockFor(ms) {
  const end = Date.now() + ms;
  while (Date.now() < end) {}             // busy-waits, hogging the only thread
}

document.querySelector("#btn")?.addEventListener("click", () => {
  blockFor(3000);                          // UI is FROZEN: no clicks, no rendering,
  console.log("done");                     // no timers — for 3 full seconds
});
```

**Explanation:** Because there's one thread, a long synchronous task blocks *everything*: rendering, scrolling, other handlers, queued callbacks. This is why "async" matters — `fetch` and timers don't block because the waiting happens *outside* the thread. For genuinely heavy computation, offload to a Web Worker (browser) or worker thread (Node); for moderately heavy loops, chunk the work so the loop can breathe between pieces.

### Use case 3: deferring work on purpose

```js
// Run after current work + all pending microtasks:
setTimeout(() => updateAnalytics(), 0);

// queueMicrotask: after current code, BEFORE timers/rendering:
queueMicrotask(() => flushBatchedChanges());

// Batching pattern — collect many calls, process once:
let queue = [];
function scheduleUpdate(item) {
  queue.push(item);
  if (queue.length === 1) {                // first item schedules the flush
    queueMicrotask(() => {
      processAll(queue);
      queue = [];
    });
  }
}
scheduleUpdate("a"); scheduleUpdate("b"); scheduleUpdate("c");
// processAll runs ONCE with ["a","b","c"]
```

**Explanation:** Sometimes you *want* the queue: `setTimeout(fn, 0)` says "after everything currently pending", useful to let the browser paint first. The batching pattern is how frameworks like React and Vue coalesce many state changes into one render: every synchronous call just pushes to a queue, and a single microtask processes the lot once the stack clears.

---

## 22. Promises

### Definition

A **Promise** is an object representing a value that will exist *later*: pending → fulfilled (with a value) or rejected (with an error); once settled, it never changes. Consume with `.then(onFulfilled)` / `.catch(onRejected)` / `.finally(cleanup)` — each returns a *new* promise, enabling flat chains instead of nested callbacks ("callback hell").

### Use case 1: consuming and chaining

```js
fetch("/api/user/42")
  .then(res => res.json())                 // return a promise → chain waits for it
  .then(user => fetch(`/api/teams/${user.teamId}`))
  .then(res => res.json())
  .then(team => render(team))
  .catch(err => showError(err))            // ONE catch covers the whole chain
  .finally(() => hideSpinner());           // runs either way
```

**Explanation:** Each `.then` receives the previous step's result; returning a value passes it on, returning a *promise* makes the chain wait for it — that's what keeps the chain flat. An error thrown (or rejection) at *any* step skips ahead to the nearest `.catch`. `finally` is for cleanup that must run on both paths.

### Use case 2: creating promises — wrapping callback APIs

```js
function delay(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

function loadImage(src) {
  return new Promise((resolve, reject) => {
    const img = new Image();
    img.onload = () => resolve(img);            // success → fulfill with the image
    img.onerror = () => reject(new Error(`Failed to load ${src}`));
    img.src = src;
  });
}

delay(1000).then(() => console.log("1s later"));
loadImage("/logo.png").then(img => document.body.append(img));
```

**Explanation:** The `new Promise((resolve, reject) => ...)` constructor adapts old callback/event-based APIs into the promise world. You mostly *consume* promises (from `fetch`, fs, DB drivers), but `delay` and `loadImage` are the two wrappers everyone ends up writing. Once wrapped, the API composes with chains and `await`.

### Use case 3: coordinating many promises

```js
const ids = [1, 2, 3];

// all: in PARALLEL, fail-fast — rejects if ANY reject
const users = await Promise.all(ids.map(id => fetchUser(id)));

// allSettled: parallel, never rejects — inspect each outcome
const results = await Promise.allSettled(ids.map(id => fetchUser(id)));
const ok = results.filter(r => r.status === "fulfilled").map(r => r.value);

// race: first to SETTLE wins — the classic timeout pattern
const data = await Promise.race([
  fetchUser(1),
  delay(5000).then(() => { throw new Error("Timed out"); }),
]);
```

**Explanation:** `Promise.all` is the everyday tool: launch independent requests simultaneously and wait for all — N requests take as long as the *slowest one*, not the sum. Use `allSettled` when partial failure is acceptable (e.g., loading 10 widgets — show the 9 that worked). `race` settles with whichever finishes first, which is how request timeouts are built.

---

## 23. `async` / `await`

### Definition

`async`/`await` is syntax that makes promise-based code read like synchronous code. An `async` function always returns a promise; inside it, `await` pauses *that function* (not the thread!) until a promise settles, then resumes with its value — or throws its rejection, so normal `try/catch` works.

### Use case 1: sequential async logic, readably

```js
async function getTeamForUser(userId) {
  const userRes = await fetch(`/api/users/${userId}`);
  if (!userRes.ok) throw new Error(`HTTP ${userRes.status}`);
  const user = await userRes.json();

  const teamRes = await fetch(`/api/teams/${user.teamId}`);
  const team = await teamRes.json();

  return { user, team };          // caller receives a promise of this object
}

try {
  const { user, team } = await getTeamForUser(42);
} catch (err) {
  showError(err);                 // rejections from ANY await land here
}
```

**Explanation:** Compare with the `.then` chain in Topic 22 — same behavior, but intermediate values (`user`) are ordinary variables, conditionals and loops work naturally, and `try/catch` handles every failure point. This is the default style for async code in modern JS.

### Use case 2: the sequential-await performance trap

```js
// ❌ SLOW — second request doesn't start until the first finishes (~2x time)
const a = await fetchUser(1);
const b = await fetchUser(2);

// ✅ FAST — start both immediately, then wait for both
const [userA, userB] = await Promise.all([fetchUser(1), fetchUser(2)]);

// Same trap in loops:
// ❌ one at a time:
for (const id of ids) { await fetchUser(id); }
// ✅ all in parallel:
const all = await Promise.all(ids.map(id => fetchUser(id)));
```

**Explanation:** `await` means *stop here until done* — so consecutive awaits serialize work even when the operations don't depend on each other. The fix: start the promises first (calling an async function *begins* the work), await them together with `Promise.all`. This is the most common real-world async performance bug; use sequential awaits only when step 2 genuinely needs step 1's result.

### Use case 3: async patterns you'll actually use

```js
// Retry with exponential backoff:
async function fetchWithRetry(url, attempts = 3) {
  for (let i = 0; i < attempts; i++) {
    try {
      const res = await fetch(url);
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      return await res.json();
    } catch (err) {
      if (i === attempts - 1) throw err;          // out of retries — give up
      await delay(2 ** i * 1000);                  // 1s, 2s, 4s...
    }
  }
}

// Async iteration over paginated data:
async function* fetchAllPages(url) {
  while (url) {
    const page = await (await fetch(url)).json();
    yield* page.items;
    url = page.nextUrl;
  }
}
for await (const item of fetchAllPages("/api/items")) {
  console.log(item);              // items stream in page by page
}
```

**Explanation:** Because `await` works inside ordinary loops and `try/catch`, patterns that were gnarly with raw promises become straightforward: retry is just a `for` loop with a catch. Async generators (`async function*` + `for await...of`, combining Topics 19 and 23) handle paginated APIs and streams elegantly — consumers see a flat sequence of items and never think about pages.

---

## 24. The Fetch API & HTTP Requests

### Definition

`fetch(url, options)` is the standard built-in API for HTTP requests in browsers and modern Node. It returns a promise for a `Response` object, whose body you read with a second async step (`res.json()`, `res.text()`, etc.). Two gotchas define fetch fluency: it **doesn't reject on HTTP error statuses** (only network failure), and reading the body is itself asynchronous.

### Use case 1: GET with proper error handling

```js
async function getJson(url) {
  const res = await fetch(url);
  if (!res.ok) {                                   // ok ⇔ status 200–299
    throw new Error(`${res.status} ${res.statusText} for ${url}`);
  }
  return res.json();                               // second await happens in caller
}

const todos = await getJson("https://jsonplaceholder.typicode.com/todos?_limit=5");
```

**Explanation:** A 404 or 500 is a *successful fetch* from the network's perspective, so the promise fulfills — you must check `res.ok` yourself. Wrapping fetch in a small helper that throws on bad statuses and parses JSON is the first thing most codebases do; after that, callers just `await getJson(...)` and use `try/catch`.

### Use case 2: POST (and friends) with a JSON body

```js
async function createTodo(todo) {
  const res = await fetch("https://jsonplaceholder.typicode.com/todos", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",          // tell the server it's JSON
      "Authorization": `Bearer ${token}`,           // typical auth header
    },
    body: JSON.stringify(todo),                     // body must be a STRING
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

await createTodo({ title: "Learn fetch", completed: false });
```

**Explanation:** Writes need the options object: `method`, `headers`, and a serialized `body` (Topic 15 — fetch won't stringify for you). Forgetting the `Content-Type` header is the classic "server says my body is empty" bug. `PUT`, `PATCH`, and `DELETE` follow the identical shape.

### Use case 3: cancellation and timeouts with AbortController

```js
// Manual cancellation (e.g., user navigated away or typed a new search):
const controller = new AbortController();
fetch("/api/search?q=js", { signal: controller.signal })
  .then(res => res.json())
  .catch(err => {
    if (err.name === "AbortError") return;         // expected — not a real failure
    throw err;
  });
controller.abort();                                 // cancel it

// Built-in timeout helper:
const res = await fetch("/api/slow", { signal: AbortSignal.timeout(5000) });
```

**Explanation:** Without cancellation, a stale search request can return *after* a newer one and overwrite fresh results — a real and common race-condition bug in search-as-you-type UIs. Pass an `AbortController`'s signal to fetch and call `.abort()` when the request is obsolete; aborted fetches reject with an `AbortError` you typically swallow. `AbortSignal.timeout(ms)` is the modern one-liner for request timeouts.

---

## 25. DOM Manipulation & Events

### Definition

The **DOM** (Document Object Model) is the browser's live object tree representing the page; JavaScript reads and modifies it to make pages interactive. Core skills: **selecting** elements (`querySelector`), **modifying** them (text, attributes, classes, creation/removal), and **reacting** to user actions via **event listeners** — including the bubbling mechanism that enables event delegation. (Frameworks like React abstract this away, but they're built on it, and debugging always leads back here.)

### Use case 1: selecting and modifying

```js
const title = document.querySelector("#title");          // first match (CSS selector)
const rows = document.querySelectorAll(".row");          // all matches (NodeList)

title.textContent = "Dashboard";          // safe text (use this for user data!)
// title.innerHTML = userInput;           // ❌ XSS risk with untrusted input

title.classList.add("active");            // classes: add / remove / toggle / contains
title.classList.toggle("dark");
title.setAttribute("aria-expanded", "true");
title.dataset.userId = "42";              // ← data-user-id="42" on the element

const li = document.createElement("li");  // create → configure → attach
li.textContent = "New item";
document.querySelector("#list").append(li);
li.remove();
```

**Explanation:** `querySelector` accepts any CSS selector, making one API cover ids, classes, and complex selectors. The `textContent` vs `innerHTML` distinction is a security issue, not a style choice: `innerHTML` parses its input as HTML, so untrusted input can inject scripts (XSS). `classList` and `dataset` are the idiomatic ways to manage classes and `data-*` attributes.

### Use case 2: events

```js
const form = document.querySelector("#signup");

form.addEventListener("submit", (event) => {
  event.preventDefault();                 // stop the default full-page reload
  const data = new FormData(form);
  console.log("email:", data.get("email"));
});

const input = document.querySelector("#email");
input.addEventListener("input", (e) => {
  console.log("current value:", e.target.value);   // fires on every keystroke
});

document.addEventListener("keydown", (e) => {
  if (e.key === "Escape") closeModal();
  if ((e.ctrlKey || e.metaKey) && e.key === "s") { e.preventDefault(); save(); }
});
```

**Explanation:** `addEventListener(type, callback)` is Topic 9 (callbacks) applied to the UI. The `event` object carries everything: `e.target` (the element involved), `e.key`, modifier flags. `preventDefault()` suppresses built-in behavior — essential for handling form submission with JS instead of a page reload. (Combine the `input` listener with `debounce` from Topic 8 for search boxes.)

### Use case 3: event delegation — one listener for many elements

```js
// ❌ a listener per row — breaks for rows added later, wasteful for 1000 rows
// document.querySelectorAll(".delete-btn").forEach(btn => btn.addEventListener(...));

// ✅ ONE listener on the container, using bubbling:
document.querySelector("#todo-list").addEventListener("click", (e) => {
  const btn = e.target.closest(".delete-btn");   // did the click land on/in a delete button?
  if (!btn) return;
  btn.closest("li").remove();                     // works even for rows added LATER
});

// Adding a new row needs no new listener:
const li = document.createElement("li");
li.innerHTML = `<span>Task</span> <button class="delete-btn">✕</button>`;
document.querySelector("#todo-list").append(li);
```

**Explanation:** Events **bubble**: a click on the button also fires on every ancestor, so a single listener on the list container observes all clicks within it. `e.target.closest(selector)` identifies whether the click originated in an element you care about. Delegation is *the* pattern for dynamic lists — elements added after page load are handled automatically because the listener lives on the stable parent. This same mechanism is how frameworks implement their event systems internally.

---

## Where to go from here

You now have the 25 load-bearing concepts. To cement them:

1. **Build something small but real** — a todo app with `localStorage` (Topics 11–15, 25), then add a fetch-backed API layer (21–24).
2. **Read library code** — pick a small library and trace it; you'll now recognize closures, prototypes, HOFs, and the iteration protocol everywhere.
3. **Continue with the fullstack parts:** [Node.js](06-node-fundamentals.md) (Part 6), [TypeScript](07-typescript-fundamentals.md) (Part 7), [React](08-react-fundamentals.md) (Part 8), and [SQL](09-sql-fundamentals.md) (Part 9) — each builds directly on the 25 topics you just finished.

**Next:** [Part 6 — Node.js Fundamentals](06-node-fundamentals.md) · **Back to:** [Table of Contents](README.md)
