# Part 13 — Advanced OOP & Modern JavaScript

Companion to [Part 4](04-oop-and-modern-js.md). Design-level material: how to structure behavior sharing, errors, and modules at scale — plus the memory model questions that come up in senior interviews.

---

## 81. Composition over Inheritance & Mixins

### Definition

Deep class hierarchies are brittle: a `FlyingSwimmingDuck extends SwimmingBird extends Bird extends Animal` chain forces every capability into one rigid tree. **Composition** builds objects from small capabilities instead — either by *containing* collaborators ("has-a") or by mixing in behavior objects. "Composition over inheritance — explain and demonstrate" is a staple design interview question.

### Use case 1: the hierarchy problem, solved with capability objects

```js
// ❌ inheritance: where does RobotDog go? It walks but doesn't eat...
// class Animal { eat() {} }  class Dog extends Animal { walk() {} bark() {} }

// ✅ capabilities as factory functions returning behavior:
const canWalk = (state) => ({ walk: () => `${state.name} walks` });
const canBark = (state) => ({ bark: () => `${state.name} barks` });
const canEat  = (state) => ({ eat:  () => { state.energy += 10; } });

function createDog(name) {
  const state = { name, energy: 100 };
  return { ...canWalk(state), ...canBark(state), ...canEat(state) };
}
function createRobotDog(name) {
  const state = { name, energy: Infinity };
  return { ...canWalk(state), ...canBark(state) };   // no eat — no problem
}

createDog("Rex").bark();        // "Rex barks"
```

**Explanation:** Each capability is independent and closes over shared `state` (Topic 8); objects are assembled from exactly the behaviors they need — no tree to contort. New combinations (a robot dog that walks and barks but doesn't eat) cost nothing; in an inheritance tree they force restructuring. This factory-composition style is idiomatic JS; React's hooks (Topic 54) apply the same philosophy to components.

### Use case 2: mixins onto classes (when you're committed to classes)

```js
const Serializable = (Base) => class extends Base {
  toJSON() { return { ...this }; }
};
const Timestamped = (Base) => class extends Base {
  constructor(...args) { super(...args); this.createdAt = new Date(); }
};

class Model { constructor(id) { this.id = id; } }

class User extends Serializable(Timestamped(Model)) {
  constructor(id, name) { super(id); this.name = name; }
}

const u = new User(1, "Ada");
u.createdAt;       // mixin behavior
u.toJSON();        // mixin behavior — single inheritance, multiple capabilities
```

**Explanation:** JS has single inheritance only, so "class mixins" are functions taking a base class and returning an extended one — `Serializable(Timestamped(Model))` chains them into one prototype chain. This is the established pattern when a class-based codebase needs cross-cutting capabilities (seen in Lit, older TypeScript codebases). Still, prefer plain composition ("has-a": `this.logger = logger`) where possible — it's simpler and explicit dependencies beat inherited ones.

---

## 82. Symbols & Well-Known Symbols

### Definition

A **Symbol** is a primitive guaranteed unique: `Symbol("desc") !== Symbol("desc")`. Used as property keys, symbols never collide with string keys and stay out of normal enumeration — ideal for metadata and library internals. **Well-known symbols** (`Symbol.iterator`, `Symbol.asyncIterator`, `Symbol.toPrimitive`, `Symbol.hasInstance`) are hooks the *language itself* consults, letting your objects customize built-in behavior.

### Use case 1: collision-proof, semi-hidden keys

```js
const CACHE = Symbol("cache");

function withCache(obj) {
  obj[CACHE] = new Map();          // can never clash with the user's own keys
  return obj;
}

const user = withCache({ name: "Ada", cache: "their own 'cache' key — no conflict" });
Object.keys(user);                 // ["name", "cache"] — symbol is invisible
JSON.stringify(user);              // symbol key omitted too
user[CACHE];                       // accessible only with the symbol itself
```

**Explanation:** String keys on objects you don't own risk collisions and leak into iteration/serialization; symbol keys do neither. Libraries use this for internal state on user objects (React's `$$typeof`, ORM dirty-tracking). Not true privacy (`Object.getOwnPropertySymbols` reveals them) — for hard privacy use `#fields` (Topic 17) or closures; symbols are about *non-collision and non-interference*.

### Use case 2: well-known symbols — hooking language behavior

```js
class Money {
  constructor(cents) { this.cents = cents; }

  [Symbol.toPrimitive](hint) {            // controls coercion (Topic 2!)
    if (hint === "number") return this.cents;
    return `$${(this.cents / 100).toFixed(2)}`;
  }
}
const m = new Money(1999);
`${m}`;          // "$19.99"  (string hint)
m + 1;           // 2000      (number hint)

// Symbol.iterator — already seen in Topic 19 — is the same mechanism:
// implement it and for...of / spread just work.
```

**Explanation:** Well-known symbols are the protocol layer of JS: the engine looks for `Symbol.iterator` when you `for...of`, `Symbol.toPrimitive` when coercing, `Symbol.asyncIterator` for `for await`. Implementing them plugs your types into native syntax. For interviews, the connection to make: Topic 19's iterability isn't a special feature — it's one instance of this general "objects customize language behavior via symbol-keyed methods" design.

---

## 83. Advanced Error Patterns

### Definition

Beyond try/catch basics (Topic 20): **`Error.cause`** chains a low-level error inside a high-level one, preserving the full story; **`AggregateError`** carries multiple failures (thrown by `Promise.any`); and the **Result/either pattern** returns errors as values instead of throwing — increasingly common in TS codebases for *expected* failures.

### Use case 1: wrapping with `cause` — context without losing the original

```js
async function loadUserSettings(userId) {
  try {
    return await db.query("SELECT ...", [userId]);
  } catch (err) {
    // ❌ throw new Error("Settings failed")   — original stack/details LOST
    // ✅ wrap, preserving the cause:
    throw new Error(`Failed to load settings for user ${userId}`, { cause: err });
  }
}

try {
  await loadUserSettings(42);
} catch (err) {
  console.error(err.message);          // high-level story
  console.error(err.cause);            // the original DB error, stack intact
}
```

**Explanation:** Each layer should add *its* context (which user? which operation?) without destroying the underlying error — `cause` (ES2022) standardizes the chain. Error reporting tools walk it, giving you "settings load failed → because query timeout → because connection pool exhausted" instead of just the top line. Wrap-and-rethrow with cause at layer boundaries; log once at the top.

### Use case 2: errors as values — the Result pattern

```js
// For EXPECTED failures, return instead of throw:
async function safeFetchJson(url) {
  try {
    const res = await fetch(url);
    if (!res.ok) return { ok: false, error: `HTTP ${res.status}` };
    return { ok: true, data: await res.json() };
  } catch (err) {
    return { ok: false, error: err.message };
  }
}

const result = await safeFetchJson("/api/users");
if (!result.ok) {
  showBanner(result.error);            // handling is impossible to forget…
} else {
  render(result.data);                 // …and data only exists on success
}
```

**Explanation:** Exceptions suit *unexpected* failures; for failures that are part of normal flow (validation, not-found, user input), a discriminated-union result (Topic 39 again — `{ ok: true, data } | { ok: false, error }`) makes handling explicit and type-checked: TypeScript won't let you touch `result.data` without checking `result.ok`. This is Rust's `Result`/Go's `err` convention arriving in TS codebases. Rule of thumb: throw for bugs and broken invariants; return results for anticipated outcomes.

---

## 84. Module System Internals: Circular Dependencies & Tree Shaking

### Definition

Two module-system behaviors bite at scale. **Circular dependencies** — A imports B imports A — don't error, but one side sees a *partially initialized* module. **Tree shaking** is bundlers removing unexported/unused code — it works only when imports are static and side-effect-free, which is why import style affects bundle size.

### Use case 1: diagnosing a circular dependency

```js
// a.js
import { b } from "./b.js";
export const a = "A";
console.log("a.js sees:", b);

// b.js
import { a } from "./a.js";          // cycle! a.js hasn't finished running yet
export const b = "B";
console.log("b.js sees:", a);        // undefined ← the symptom

// Typical real-world version: models importing each other
// user.js:  import { Order } from "./order.js";   class User { getOrders() {...} }
// order.js: import { User } from "./user.js";     class Order { getUser() {...} }
```

**Explanation:** ESM handles cycles by giving one module a *live but not-yet-initialized* binding — so you see `undefined` (or a ReferenceError in the TDZ) at module-evaluation time, but the value works later inside functions (by call time, both modules finished). Symptoms: "X is undefined" only at startup, or only depending on import order. Fixes: extract the shared piece into a third module both import; or defer the access into a function body; or invert the dependency. Lint tooling (`import/no-cycle`, `madge`) finds cycles before they find you.

### Use case 2: import style and bundle size

```js
// ❌ default/namespace import of a big library — may drag in everything:
import _ from "lodash";
_.debounce(fn, 300);

// ✅ named imports from an ESM build — tree-shakeable:
import { debounce } from "lodash-es";

// ❌ barrel files can defeat shaking too:
// utils/index.js re-exports 40 modules → importing one may evaluate all 40
import { tinyHelper } from "./utils";          // potentially heavy
import { tinyHelper } from "./utils/tinyHelper.js";  // ✅ direct — always cheap
```

**Explanation:** Tree shaking requires the bundler to *prove* code is unused — possible with static named ESM imports, impossible with CommonJS or dynamic property access. Barrel files (Topic 18) trade convenience for risk: importing one name can execute every re-exported module's top-level code (and its side effects). Practical habits: prefer named imports, keep module top-levels side-effect-free, and check what's actually shipping with a bundle analyzer before optimizing anything else.

---

## 85. Memory Management & Common Leaks

### Definition

JS memory is garbage-collected: the GC frees objects that are no longer *reachable* from roots (globals, the current stack, active closures, the DOM). Leaks therefore aren't "forgotten frees" — they're **accidental reachability**: something still holds a reference to data you're done with. "How would you find/fix a memory leak?" is a standard senior interview question.

### Use case 1: the four classic leaks

```js
// 1. Forgotten timers/listeners holding closures:
function startPolling(component) {
  setInterval(() => component.refresh(), 5000);   // ❌ holds component FOREVER
}
// ✅ keep the id; clearInterval on teardown (the cleanup discipline of Topic 51)

// 2. Listeners on long-lived targets:
window.addEventListener("resize", heavyHandler);  // ❌ outlives the widget
// ✅ removeEventListener on destroy — or AbortController:
const ctl = new AbortController();
window.addEventListener("resize", heavyHandler, { signal: ctl.signal });
// teardown: ctl.abort()  — removes every listener registered with this signal

// 3. Unbounded module-level caches:
const cache = new Map();                          // ❌ grows for process lifetime
// ✅ bound it (LRU eviction) or key objects via WeakMap (Topic 66)

// 4. Detached DOM nodes kept alive by JS references:
let saved = document.querySelector("#big-table");
document.body.innerHTML = "";                     // table gone from page…
// …but `saved` still pins the whole subtree in memory. ✅ saved = null
```

**Explanation:** Every leak is the same story: a long-lived thing (the window, a module-level Map, an interval) referencing a should-be-short-lived thing. The closure connection matters — a callback closes over *everything it mentions* (Topic 8), so an innocent-looking listener can pin a huge component tree. The `AbortController`-for-listeners trick is the modern bulk-cleanup pattern, the same API as fetch cancellation (Topic 24).

### Use case 2: finding leaks with DevTools

```text
Chrome DevTools → Memory tab — the standard workflow:

1. Perform the suspect action once (open + close the modal) — warm-up.
2. Take heap snapshot A.
3. Repeat the action 5–10 times.
4. Take heap snapshot B.
5. Compare B to A ("Objects allocated between A and B"):
   growing counts of your component/class names = the leak.
6. Click an instance → "Retainers" shows the reference chain
   keeping it alive — that chain ends at your bug.

Quick signal without snapshots: Performance monitor → JS heap size
sawtooth that trends upward across GCs = something's accumulating.
```

**Explanation:** The snapshot-diff workflow is the answer interviewers want — not "I'd look at the code." The *retainer chain* is the key skill: it names exactly which listener, timer, or cache is holding the object. In Node, the same applies via `node --inspect` + Chrome DevTools, with the usual suspects being module-level caches and listeners on long-lived emitters (Topic 30 — `EventEmitter` warns at 11+ listeners for exactly this reason).

---

**Next:** [Part 14 — Advanced Async & Browser](14-advanced-async-and-browser.md) · **Back to:** [Table of Contents](README.md)
