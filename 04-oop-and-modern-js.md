# Part 4 — OOP & Modern JavaScript

---

## 16. Prototypes & Prototypal Inheritance

### Definition

JavaScript objects inherit directly from **other objects** via an internal link called the prototype. When you read a property that an object doesn't have, the engine walks up the **prototype chain** until it finds it (or hits `null`). This is how `[].map` works even though your array doesn't define `map` — it's found on `Array.prototype`. Classes (Topic 17) are syntax over this same mechanism, so understanding it explains what classes *actually do*.

### Use case 1: seeing the chain

```js
const arr = [1, 2, 3];

arr.map;                                  // ƒ — not on arr itself...
Object.getPrototypeOf(arr) === Array.prototype;   // true — found here
Object.getPrototypeOf(Array.prototype) === Object.prototype; // true — chain continues

arr.hasOwnProperty(0);    // true  — index 0 is arr's OWN property
arr.hasOwnProperty("map"); // false — map is INHERITED
```

**Explanation:** `arr → Array.prototype → Object.prototype → null` is the lookup path. One `map` function exists in memory, shared by every array — inheritance here is *delegation* (live lookup), not copying. `hasOwnProperty` distinguishes an object's own properties from inherited ones.

### Use case 2: shared methods via constructor functions (pre-class JS)

```js
function Dog(name) {
  this.name = name;                      // own property, per instance
}
Dog.prototype.bark = function () {       // shared — ONE function for all dogs
  return `${this.name} says woof`;
};

const rex = new Dog("Rex");
const fido = new Dog("Fido");
rex.bark();                              // "Rex says woof"
rex.bark === fido.bark;                  // true — the same function object
```

**Explanation:** `new Dog("Rex")` creates an object whose prototype is `Dog.prototype`, then runs the constructor with `this` bound to it. Methods go on the prototype so a thousand instances share one function instead of carrying a thousand copies. You'll see this pattern throughout older codebases and library source — it's exactly what `class` compiles down to conceptually.

### Use case 3: prototypes without constructors

```js
const canSpeak = {
  speak() { return `${this.name} speaks`; },
};

const alien = Object.create(canSpeak);   // new object, prototype = canSpeak
alien.name = "Zorp";
alien.speak();                           // "Zorp speaks"

// Patching a prototype affects ALL objects that delegate to it (use sparingly!):
canSpeak.shout = function () { return this.speak().toUpperCase(); };
alien.shout();                           // "ZORP SPEAKS"
```

**Explanation:** `Object.create(proto)` builds the delegation link directly — no constructor, no class. The live nature of the chain (adding `shout` later instantly works on existing objects) is powerful and dangerous; modifying *built-in* prototypes ("monkey-patching" `Array.prototype` etc.) is considered harmful in application code.

---

## 17. Classes

### Definition

ES2015 `class` syntax provides a familiar way to define constructor + prototype methods: constructors, instance fields, methods, getters/setters, `static` members, private fields (`#`), and single inheritance via `extends`/`super`. Under the hood it's prototypes (Topic 16) — but the syntax is cleaner and now standard for OOP-style JS.

### Use case 1: a complete class

```js
class BankAccount {
  #balance = 0;                          // private field — invisible outside
  static bankName = "JSBank";            // on the class, not instances

  constructor(owner, initial = 0) {
    this.owner = owner;
    this.#balance = initial;
  }

  deposit(amount) {
    if (amount <= 0) throw new Error("Deposit must be positive");
    this.#balance += amount;
    return this;                         // returning this enables chaining
  }

  get balance() {                        // getter — read like a property
    return this.#balance;
  }
}

const acct = new BankAccount("Ada", 100);
acct.deposit(50).deposit(25);            // chaining via `return this`
acct.balance;                            // 175 — getter, no parentheses
// acct.#balance;                        // ❌ SyntaxError — truly private
BankAccount.bankName;                    // "JSBank" — static, via the class
```

**Explanation:** `#balance` is enforced privacy (not convention like the old `_balance`). The getter exposes a read-only computed view. `static` members belong to the class itself — good for constants and factory helpers. Returning `this` from mutators enables fluent chaining.

### Use case 2: inheritance with `extends` / `super`

```js
class Shape {
  constructor(name) { this.name = name; }
  describe() { return `${this.name} with area ${this.area().toFixed(1)}`; }
  area() { throw new Error("Subclass must implement area()"); }
}

class Circle extends Shape {
  constructor(radius) {
    super("circle");                     // MUST call super() before using this
    this.radius = radius;
  }
  area() { return Math.PI * this.radius ** 2; }   // override
}

new Circle(2).describe();                // "circle with area 12.6"
new Circle(2) instanceof Shape;          // true
```

**Explanation:** `extends` wires up the prototype chain; `super()` runs the parent constructor (mandatory in a subclass constructor before touching `this`). `describe` lives on `Shape` but calls `this.area()`, which resolves to the *subclass* override — polymorphism via the prototype chain. The throwing base method simulates an abstract method.

### Use case 3: knowing when NOT to use a class

```js
// A class with one method and no real state...
class Formatter {
  format(d) { return d.toISOString().slice(0, 10); }
}
const f = new Formatter();
f.format(new Date());

// ...is just a function wearing a costume:
const formatDate = (d) => d.toISOString().slice(0, 10);
formatDate(new Date());

// And private state often needs only a closure (Topic 8):
const makeIdGen = () => { let n = 0; return () => ++n; };
```

**Explanation:** JavaScript is multi-paradigm; classes are one tool, not the default. Use a class when you have *many instances combining state + behavior* (game entities, models, custom errors). For stateless utilities use plain functions; for a single piece of encapsulated state, a closure is lighter. Idiomatic JS codebases are mostly functions with occasional classes — not Java.

---

## 18. Modules (`import` / `export`)

### Definition

ES Modules (ESM) are JavaScript's built-in system for splitting code across files. Each file is a module with its own scope; it explicitly **exports** what it offers and **imports** what it needs. Browsers load them with `<script type="module">`; Node supports them natively (`.mjs` or `"type": "module"` in `package.json`). You'll also encounter the older CommonJS system (`require`/`module.exports`) in Node code.

### Use case 1: named exports — the workhorse

```js
// ───── mathUtils.js ─────
export const TAU = Math.PI * 2;
export function clamp(value, min, max) {
  return Math.min(Math.max(value, min), max);
}
const helper = () => {};            // NOT exported — private to this module

// ───── app.js ─────
import { clamp, TAU } from "./mathUtils.js";
import { clamp as clampNumber } from "./mathUtils.js";   // rename on import
import * as math from "./mathUtils.js";                   // namespace import

clamp(15, 0, 10);     // 10
math.TAU;             // 6.283...
```

**Explanation:** Named exports make a module's public API explicit and greppable; anything unexported is genuinely private (modules finally killed the IIFE, Topic 7). Imports are *live read-only bindings*, not copies, and editors can autocomplete and refactor them reliably — prefer named exports for almost everything.

### Use case 2: default exports

```js
// ───── Button.js ───── (one main thing per file)
export default function Button({ label }) {
  return `<button>${label}</button>`;
}

// ───── app.js ─────
import Button from "./Button.js";         // no braces; any name you like
import MyButton from "./Button.js";       // same thing — name is caller's choice
```

**Explanation:** A default export says "this file *is* this one thing" — common for React components, classes, and config objects. Because the importer picks the name, typos won't be caught — one reason many teams standardize on named exports only. A file can have both one default and many named exports.

### Use case 3: re-exports and dynamic imports

```js
// ───── utils/index.js ───── (a "barrel" file)
export { clamp, TAU } from "./mathUtils.js";
export { formatDate } from "./dateUtils.js";
// consumers: import { clamp, formatDate } from "./utils/index.js";

// Dynamic import — load code on demand, returns a Promise:
async function openEditor() {
  const { Editor } = await import("./heavyEditor.js");  // fetched only NOW
  new Editor().mount();
}
```

**Explanation:** Barrel files give a folder a single clean entry point. Dynamic `import()` loads a module lazily at runtime — the foundation of code-splitting: don't make users download the heavy editor/chart/admin code until they actually click the thing that needs it. Note it returns a Promise, which is why `await` appears (Topic 23).

---

## 19. Iterators, Generators & Modern Iteration

### Definition

The **iteration protocol** is a contract: any object with a `[Symbol.iterator]` method that returns `{ next() → { value, done } }` is *iterable* and works with `for...of`, spread, and destructuring. Arrays, strings, Maps, and Sets are iterable built-ins. **Generators** (`function*` + `yield`) are the easy way to write custom iterators: functions that can pause and resume, producing values lazily.

### Use case 1: choosing the right loop

```js
const items = ["a", "b", "c"];

for (const item of items) { }            // for...of → VALUES of an iterable ✅
for (const [i, item] of items.entries()) { }  // need the index too

const obj = { x: 1, y: 2 };
for (const key in obj) { }               // for...in → KEYS of an object
                                          // (includes inherited keys — prefer:)
for (const [k, v] of Object.entries(obj)) { }  // ✅ cleaner for objects

const m = new Map([["a", 1], ["b", 2]]);
for (const [key, val] of m) { }          // Maps iterate as [key, value] pairs
```

**Explanation:** Memorize the distinction: `for...of` = values of an *iterable*; `for...in` = keys of an *object* (with inherited-key surprises — most linters discourage it). `for...of` supports `break`/`continue`/`await`, which `forEach` does not — that's when to choose the loop over the method.

### Use case 2: generators — lazy sequences

```js
function* idGenerator() {
  let id = 1;
  while (true) yield id++;               // infinite — but lazy, so it's fine
}

const ids = idGenerator();
ids.next().value;    // 1
ids.next().value;    // 2 — paused at yield, resumed on demand

function* take(n, iterable) {            // generators compose
  for (const item of iterable) {
    if (n-- <= 0) return;
    yield item;
  }
}
[...take(3, idGenerator())];             // [1, 2, 3] — spread consumes it
```

**Explanation:** `yield` pauses the function, handing out a value; `next()` resumes it exactly where it stopped, local state intact. Values are produced *only when requested* — so an infinite sequence is harmless. This laziness suits pagination, streams, and pipelines that shouldn't materialize everything in memory.

### Use case 3: making your own objects iterable

```js
class Playlist {
  #songs = [];
  add(song) { this.#songs.push(song); return this; }

  *[Symbol.iterator]() {                 // generator AS the iterator method
    yield* this.#songs;                  // yield* delegates to another iterable
  }
}

const list = new Playlist().add("Intro").add("Outro");

for (const song of list) console.log(song);  // works!
const [firstSong] = list;                     // destructuring works!
[...list];                                    // spread works! ["Intro", "Outro"]
```

**Explanation:** Implementing `[Symbol.iterator]` (easiest as a generator) plugs your class into the *entire* language: `for...of`, spread, destructuring, `Array.from`, `new Set(...)` all just work. This is the protocol that makes built-ins feel native — and your types can join it in four lines.

---

## 20. Error Handling

### Definition

JavaScript signals failure by **throwing** an `Error` (or subclass), which unwinds the stack until a `try...catch` handles it — otherwise it crashes the program/logs to console. `finally` runs regardless of outcome (cleanup). Async code rejects promises instead of throwing synchronously, but `async/await` unifies both under `try/catch` (Topic 23).

### Use case 1: throw, catch, finally

```js
function parseConfig(text) {
  if (!text) throw new Error("Config is empty");   // always throw Error objects,
  return JSON.parse(text);                          // never strings — you want .stack
}

let connection;
try {
  connection = openConnection();
  const config = parseConfig(connection.read());
  apply(config);
} catch (err) {
  console.error("Failed to load config:", err.message);
  applyDefaults();                                   // graceful degradation
} finally {
  connection?.close();                               // runs on success AND failure
}
```

**Explanation:** `try` wraps the risky section; `catch` receives the thrown error and decides how to recover (fallback, retry, re-throw, report); `finally` guarantees cleanup — closing connections, hiding spinners, releasing locks — no matter which path executed. Note `JSON.parse` is the everyday thrower: any external text can be malformed.

### Use case 2: custom error classes

```js
class ValidationError extends Error {
  constructor(field, message) {
    super(message);
    this.name = "ValidationError";
    this.field = field;                  // attach structured context
  }
}

function saveUser(user) {
  if (!user.email?.includes("@")) {
    throw new ValidationError("email", "Invalid email address");
  }
  // ...
}

try {
  saveUser({ email: "nope" });
} catch (err) {
  if (err instanceof ValidationError) {
    showFieldError(err.field, err.message);   // expected — handle precisely
  } else {
    throw err;                                // unexpected — DON'T swallow it
  }
}
```

**Explanation:** Subclassing `Error` lets handlers distinguish error *kinds* with `instanceof` and carry structured data (`field`). The catch block shows the golden rule: handle the errors you anticipated, **re-throw the rest**. A `catch` that silently swallows everything turns bugs into mysteries.

### Use case 3: errors in async code

```js
async function fetchUser(id) {
  try {
    const res = await fetch(`/api/users/${id}`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);  // fetch does NOT throw on 404!
    return await res.json();
  } catch (err) {
    console.error("fetchUser failed:", err);
    return null;                          // or rethrow — but decide consciously
  }
}

// Promise-style equivalent:
fetchUser(1)
  .then(user => render(user))
  .catch(err => showErrorToast(err));     // .catch handles the whole chain

// Last-resort global handler (log to your error tracker):
window.addEventListener("unhandledrejection", (e) => reportError(e.reason));
```

**Explanation:** Inside `async` functions, `await` converts promise rejections into throwable errors, so plain `try/catch` works. Two production essentials: `fetch` only rejects on *network* failure — HTTP error statuses must be checked manually via `res.ok` — and every promise chain needs a `.catch` (or enclosing try/catch), with a global `unhandledrejection` listener as the safety net.

---

**Next:** [Part 5 — Asynchronous JavaScript & the Browser](05-async-and-browser.md)
