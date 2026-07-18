# JavaScript Drills — Fundamentals Through Many Small Examples

Each drill is tiny: read the code, **predict the output**, then check the answer and the why. Do them in order — they build. Wrong guesses are the valuable ones; re-do those drills tomorrow.

---

## A. Variables, Types & Coercion

**A1.**
```js
const x = { count: 1 };
x.count = 2;
console.log(x.count);
```
**Output:** `2` — `const` locks the *binding* (you can't write `x = ...`), not the object's contents. Mutation through a const reference is legal.

**A2.**
```js
let a = "5";
console.log(a + 1);
console.log(a - 1);
```
**Output:** `"51"` then `4`. `+` with a string concatenates; `-` has no string meaning, so it coerces to numbers. This asymmetry is why you convert explicitly (`Number(a)`) at the boundary instead of trusting operators.

**A3.**
```js
console.log(0 == "");
console.log(0 == "0");
console.log("" == "0");
```
**Output:** `true`, `true`, `false`. Coercion isn't even transitive — the definitive argument for `===`, which would say `false` three times for three different types.

**A4.**
```js
console.log(typeof null, typeof [], typeof undefined);
console.log(Array.isArray([]));
```
**Output:** `object object undefined`, then `true`. Two lessons: `typeof null` is a historic bug (check with `=== null`), and arrays are objects to `typeof` (check with `Array.isArray`).

**A5.**
```js
console.log(Boolean("false"), Boolean([]), Boolean(0), Boolean(""));
```
**Output:** `true true false false`. Only 8 values are falsy; `"false"` is a non-empty string (truthy) and `[]` is an object (truthy). Memorize the falsy list: `false 0 -0 0n "" null undefined NaN`.

**A6.**
```js
const volume = 0;
console.log(volume || 50);
console.log(volume ?? 50);
```
**Output:** `50` then `0`. `||` falls back on any falsy value — wrongly replacing a legitimate `0`. `??` falls back only on `null`/`undefined`. Defaults almost always want `??`.

**A7.**
```js
const user = { profile: null };
console.log(user.profile?.name);
console.log(user.settings?.theme ?? "dark");
```
**Output:** `undefined` then `"dark"`. `?.` stops at the first null/undefined and yields `undefined` instead of throwing; `??` then supplies the default. This pair replaces chains of `&&` guards.

**A8.**
```js
console.log(NaN === NaN);
console.log([..."héllo"].length, "héllo".length);
```
**Output:** `false`, then `5 5`. `NaN` equals nothing, including itself — use `Number.isNaN()`. (The string spread shows both count characters here; byte length is a different story you'll meet with Buffers.)

---

## B. Value vs Reference

**B1.**
```js
const a = [1, 2];
const b = a;
b.push(3);
console.log(a);
```
**Output:** `[1, 2, 3]` — assignment copied the *reference*; one array, two names.

**B2.**
```js
const a = [1, 2];
const b = [...a];
b.push(3);
console.log(a, b);
```
**Output:** `[1, 2] [1, 2, 3]` — spread built a *new* array. This is the immutable-update reflex.

**B3.**
```js
const o1 = { tags: ["x"] };
const o2 = { ...o1 };
o2.tags.push("y");
console.log(o1.tags);
```
**Output:** `["x", "y"]` — spread is **shallow**: `o2` is new, but `o2.tags` is the *same array* as `o1.tags`. Deep independence needs `structuredClone(o1)` or a new object at each changed level.

**B4.**
```js
function rename(user) {
  user.name = "Grace";
}
function replace(user) {
  user = { name: "Grace" };
}
const u = { name: "Ada" };
rename(u); console.log(u.name);
replace(u); console.log(u.name);
```
**Output:** `Grace` then `Grace` (unchanged by `replace`). Mutating through the parameter affects the caller's object; *reassigning* the parameter just points the local name elsewhere. This is the single most useful distinction in the language.

**B5.**
```js
console.log([1, 2] === [1, 2]);
console.log("ab" === "ab");
```
**Output:** `false true`. Object equality is identity (two different arrays); primitives compare by value. Structural comparison requires your own `deepEqual` or a library.

---

## C. Functions, Scope & Closures

**C1.**
```js
console.log(square(4));
function square(n) { return n * n; }
```
**Output:** `16` — function *declarations* are hoisted whole. (A `const square = ...` expression would throw here.)

**C2.**
```js
const make = () => {
  let n = 0;
  return () => ++n;
};
const inc1 = make();
const inc2 = make();
console.log(inc1(), inc1(), inc2());
```
**Output:** `1 2 1`. Each `make()` call creates a fresh scope; each returned function closes over *its own* `n`. Closures = per-instance private state without classes.

**C3.**
```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log("var", i));
for (let j = 0; j < 3; j++) setTimeout(() => console.log("let", j));
```
**Output:** `var 3` ×3, then `let 0`, `let 1`, `let 2`. All `var` callbacks share one function-scoped `i` (already 3 when they run); `let` creates a per-iteration binding. The classic.

**C4.**
```js
const add = (a) => (b) => a + b;
const add10 = add(10);
console.log(add10(5), add(1)(2));
```
**Output:** `15 3`. `add(10)` returns a function that *remembers* `a = 10` — currying is just closures wearing a hat.

**C5.**
```js
function counter() {
  let count = 0;
  return { inc: () => ++count, get: () => count };
}
const c = counter();
c.inc(); c.inc();
console.log(c.get(), c.count);
```
**Output:** `2 undefined`. The two methods share one closed-over `count`; nothing outside can reach it except through them — encapsulation, free.

**C6.**
```js
let mode = "A";
const report = () => `mode is ${mode}`;
mode = "B";
console.log(report());
```
**Output:** `mode is B`. Closures capture *variables*, not values-at-creation. The function reads `mode` when it *runs*.

---

## D. `this`

**D1.**
```js
const obj = {
  name: "box",
  label() { return this.name; },
};
console.log(obj.label());
const f = obj.label;
console.log(typeof f, (() => { try { return f(); } catch { return "threw"; } })());
```
**Output:** `box`, then `function threw` (strict mode). `obj.label()` → `this` is `obj` (left of the dot). Detached `f()` has no dot — `this` is undefined. Same function, different call sites, different `this`.

**D2.**
```js
const timer = {
  name: "t1",
  startBad() { setTimeout(function () { console.log(this?.name); }, 0); },
  startGood() { setTimeout(() => console.log(this.name), 0); },
};
timer.startBad();   // ?
timer.startGood();  // ?
```
**Output:** `undefined` then `t1`. The regular callback gets its own (wrong) `this`; the arrow inherits `this` from `startGood`, where it was the timer. Arrows-as-callbacks is the standard fix.

**D3.**
```js
const obj = { n: 1, get: () => this?.n };
console.log(obj.get());
```
**Output:** `undefined`. Arrow *as a method* is the mirror-image mistake: it ignores the calling object and inherits module-level `this`. Methods → shorthand syntax; callbacks → arrows.

**D4.**
```js
function who() { return this?.name; }
const bound = who.bind({ name: "Ada" });
console.log(bound(), bound.call({ name: "Grace" }));
```
**Output:** `Ada Ada`. `bind` is permanent — later `call` can't re-bind.

---

## E. Arrays: map / filter / reduce and friends

**E1.**
```js
const ns = [1, 2, 3, 4];
console.log(ns.map(n => n * 2));
console.log(ns.filter(n => n % 2));
console.log(ns.reduce((s, n) => s + n, 0));
console.log(ns);
```
**Output:** `[2,4,6,8]`, `[1,3]`, `10`, `[1,2,3,4]`. Three different questions (transform / keep / collapse), and none of them touched the original.

**E2.**
```js
const r = [1, 2, 3].map(n => { n * 2; });
console.log(r);
```
**Output:** `[undefined, undefined, undefined]`. Braces need an explicit `return`. Either `n => n * 2` (implicit) or `{ return n * 2; }`.

**E3.**
```js
console.log([10, 9, 100].sort());
console.log([10, 9, 100].sort((a, b) => a - b));
```
**Output:** `[10, 100, 9]` then `[9, 10, 100]`. Default sort is *lexicographic* — always pass a numeric comparator for numbers.

**E4.**
```js
const people = [{ n: "A", age: 30 }, { n: "B", age: 25 }];
const sorted = people.sort((a, b) => a.age - b.age);
console.log(people[0].n, sorted === people);
```
**Output:** `B true`. `sort` mutates *in place* and returns the same array — use `toSorted` when the original must survive (React state!).

**E5.**
```js
const orders = [
  { id: 1, total: 50,  paid: true },
  { id: 2, total: 30,  paid: false },
  { id: 3, total: 120, paid: true },
];
const sum = orders.filter(o => o.paid).reduce((s, o) => s + o.total, 0);
console.log(sum);
```
**Output:** `170`. Chains read as a sentence: "paid orders, summed." This shape is half of all business code.

**E6.**
```js
console.log([1, 2, 3].find(n => n > 1));
console.log([1, 2, 3].findIndex(n => n > 9));
console.log([1, 2, 3].some(n => n > 2), [1, 2, 3].every(n => n > 0));
```
**Output:** `2`, `-1`, `true true`. `find` returns the *element* (or undefined); `findIndex` returns `-1` on miss; `some`/`every` answer any/all questions without manual flags.

**E7.**
```js
const grouped = [3, 1, 4, 1, 5].reduce((g, n) => {
  const k = n % 2 ? "odd" : "even";
  (g[k] ??= []).push(n);
  return g;
}, {});
console.log(grouped);
```
**Output:** `{ odd: [3, 1, 1, 5], even: [4] }`. Reduce building an object = grouping. `??=` initializes the bucket on first sight. (Native `Object.groupBy` does this too.)

**E8.**
```js
const dedup = [...new Set([1, 2, 2, 3, 3, 3])];
console.log(dedup);
```
**Output:** `[1, 2, 3]`. Set keeps uniques; spread turns it back into an array. The one-line dedupe idiom.

---

## F. Objects, Destructuring, Spread/Rest

**F1.**
```js
const key = "score";
const obj = { [key]: 10, key: 20 };
console.log(obj.score, obj.key);
```
**Output:** `10 20`. `[key]` computes the property name from the variable; bare `key` is the literal name.

**F2.**
```js
const { a, b = 5, c: renamed } = { a: 1, c: 3 };
console.log(a, b, renamed);
```
**Output:** `1 5 3`. Pick by name, default when missing (`b`), rename on the way out (`c → renamed`). Three features, one line.

**F3.**
```js
const [first, , third = 99] = [10, 20];
console.log(first, third);
```
**Output:** `10 99`. Arrays destructure by position; the hole skips index 1; index 2 is absent so the default applies.

**F4.**
```js
function connect({ host, port = 5432, ...rest }) {
  console.log(host, port, rest);
}
connect({ host: "db", user: "ada", ssl: true });
```
**Output:** `db 5432 { user: "ada", ssl: true }`. Destructured parameters = named arguments with defaults; rest gathers what you didn't name. Self-documenting call sites.

**F5.**
```js
const { password, ...safe } = { id: 1, name: "Ada", password: "pw" };
console.log(safe);
```
**Output:** `{ id: 1, name: "Ada" }`. Destructure-out-and-rest is the standard "omit a field" pattern (stripping secrets before sending to a client).

**F6.**
```js
const defaults = { theme: "dark", size: 14 };
const prefs = { size: 18 };
console.log({ ...defaults, ...prefs });
console.log({ ...prefs, ...defaults });
```
**Output:** `{ theme: "dark", size: 18 }` then `{ size: 14, theme: "dark" }`. **Later spread wins.** Defaults first, overrides second — get the order wrong and the defaults clobber the user.

**F7.**
```js
function sum(...nums) { return nums.reduce((s, n) => s + n, 0); }
const args = [1, 2, 3];
console.log(sum(...args), Math.max(...args));
```
**Output:** `6 3`. Same `...`, two roles: in the signature it *packs* (rest); at the call site it *unpacks* (spread).

---

## G. JSON

**G1.**
```js
const s = JSON.stringify({ a: 1, f: () => {}, u: undefined, d: new Date(0) });
console.log(s);
```
**Output:** `{"a":1,"d":"1970-01-01T00:00:00.000Z"}`. Functions and `undefined` vanish; Dates become *strings* (and stay strings after parse — the classic round-trip bug).

**G2.**
```js
const copy = JSON.parse(JSON.stringify({ set: new Set([1]), n: NaN }));
console.log(copy);
```
**Output:** `{ set: {}, n: null }`. JSON has six types; everything else mangles. For *copying*, use `structuredClone`; JSON is for *transport*.

**G3.**
```js
try { JSON.parse("{bad json}"); } catch (e) { console.log(e.constructor.name); }
```
**Output:** `SyntaxError`. Any text you didn't produce can be malformed — parse inside try/catch at boundaries.

---

## H. Async: Promises, await, ordering

**H1.**
```js
console.log(1);
setTimeout(() => console.log(4));
Promise.resolve().then(() => console.log(3));
console.log(2);
```
**Output:** `1 2 3 4`. Sync first, then *all* microtasks (`.then`), then one macrotask (timer). The ordering drill — repeat until automatic.

**H2.**
```js
async function f() {
  console.log("a");
  await null;
  console.log("c");
}
f();
console.log("b");
```
**Output:** `a b c`. Everything before the first `await` is synchronous; the rest becomes a microtask. `await` splits the function.

**H3.**
```js
const p = fetch("/api/x").then(r => r.json());
console.log(p instanceof Promise);
```
**Output:** `true`. A `.then` chain *is* a promise — the data exists only after `await p` (or inside the callback). Logging `p` directly shows `Promise { <pending> }`.

**H4.**
```js
function delay(ms, v) { return new Promise(r => setTimeout(() => r(v), ms)); }

async function seq() {
  const a = await delay(100, "a");
  const b = await delay(100, "b");
  return [a, b];
}
async function par() {
  const [a, b] = await Promise.all([delay(100, "a"), delay(100, "b")]);
  return [a, b];
}
// seq takes ~200ms, par takes ~100ms — same result.
```
**Why:** each `await` suspends until done; sequential awaits on independent work serialize it. Start both, await together. The most common real-world async performance bug.

**H5.**
```js
Promise.reject(new Error("boom"))
  .then(() => console.log("then"))
  .catch(e => console.log("caught:", e.message))
  .finally(() => console.log("finally"));
```
**Output:** `caught: boom` then `finally`. A rejection skips `then`s until a `catch`; `finally` runs either way.

**H6.**
```js
async function risky() { throw new Error("nope"); }
async function main() {
  try { await risky(); }
  catch (e) { console.log("handled:", e.message); }
}
main();
```
**Output:** `handled: nope`. `await` converts rejections into throwables — async error handling is just try/catch once you await.

**H7.**
```js
const r = await Promise.allSettled([
  Promise.resolve(1),
  Promise.reject(new Error("x")),
]);
console.log(r.map(x => x.status));
```
**Output:** `["fulfilled", "rejected"]`. `allSettled` never rejects — use it when partial failure is acceptable; `all` would have thrown at the first rejection.

**H8.**
```js
const res = await fetch("/definitely-missing-404");
console.log(res.ok, res.status);
```
**Output:** `false 404` — and **no exception**. `fetch` rejects only on network failure; HTTP errors are "successful" responses you must check via `res.ok`.

---

## I. Loops & Iteration

**I1.**
```js
const obj = { a: 1, b: 2 };
for (const k in obj) console.log("in:", k);
for (const [k, v] of Object.entries(obj)) console.log("of:", k, v);
```
**Output:** `in: a`, `in: b`, then `of: a 1`, `of: b 2`. `for...in` walks keys (including inherited — avoid); `entries` + `for...of` is the clean object loop.

**I2.**
```js
for (const ch of "hey") console.log(ch);
const m = new Map([["x", 1]]);
for (const [k, v] of m) console.log(k, v);
```
**Output:** `h e y`, then `x 1`. `for...of` works on any *iterable* — strings, Maps, Sets, NodeLists — yielding values (pairs, for Maps).

**I3.**
```js
const out = [];
[1, 2, 3].forEach(n => { if (n === 2) return; out.push(n); });
console.log(out);
```
**Output:** `[1, 3]`. `return` in `forEach` is `continue`, not `break` — `forEach` cannot break. Need `break`/`await`? Use `for...of`.

---

## Scorecard

Count your wrong predictions per section. Anything with 2+ misses → reread the matching part:
A → [Part 1](01-core-language.md) · B → Topic 5 · C → Topics 6–8 · D → Topic 10 · E → Topic 12 · F → Topics 11/13/14 · G → Topic 15 · H → [Part 5](05-async-and-browser.md) · I → Topic 19.

Then come back in two days and redo only the missed drills — spaced repetition is the cheapest upgrade in learning.
