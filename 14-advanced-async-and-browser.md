# Part 14 — Advanced Async & Browser

Companion to [Part 5](05-async-and-browser.md). Promise internals and the concurrency, real-time, and performance patterns that come up in senior frontend/fullstack interviews.

---

## 86. Promise Internals: Implement `Promise.all` & Ordering Puzzles

### Definition

Two standard interview probes of async depth: **implement `Promise.all` from scratch** (tests promise mechanics, closures, and edge cases) and **predict the output of mixed sync/microtask/macrotask code** (tests the event-loop model from Topic 21). Both are answerable from first principles if the model is solid.

### Use case 1: implement `Promise.all`

```js
function promiseAll(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let remaining = promises.length;
    if (remaining === 0) return resolve([]);          // edge case: empty input

    promises.forEach((p, i) => {
      Promise.resolve(p)                              // handle non-promise values
        .then((value) => {
          results[i] = value;                         // ORDER by input position,
          if (--remaining === 0) resolve(results);    // not completion time
        })
        .catch(reject);                               // fail-fast: first rejection
    });
  });
}

await promiseAll([fetchA(), 42, fetchB()]);   // mixed values OK
```

**Explanation:** The details that earn the points: results stored at index `i` (completion order ≠ input order — a counter-push approach scrambles results), a remaining-counter rather than checking `results.length` (sparse arrays lie), `Promise.resolve(p)` to accept plain values, the empty-array edge case, and a single shared `reject` for fail-fast semantics. Follow-ups to be ready for: `allSettled` (catch per-promise, never reject) and `race` (first settle wins — both ~5 lines from this template).

### Use case 2: the ordering puzzle (and the rule that solves it)

```js
async function main() {
  console.log("1");
  await null;                       // even awaiting a non-promise yields!
  console.log("3");
}

console.log("0");
setTimeout(() => console.log("5"), 0);
main();
Promise.resolve().then(() => console.log("4"));
console.log("2");

// Output: 0, 1, 2, 3, 4, 5
```

**Explanation:** The rule: **`await` splits the function** — everything before the first `await` runs synchronously with the caller; everything after is a microtask. So `main()` logs `1` immediately, then yields; sync code finishes (`2`); microtasks drain in order — `main`'s continuation (`3`) was queued before the `.then` (`4`); macrotasks last (`5`). Practice until you can annotate any such snippet with sync / microtask / macrotask — it's the single most common async interview format.

---

## 87. Concurrency Control: Limits, Queues & Latest-Wins

### Definition

`Promise.all` is all-or-nothing parallelism; production needs finer control: **concurrency limits** (200 uploads, but only 5 at a time — don't melt the API), **latest-wins** (rapid-fire requests where only the newest matters), and **deduplication** (ten components request the same data — fetch once). These patterns are asked as "design a rate-limited fetcher" style questions.

### Use case 1: a concurrency-limited pool

```js
async function withLimit(tasks, limit) {
  const results = new Array(tasks.length);
  let next = 0;

  async function worker() {
    while (next < tasks.length) {
      const i = next++;                     // claim an index (single thread: safe)
      results[i] = await tasks[i]();
    }
  }

  await Promise.all(Array.from({ length: limit }, worker));
  return results;
}

const tasks = urls.map(url => () => getJson(url));   // note: () => — not started yet!
const data = await withLimit(tasks, 5);              // ≤5 in flight at any moment
```

**Explanation:** `limit` workers run in parallel; each pulls the next task index when free — a thread-pool shape with no locks needed (single-threaded JS makes `next++` atomic between awaits). The crucial detail: tasks are *functions returning promises*, not promises — a promise is already running the moment it exists (Topic 22), so limiting requires deferring the start. This is the core of libraries like `p-limit`, and the answer to "how would you upload 500 files without 500 simultaneous requests?"

### Use case 2: latest-wins and request deduplication

```js
// Latest-wins — for search-as-you-type (race conditions, Topic 24):
let requestSeq = 0;
async function search(query) {
  const seq = ++requestSeq;
  const results = await getJson(`/api/search?q=${encodeURIComponent(query)}`);
  if (seq !== requestSeq) return;        // a newer search started — discard this one
  render(results);
}

// Deduplication — concurrent callers share one in-flight request:
const inFlight = new Map();
function getUserOnce(id) {
  if (!inFlight.has(id)) {
    inFlight.set(id, fetchUser(id).finally(() => inFlight.delete(id)));
  }
  return inFlight.get(id);               // everyone awaits the SAME promise
}
```

**Explanation:** Latest-wins guards against out-of-order completion: response B (newer) can arrive before response A (older); the sequence check ensures only the newest renders — complementary to aborting (Topic 24), and it works even when you can't cancel. Deduplication exploits that a promise can be awaited by many consumers: store the in-flight promise itself in a Map; clean up in `finally`. This is exactly what React Query (Topic 104) does under the hood.

---

## 88. Cancellation Patterns with AbortController

### Definition

`AbortController` (Topic 24) generalizes far beyond fetch: it's the standard cancellation protocol for *any* async work. An `AbortSignal` can be checked (`signal.aborted`), listened to (`"abort"` event), composed (`AbortSignal.any`), and threaded through your own async functions — the JS answer to "how do you cancel async work?".

### Use case 1: making your own functions cancelable

```js
function delay(ms, { signal } = {}) {
  return new Promise((resolve, reject) => {
    if (signal?.aborted) return reject(signal.reason);
    const id = setTimeout(resolve, ms);
    signal?.addEventListener("abort", () => {
      clearTimeout(id);                      // actually STOP the work
      reject(signal.reason);                 // and reject so awaiters unblock
    }, { once: true });
  });
}

async function pollStatus(jobId, { signal }) {
  while (true) {
    const job = await getJson(`/api/jobs/${jobId}`, { signal });  // thread it down
    if (job.done) return job;
    await delay(2000, { signal });           // cancelable sleep between polls
  }
}

const ctl = new AbortController();
pollStatus("job-1", { signal: ctl.signal }).catch(err => {
  if (err.name !== "AbortError") throw err;
});
// user navigates away:
ctl.abort();                                  // the whole polling loop unwinds
```

**Explanation:** The contract: accept `{ signal }`, check it up front, stop real work on abort, reject with `signal.reason` so every `await` in the chain unwinds. Because the signal is *passed down* through each layer (poll → fetch → delay), one `abort()` cancels the entire operation tree — the same composability that makes the pattern the platform standard. An infinite polling loop with no cancellation path is a leak (Topic 85); this is the fix.

### Use case 2: composing signals — timeout + user cancel

```js
const userCtl = new AbortController();
cancelButton.onclick = () => userCtl.abort(new Error("User canceled"));

const signal = AbortSignal.any([
  userCtl.signal,                      // whichever aborts first wins
  AbortSignal.timeout(10_000),         // hard 10s deadline
]);

try {
  const data = await getJson("/api/big-report", { signal });
} catch (err) {
  if (err.name === "TimeoutError") showBanner("Took too long");
  else if (signal.aborted) return;     // user canceled — silent
  else throw err;                      // real failure
}
```

**Explanation:** Real operations have multiple cancellation sources — user action, timeouts, component unmount (Topic 51's cleanup). `AbortSignal.any` merges them into one signal to thread through the work; `signal.reason` / error names distinguish *why* it stopped, since each cause typically wants different handling (banner vs silence vs rethrow). Memorize the trio: `AbortSignal.timeout(ms)`, `AbortSignal.any([...])`, and listener cleanup via `{ signal }` (Topic 85).

---

## 89. Real-Time: WebSockets, SSE & Polling

### Definition

HTTP request/response can't push server events to clients; three patterns fill the gap. **Polling** — client re-asks on an interval (simple, latent, chatty). **Server-Sent Events (SSE)** — a long-lived HTTP response streaming server→client events (one-way, auto-reconnecting, simple). **WebSockets** — a persistent bidirectional connection (chat, collaboration, live games). "How would you build live updates?" is a standard system-design-lite interview question; the answer is choosing among these.

### Use case 1: WebSockets — bidirectional

```js
// Client:
const ws = new WebSocket("wss://api.example.com/live");

ws.addEventListener("open", () => ws.send(JSON.stringify({ type: "subscribe", room: "42" })));
ws.addEventListener("message", (e) => {
  const msg = JSON.parse(e.data);            // messages are strings — you design
  if (msg.type === "chat") appendMessage(msg);   // the protocol on top
});
ws.addEventListener("close", () => scheduleReconnect());

// Server (Node, the `ws` package):
import { WebSocketServer } from "ws";
const wss = new WebSocketServer({ port: 8080 });
wss.on("connection", (socket) => {
  socket.on("message", (raw) => {
    const msg = JSON.parse(raw);
    for (const client of wss.clients) {       // broadcast to everyone
      if (client.readyState === 1) client.send(JSON.stringify(msg));
    }
  });
});
```

**Explanation:** After an HTTP handshake upgrades the connection, both sides can send at any time — no request/response pairing. You design the message protocol yourself (the `type` field discriminating messages is the discriminated-union pattern, Topic 39, on the wire). Production realities to mention in interviews: heartbeats to detect dead connections, reconnection with backoff (Topic 23), and the scaling problem — connections are stateful, so multiple server instances need a pub/sub backplane (Redis) to broadcast across nodes (connects to Topic 93).

### Use case 2: SSE — when one-way is enough

```js
// Client — built into the browser, reconnects automatically:
const events = new EventSource("/api/notifications/stream");
events.addEventListener("notification", (e) => showToast(JSON.parse(e.data)));

// Express server:
app.get("/api/notifications/stream", (req, res) => {
  res.writeHead(200, {
    "Content-Type": "text/event-stream",
    "Cache-Control": "no-cache",
    Connection: "keep-alive",
  });
  const send = (data) =>
    res.write(`event: notification\ndata: ${JSON.stringify(data)}\n\n`);

  const unsubscribe = notifications.subscribe(req.user.id, send);  // Topic 30
  req.on("close", unsubscribe);              // client left — clean up!
});
```

**Explanation:** SSE is just a never-ending HTTP response in a line-based text format — no new protocol, works through proxies, and `EventSource` reconnects automatically (sending `Last-Event-ID` so you can resume). Decision rule for interviews: client→server messages needed (chat, cursors, games) → WebSocket; server→client only (notifications, live dashboards, progress, LLM token streams) → SSE; updates are infrequent or infra is constrained → polling is honestly fine. Always handle the `close` event server-side — forgotten subscriptions on dead connections are a memory leak (Topic 85).

---

## 90. Web Workers & Rendering Performance

### Definition

The main thread runs your JS *and* rendering — block it >50ms and the page janks (Topic 21). Two complementary tools: **Web Workers** move CPU-heavy work to a real second thread (message-passing, no shared DOM), and **observer APIs** (`IntersectionObserver`, `ResizeObserver`) replace expensive scroll/resize polling with browser-pushed callbacks. Standard interview ground for frontend performance questions.

### Use case 1: Web Workers — true parallelism

```js
// worker.js — separate file, separate thread, NO DOM access:
self.onmessage = (e) => {
  const result = parseHugeCsv(e.data.csvText);     // heavy CPU work, off-thread
  self.postMessage({ rows: result });
};

// main.js:
const worker = new Worker("./worker.js");
worker.postMessage({ csvText });                   // data is structured-cloned over
worker.onmessage = (e) => {
  renderTable(e.data.rows);                        // UI stayed responsive throughout
};
worker.onerror = (err) => showBanner("Processing failed");
```

**Explanation:** Workers communicate only by message passing — data is copied via structured clone (Topic 5), so there's no shared mutable state and no locks (large binary data can be *transferred* zero-copy instead). Use them for parsing big files, image processing, search indexing, crypto. The interview distinction to nail: `async/await` handles *waiting* without blocking, but CPU-bound loops still block — only a worker actually gets computation off the main thread. (Node's `worker_threads`, Topic 93, is the server-side twin.)

### Use case 2: IntersectionObserver — visibility without scroll handlers

```js
// Lazy-load images / infinite scroll / "seen" analytics — one API:
const observer = new IntersectionObserver(
  (entries) => {
    for (const entry of entries) {
      if (!entry.isIntersecting) continue;
      const img = entry.target;
      img.src = img.dataset.src;             // load only when near the viewport
      observer.unobserve(img);               // done with this one
    }
  },
  { rootMargin: "200px" }                    // start 200px BEFORE it's visible
);

document.querySelectorAll("img[data-src]").forEach(img => observer.observe(img));
```

**Explanation:** The old way — a scroll listener calling `getBoundingClientRect` per element — runs your code (and forces layout) on every scroll tick; throttling (Topic 75) only softens it. The observer inverts control: the *browser* tracks visibility off-thread and calls you only on threshold crossings. `rootMargin` preloads ahead of the viewport for seamless infinite scroll. Companion APIs in the same shape: `ResizeObserver` (element size changes — replaces window-resize guessing) and `MutationObserver` (DOM changes). For images specifically, `loading="lazy"` now does the basic case in pure HTML — mention it; knowing when *not* to write JS also scores points.

---

**Next:** [Part 15 — Advanced Node.js](15-advanced-node.md) · **Back to:** [Table of Contents](README.md)
