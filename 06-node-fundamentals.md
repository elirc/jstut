# Part 6 — Node.js Fundamentals

Node.js runs JavaScript outside the browser: servers, CLIs, build tools, scripts. Same language, different host — instead of `document` and `fetch`-from-a-page, you get the file system, processes, raw networking, and an ecosystem of packages.

---

## 26. The Node Runtime & Module Systems (CommonJS vs ESM)

### Definition

Node executes JS with the V8 engine plus its own APIs (`fs`, `http`, `path`, ...). It supports two module systems: **CommonJS** (`require` / `module.exports` — the legacy default, still everywhere) and **ES Modules** (`import` / `export` — the standard, enabled via `.mjs` files or `"type": "module"` in `package.json`). Every fullstack engineer must read both fluently.

### Use case 1: the same module in both systems

```js
// ───── CommonJS: logger.cjs ─────
function log(msg) { console.log(`[app] ${msg}`); }
module.exports = { log };

// consumer:
const { log } = require("./logger.cjs");

// ───── ESM: logger.mjs (or .js with "type": "module") ─────
export function log(msg) { console.log(`[app] ${msg}`); }

// consumer:
import { log } from "./logger.mjs";
```

**Explanation:** Same idea, different syntax. Key behavioral differences: `require` is synchronous and can be called anywhere (even conditionally); `import` is static, hoisted, and analyzed before execution (enabling tree-shaking). ESM files can import CJS packages. CJS loads ESM with dynamic `import()`, and since Node 22.12 (and 20.19) plain `require()` also works for ES modules that have no top-level `await`. New projects should set `"type": "module"` and use ESM; you'll still `require` your way through older codebases.

### Use case 2: built-in modules and the `node:` prefix

```js
import { readFile } from "node:fs/promises";
import path from "node:path";
import os from "node:os";

console.log(os.platform(), os.cpus().length, "cores");
console.log(path.join(import.meta.dirname, "data", "config.json"));
```

**Explanation:** Node ships a standard library imported by name with the `node:` prefix (modern convention — makes it unambiguous that `fs` is the built-in, not an npm package). `import.meta.dirname` is the ESM replacement for CJS's `__dirname` — the directory of the current file, essential for building paths that work no matter where the process was launched from.

---

## 27. npm, `package.json` & Dependencies

### Definition

**npm** is Node's package manager and registry. `package.json` is the project manifest: metadata, dependencies, and runnable **scripts**. `package-lock.json` pins the exact resolved versions for reproducible installs. `node_modules/` holds the installed code (never commit it; always commit the lockfile).

### Use case 1: anatomy of a project

```jsonc
// package.json
{
  "name": "my-api",
  "type": "module",
  "scripts": {
    "dev": "node --watch src/server.js",
    "start": "node src/server.js",
    "test": "node --test"
  },
  "dependencies": { "express": "^5.1.0" },        // needed at runtime
  "devDependencies": { "eslint": "^9.0.0" }       // needed only to develop
}
```

```bash
npm install            # install everything from package.json
npm install express    # add a runtime dependency
npm install -D eslint  # add a dev-only dependency
npm run dev            # run a script
npm ci                 # clean install EXACTLY from the lockfile (use in CI)
```

**Explanation:** `dependencies` ship to production; `devDependencies` (linters, test tools, bundlers) don't. Scripts are the project's command palette — `npm run dev` works the same for every teammate regardless of what the script does internally. In CI and Docker builds, use `npm ci` so builds are byte-for-byte reproducible from the lockfile.

### Use case 2: semver — what `^1.2.3` actually means

```text
1.2.3
│ │ └─ patch: bug fixes              "1.2.3" → exactly this version
│ └─── minor: new features, compat   "~1.2.3" → patches only (1.2.x)
└───── major: BREAKING changes       "^1.2.3" → minor+patch (1.x.x) ← npm default
```

```bash
npm outdated           # what's behind?
npm audit              # known vulnerabilities in your tree
npx some-cli --help    # run a package's CLI without installing it globally
```

**Explanation:** `^` (the default) accepts non-breaking updates — which is why the lockfile matters: without it, two installs a week apart can get different code. A major version bump is a contract: expect breaking changes, read the changelog. `npx` runs CLI tools (scaffolders, one-off utilities) without polluting global installs.

---

## 28. `process`, Environment Variables & CLI Arguments

### Definition

The global `process` object represents the running Node process: environment variables (`process.env`), command-line arguments (`process.argv`), exit control (`process.exit`), and the standard streams. Environment variables are *the* mechanism for configuration that differs between machines — ports, database URLs, API keys — keeping secrets out of source code.

### Use case 1: config from the environment

```js
// config.js
export const config = {
  port: Number(process.env.PORT ?? 3000),
  dbUrl: process.env.DATABASE_URL,
  isProd: process.env.NODE_ENV === "production",
};

if (!config.dbUrl) {
  console.error("DATABASE_URL is required");
  process.exit(1);                    // non-zero = failure (scripts/CI check this)
}
```

```bash
# .env file (NEVER commit — add to .gitignore)
PORT=8080
DATABASE_URL=postgres://localhost/dev

# Node 20+ loads it natively:
node --env-file=.env src/server.js
```

**Explanation:** All `process.env` values are **strings** — convert numbers and booleans explicitly. Validate required config at startup and exit immediately if it's missing ("fail fast") rather than crashing mysteriously on the first request. The `.env` file pattern keeps local secrets out of git; production injects real values via the host (Docker, cloud config).

### Use case 2: a small CLI script

```js
// greet.js — run as: node greet.js Ada --shout
const [, , name, ...flags] = process.argv;   // [0]=node path, [1]=script path

if (!name) {
  console.error("Usage: node greet.js <name> [--shout]");
  process.exit(1);
}

let message = `Hello, ${name}!`;
if (flags.includes("--shout")) message = message.toUpperCase();
console.log(message);
```

**Explanation:** `process.argv` is the raw argument array — the first two entries are the node binary and script path, so real arguments start at index 2 (destructuring with two leading commas skips them). For anything beyond a flag or two, use `util.parseArgs` (built-in) or a library like `commander` — but plenty of useful team tooling is exactly this simple.

---

## 29. The File System (`fs/promises`) & `path`

### Definition

The `fs` module reads and writes files and directories. Always prefer the **promise-based** API (`node:fs/promises`) so file I/O composes with `async/await`. The `path` module builds and dissects file paths portably (Windows `\` vs POSIX `/`) — never concatenate paths with string `+`.

### Use case 1: read, write, and JSON files

```js
import { readFile, writeFile, mkdir } from "node:fs/promises";
import path from "node:path";

const file = path.join(import.meta.dirname, "data", "users.json");

// Read + parse (the everyday combo):
const users = JSON.parse(await readFile(file, "utf8"));

// Modify + write back (pretty-printed):
users.push({ id: 3, name: "Grace" });
await mkdir(path.dirname(file), { recursive: true });   // ensure dir exists
await writeFile(file, JSON.stringify(users, null, 2));
```

**Explanation:** `readFile(file, "utf8")` returns a string (omit the encoding and you get a `Buffer` — raw bytes). The read-parse-modify-stringify-write cycle is the standard pattern for JSON config and small data files. `mkdir` with `{ recursive: true }` is idempotent — it creates the whole chain and doesn't fail if it already exists.

### Use case 2: walking directories and handling missing files

```js
import { readdir, stat } from "node:fs/promises";

// List all .md files with sizes:
const entries = await readdir("./docs", { withFileTypes: true });
for (const entry of entries) {
  if (entry.isFile() && entry.name.endsWith(".md")) {
    const { size } = await stat(path.join("./docs", entry.name));
    console.log(`${entry.name}: ${(size / 1024).toFixed(1)} KB`);
  }
}

// Graceful "file might not exist":
async function loadCache(file) {
  try {
    return JSON.parse(await readFile(file, "utf8"));
  } catch (err) {
    if (err.code === "ENOENT") return {};    // missing file → empty cache, fine
    throw err;                                // anything else is a real problem
  }
}
```

**Explanation:** `withFileTypes: true` returns entries that know whether they're files or directories — no extra `stat` call just to check. Node errors carry a `code` (`ENOENT` = not found, `EACCES` = permission denied); checking the code lets you treat *expected* failures (cache miss) differently from real bugs — the Node version of Topic 20's "handle what you anticipated, re-throw the rest."

---

## 30. EventEmitter

### Definition

`EventEmitter` is Node's built-in publish/subscribe primitive: objects that **emit** named events and run any **listeners** registered for them. It's the browser's `addEventListener` idea (Topic 25) generalized — and the base class of half of Node's API: streams, servers, sockets, and processes are all emitters.

### Use case 1: decoupling with events

```js
import { EventEmitter } from "node:events";

const orders = new EventEmitter();

// Modules subscribe independently — none knows about the others:
orders.on("order:placed", (order) => sendConfirmationEmail(order));
orders.on("order:placed", (order) => updateInventory(order));
orders.once("order:placed", () => console.log("First order ever! 🎉"));  // runs once

// The order service just announces what happened:
function placeOrder(order) {
  saveToDb(order);
  orders.emit("order:placed", order);     // all listeners run, in order
}
```

**Explanation:** Without events, `placeOrder` would have to import and call the email module, the inventory module, the analytics module... Events invert that: it announces, others react. Adding a feature ("also notify Slack") means adding a listener — zero changes to `placeOrder`. `on` subscribes forever, `once` auto-unsubscribes after the first firing.

### Use case 2: recognizing emitters in Node's own API

```js
import { createServer } from "node:http";

const server = createServer();
server.on("request", (req, res) => res.end("hi"));   // every HTTP request is an event
server.on("error", (err) => console.error("Server error:", err));
server.listen(3000, () => console.log("listening"));

process.on("SIGINT", () => {              // Ctrl+C — clean shutdown
  server.close(() => process.exit(0));
});
```

**Explanation:** The HTTP server *is* an EventEmitter — `createServer(handler)` is just sugar for `.on("request", handler)`. One critical rule: an `"error"` event with **no listener crashes the process** — always attach error handlers on servers, streams, and sockets. The `SIGINT` listener shows graceful shutdown: stop accepting connections, finish in-flight work, then exit.

---

## 31. Buffers & Streams

### Definition

A **Buffer** is Node's container for raw binary data (bytes, not characters). A **Stream** processes data in chunks as it flows, rather than loading everything into memory: **Readable** (source), **Writable** (sink), **Transform** (modify in transit). Streams are how Node handles files, network traffic, and request/response bodies at scale — a 10 GB file copy uses a few KB of memory.

### Use case 1: why streams — memory

```js
import { readFile } from "node:fs/promises";
import { createReadStream, createWriteStream } from "node:fs";
import { pipeline } from "node:stream/promises";

// ❌ loads the ENTIRE file into memory — dies on huge files
const whole = await readFile("huge-log.txt", "utf8");

// ✅ streams it chunk by chunk, constant memory:
await pipeline(
  createReadStream("huge-log.txt"),
  createWriteStream("copy.txt")
);
```

**Explanation:** `readFile` is fine for config files; it's wrong for logs, uploads, exports, video. `pipeline` connects streams, handles **backpressure** (pausing the reader when the writer can't keep up), forwards errors, and cleans up — always use it instead of manually chaining `.pipe()`, which silently leaks on errors.

### Use case 2: transform streams — processing in transit

```js
import { createReadStream, createWriteStream } from "node:fs";
import { createGzip } from "node:zlib";
import { pipeline } from "node:stream/promises";

// Compress a file: read → gzip → write, all streaming
await pipeline(
  createReadStream("export.csv"),
  createGzip(),
  createWriteStream("export.csv.gz")
);

// Buffers — when you meet raw bytes:
const buf = Buffer.from("héllo", "utf8");
buf.length;              // 6 — bytes, not characters! (é is 2 bytes in UTF-8)
buf.toString("base64");  // "aMOpbGxv"
```

**Explanation:** Transform streams sit in the middle of a pipeline — compression, encryption, CSV parsing, line splitting. The Buffer example shows the byte/character distinction that matters for encodings, `Content-Length` headers, and base64 (file uploads, JWTs, data URLs). You mostly *consume* streams (HTTP bodies, S3 downloads) rather than build them, but recognizing the pattern is essential.

---

## 32. Building an HTTP Server (`node:http` → Express)

### Definition

Node's `http` module creates servers from a single function: `(request, response) => ...` runs for every incoming request. It's deliberately low-level — no routing, no body parsing. **Express** is the minimal de-facto framework layering those on. Understanding the raw layer first makes Express (and every other framework) make sense.

### Use case 1: the raw layer

```js
import { createServer } from "node:http";

const server = createServer((req, res) => {
  console.log(req.method, req.url);              // "GET /users?active=1"

  if (req.method === "GET" && req.url === "/health") {
    res.writeHead(200, { "Content-Type": "application/json" });
    res.end(JSON.stringify({ ok: true }));
    return;
  }
  res.writeHead(404).end("Not found");
});

server.listen(3000);
```

**Explanation:** One function, every request: inspect `req.method`/`req.url`, write a status + headers, `end()` with a body. Everything a web framework does — routing, params, JSON parsing — is convenience layered over exactly this. The single-threaded event loop (Topic 21) is why Node servers handle thousands of concurrent connections: each request's *waiting* (DB, disk) costs nothing.

### Use case 2: the same server in Express

```js
import express from "express";

const app = express();
app.use(express.json());                          // parse JSON bodies → req.body

app.get("/health", (req, res) => res.json({ ok: true }));

app.get("/users/:id", (req, res) => {             // route param
  res.json({ id: req.params.id, active: req.query.active === "1" });
});

app.post("/users", (req, res) => {
  const { name } = req.body;                      // thanks to express.json()
  if (!name) return res.status(400).json({ error: "name is required" });
  res.status(201).json({ id: 7, name });
});

app.listen(3000, () => console.log("http://localhost:3000"));
```

**Explanation:** Express maps `METHOD + path pattern` to handlers: `:id` becomes `req.params.id`, query strings land in `req.query`, and `express.json()` parses request bodies. Status codes carry meaning — `201` created, `400` bad input, `404` missing, `500` server fault — use them deliberately; clients and monitoring depend on them.

---

## 33. Express Middleware & REST API Structure

### Definition

**Middleware** are functions with the signature `(req, res, next)` that run in sequence for each request — each one can inspect/modify the request, end the response, or call `next()` to pass control onward. Logging, auth, body parsing, CORS, and error handling are all middleware. It's the HOF/pipeline idea (Topic 9) applied to HTTP.

### Use case 1: the middleware chain

```js
// Logger — runs for EVERY request:
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();                                    // forget this → request hangs forever
});

// Auth guard — protects everything registered after it:
function requireAuth(req, res, next) {
  const token = req.headers.authorization?.replace("Bearer ", "");
  if (!token) return res.status(401).json({ error: "Unauthorized" });
  req.user = verifyToken(token);             // attach for downstream handlers
  next();
}

app.get("/public", (req, res) => res.send("anyone"));
app.get("/account", requireAuth, (req, res) => res.json(req.user));  // per-route
```

**Explanation:** Requests flow through middleware in registration order until something responds. A middleware either ends the cycle (`res.status(401)...`) or calls `next()` — forgetting `next()` is the classic "my request hangs" bug. Attaching data to `req` (like `req.user`) is the standard way to pass context down the chain.

### Use case 2: routers and the error handler

```js
// routes/users.js — group related endpoints:
import { Router } from "express";
export const usersRouter = Router();
usersRouter.get("/", listUsers);
usersRouter.get("/:id", getUser);
usersRouter.post("/", createUser);

// server.js:
app.use("/api/users", usersRouter);          // mounts at a prefix

// THE error handler — four params, registered LAST:
app.use((err, req, res, next) => {
  console.error(err);
  const status = err.statusCode ?? 500;
  res.status(status).json({ error: status === 500 ? "Internal error" : err.message });
});
```

**Explanation:** Routers keep each resource's endpoints in their own file, mounted under a prefix — the standard project layout. The error-handling middleware is identified by its **four-parameter signature**: any `next(err)` or (in Express 5) a rejected async handler jumps straight to it, giving you one place to log and shape all error responses — never leak stack traces to clients on 500s.

---

## 34. Async Patterns & Error Handling in Node

### Definition

Everything from Part 5 (event loop, promises, `async/await`) applies in Node — plus server-specific stakes: an unhandled error can crash a process serving thousands of users. The patterns: promisified APIs everywhere, `try/catch` in handlers, fail-fast startup, graceful shutdown, and never blocking the event loop.

### Use case 1: async route handlers done right

```js
// Express 5 catches rejected async handlers automatically:
app.get("/users/:id", async (req, res) => {
  const user = await db.findUser(req.params.id);     // throws? → error middleware
  if (!user) return res.status(404).json({ error: "Not found" });
  res.json(user);
});

// Express 4 does NOT — you need a wrapper:
const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);

app.get("/legacy/:id", asyncHandler(async (req, res) => { /* ... */ }));
```

**Explanation:** In Express 4 (still very common), the router ignores the promise an `async` handler returns, so a rejection is never sent to your error middleware. The client never gets a response. On Node 15+ the rejection is also *unhandled*, and by default that terminates the whole process, dropping every other in-flight request (checked on Node 22.16 with a plain `http` server that calls an async handler the same way). The `asyncHandler` wrapper (a closure + HOF, Topics 8–9, in four lines of production code) routes rejections into `next(err)` and thus the error middleware. Know which Express you're on.

### Use case 2: don't block the loop; parallelize independent work

```js
app.get("/dashboard", async (req, res) => {
  // ✅ three independent queries, in parallel (Topic 23):
  const [user, orders, stats] = await Promise.all([
    db.getUser(req.user.id),
    db.getOrders(req.user.id),
    db.getStats(req.user.id),
  ]);
  res.json({ user, orders, stats });
});

// ❌ CPU-heavy sync work freezes EVERY request on the server:
// const report = generateHugePdfSync(data);
// ✅ offload it:
import { Worker } from "node:worker_threads";   // or a job queue (BullMQ, etc.)
```

**Explanation:** The single thread serves *all* users — one handler doing heavy synchronous work (PDF generation, image resizing, giant JSON parsing) stalls everyone, not just that request. I/O waits are free (that's Node's whole model); CPU work must move to worker threads or a background job queue. And inside any handler, independent awaits should be `Promise.all`-ed — latency is the sum of your slowest path, not your laziest code.

---

## 35. Scripts, Debugging & the Dev Workflow

### Definition

Day-to-day Node development runs on a small toolkit: `npm` scripts as the team's command interface, auto-restart on change (`node --watch`), the built-in debugger and test runner, and `console` techniques beyond `.log`.

### Use case 1: a productive dev loop

```jsonc
// package.json
"scripts": {
  "dev": "node --watch --env-file=.env src/server.js",
  "test": "node --test",
  "lint": "eslint ."
}
```

```js
// Built-in test runner (node --test finds *.test.js):
import { test } from "node:test";
import assert from "node:assert/strict";
import { clamp } from "../src/mathUtils.js";

test("clamp bounds values", () => {
  assert.equal(clamp(15, 0, 10), 10);
  assert.equal(clamp(-5, 0, 10), 0);
});
```

**Explanation:** `node --watch` restarts the server on every save (replacing the old `nodemon` dependency); `--env-file` loads local config. Modern Node includes a real test runner and assertions — zero dependencies needed for a solid test setup on small services. Whatever the stack, `npm run dev` / `npm test` should be all a new teammate needs to know.

### Use case 2: debugging beyond console.log

```js
console.table(users);                       // arrays of objects → readable table
console.time("query"); await db.query(sql); console.timeEnd("query");  // "query: 132ms"
console.dir(deepObj, { depth: null });      // print FULL nesting (default truncates)
console.error("stderr — separate stream, survives stdout piping");
```

```bash
node --inspect-brk src/server.js
# then open chrome://inspect (or VS Code "Attach") → real breakpoints,
# step-through, watch expressions — in your actual running server
```

**Explanation:** `console.table` and `console.time` solve half of everyday debugging on their own. For the other half, `--inspect-brk` pauses on the first line and attaches Chrome DevTools or VS Code to the live process — inspecting real request state beats sprinkling logs and re-running. Use `debugger;` statements as code-level breakpoints once attached.

---

**Next:** [Part 7 — TypeScript Fundamentals](07-typescript-fundamentals.md)
