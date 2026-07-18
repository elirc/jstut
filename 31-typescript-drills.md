# TypeScript Drills — Fundamentals Through Many Small Examples

Each drill: predict — does it compile? If yes, what's the inferred type? Then read the answer. The compiler is the answer key; paste any drill into the [TS Playground](https://www.typescriptlang.org/play) to argue with it.

---

## A. Inference & Annotations

**A1.**
```ts
const a = "hello";
let b = "hello";
```
**Types:** `a: "hello"` (literal — const can never change), `b: string` (let can be reassigned, so it *widens*). This widening rule explains half of TS's surprises.

**A2.**
```ts
const nums = [1, 2, 3];
const mixed = [1, "two"];
```
**Types:** `number[]` and `(string | number)[]`. Inference unions the element types. If you wanted a tuple — `[number, string]` — you must say so (or `as const`).

**A3.**
```ts
function add(a: number, b: number) { return a + b; }
const r = add(2, 3);
```
**Type of `r`:** `number` — return types are inferred. Annotate returns on *exported* functions anyway: it pins the public contract so an implementation change can't silently change your API.

**A4.**
```ts
function greet(name) { return `Hi ${name}`; }
```
**Compiles?** Under `strict`: error — `name` implicitly has type `any` (`noImplicitAny`). Parameters can't be inferred from thin air; boundaries need annotations.

**A5.**
```ts
let id: string | number = 7;
id = "abc";
id = true;
```
**Last line:** error — `boolean` isn't in the union. The first two are fine; a union variable can hold any member, nothing else.

---

## B. Object Types

**B1.**
```ts
interface User { id: number; name: string; nickname?: string }
const u: User = { id: 1, name: "Ada" };
const n: string = u.nickname;
```
**Last line:** error — `nickname` is `string | undefined`; you can't assign a maybe to a definitely. Fix: `u.nickname ?? "none"` or check first. Optional means *the absence is part of the type*.

**B2.**
```ts
interface Point { readonly x: number; y: number }
const p: Point = { x: 1, y: 2 };
p.y = 5;
p.x = 5;
```
**`p.y = 5` compiles; `p.x = 5` errors** — `readonly` blocks reassignment of that property. (Compile-time only: no runtime freeze.)

**B3.**
```ts
const u = { id: 1, name: "Ada", role: "admin" };
function show(user: { id: number; name: string }) {}
show(u);
show({ id: 1, name: "Ada", role: "admin" });
```
**First call compiles; second errors.** Structural typing accepts `u` (it has *at least* the required shape) — but a *fresh object literal* gets excess-property checking, catching probable typos. Knowing this asymmetry saves an afternoon.

**B4.**
```ts
type Id = string;
type Handler = (e: Error) => void;
interface Animal { name: string }
interface Animal { legs: number }
const a: Animal = { name: "cat", legs: 4 };
```
**All compiles.** `type` aliases anything (primitives, functions); duplicate `interface` declarations *merge* (one reason libraries use interfaces — consumers can augment them, Topic 45's `declare global`).

---

## C. Unions, Literals, Narrowing

**C1.**
```ts
type Status = "pending" | "paid" | "shipped";
let s: Status = "paid";
s = "payed";
```
**Last line:** error — `"payed"` isn't in the union. The typo dies at compile time instead of in production. This is the case for literal unions over loose `string`s.

**C2.**
```ts
function fmt(x: string | number) {
  x.toFixed(2);
  if (typeof x === "number") return x.toFixed(2);
  return x.toUpperCase();
}
```
**Line 2 errors** (`toFixed` doesn't exist on `string`); the rest compiles — inside the `typeof` check, `x` *is* `number`; after the early return, it can only be `string`. The compiler follows your control flow.

**C3.**
```ts
function len(x: string | string[] | null) {
  if (x === null) return 0;
  if (Array.isArray(x)) return x.length;
  return x.length;          // what is x here?
}
```
**Compiles; final `x` is `string`.** Each check eliminates a member — null first, then arrays, leaving string. Narrowing is elimination.

**C4.**
```ts
type Result =
  | { ok: true;  data: string }
  | { ok: false; error: string };

function handle(r: Result) {
  console.log(r.data);
  if (r.ok) console.log(r.data);
  else console.log(r.error);
}
```
**Line 1 of the body errors** — `data` only exists on the `ok: true` member. After checking the discriminant (`r.ok`), each branch knows its exact shape. *The* pattern: tag your variants, switch on the tag.

**C5.**
```ts
type Shape = { kind: "circle"; r: number } | { kind: "square"; side: number };

function area(s: Shape): number {
  switch (s.kind) {
    case "circle": return Math.PI * s.r ** 2;
    case "square": return s.side ** 2;
    default: {
      const never: never = s;
      return never;
    }
  }
}
```
**Compiles — until** someone adds `{ kind: "triangle"; ... }` to `Shape`, when the `never` assignment errors in *this* function, pointing at the unhandled case. The exhaustiveness tripwire; install it in every closed switch.

**C6.**
```ts
function isUser(x: unknown): x is { id: number } {
  return typeof x === "object" && x !== null && "id" in x;
}
const data: unknown = JSON.parse('{"id": 5}');
if (isUser(data)) console.log(data.id);
```
**Compiles.** A custom guard (`x is T`) teaches the compiler your runtime check — after the `if`, `data` is the asserted type. This is the manual version of what Zod does at scale.

---

## D. Functions

**D1.**
```ts
const fns: Array<(n: number) => number> = [
  n => n * 2,
  n => n.toFixed(2),
];
```
**Second entry errors** — it returns `string`, the array demands `number`-returning functions. Note the parameters needed no annotation: *contextual typing* flows from the array's type into the lambdas.

**D2.**
```ts
function log(msg: string, level: "info" | "warn" = "info"): void {
  console.log(`[${level}] ${msg}`);
}
log("hi");
log("hi", "error");
```
**Second call errors** — `"error"` not in the union. Defaults make parameters optional *and* keep them typed.

**D3.**
```ts
type Cmp<T> = (a: T, b: T) => number;
const byLen: Cmp<string> = (a, b) => a.length - b.length;
["bb", "a", "ccc"].sort(byLen);
```
**Compiles** — naming function types (`Cmp<T>`) documents intent and reuses cleanly; `a`/`b` infer as `string` from the alias.

**D4.**
```ts
async function f(): Promise<number> { return 42; }
const n: number = f();
```
**Errors** — `f()` is a `Promise<number>`, not a `number`. The annotation forces every caller to `await` — TS catching the forgot-to-await bug as a type error.

---

## E. Generics

**E1.**
```ts
function first<T>(arr: T[]): T | undefined { return arr[0]; }
const a = first([1, 2, 3]);
const b = first(["x", "y"]);
```
**Types:** `a: number | undefined`, `b: string | undefined`. One implementation, `T` inferred per call — the type flows through. (`| undefined` because empty arrays exist; honesty built in.)

**E2.**
```ts
function getProp<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
const user = { id: 1, name: "Ada" };
const x = getProp(user, "name");
const y = getProp(user, "email");
```
**`x: string`; the `y` line errors** — `"email"` isn't a key of `user`. `K extends keyof T` ties the second argument to the first's keys: autocomplete, typo-checking, and a precise return type (`T[K]`) from one constraint.

**E3.**
```ts
function merge<T extends object, U extends object>(a: T, b: U): T & U {
  return { ...a, ...b };
}
const m = merge({ id: 1 }, { name: "Ada" });
m.id; m.name; m.email;
```
**`m.email` errors**; the rest compiles — the intersection `T & U` carries both shapes through.

**E4.**
```ts
function pointless<T>(x: T): void { console.log(x); }
```
**Compiles, but a smell** — `T` appears once, connecting nothing. `unknown` says the same with less ceremony. A type parameter earns its keep by *linking* positions.

---

## F. Utility Types & keyof/typeof

**F1.**
```ts
interface User { id: number; name: string; password: string }
type Patch = Partial<Omit<User, "id">>;
const p1: Patch = { name: "Grace" };
const p2: Patch = { id: 2 };
```
**`p1` compiles; `p2` errors** — `id` was omitted before everything went optional. Read inside-out: drop `id`, then relax the rest. The PATCH-body type.

**F2.**
```ts
type Public = Omit<User, "password">;
const pub: Public = { id: 1, name: "Ada" };
```
**Compiles** — derived from `User`, so when `User` gains a field, `Public` follows automatically. Derive, don't duplicate.

**F3.**
```ts
type Role = "admin" | "viewer";
const perms: Record<Role, string[]> = { admin: ["read", "write"] };
```
**Errors** — `viewer` is missing. `Record` over a literal union demands exhaustiveness: add a role, the compiler lists every site needing an entry.

**F4.**
```ts
const config = { port: 3000, host: "localhost" } as const;
type Config = typeof config;
type Key = keyof Config;
let k: Key = "port";
k = "url";
```
**Last line errors** — `Key` is `"port" | "host"`, derived from the *value*. `typeof` + `keyof` makes runtime constants the single source of truth for types.

**F5.**
```ts
const ROLES = ["admin", "editor"] as const;
type Role2 = (typeof ROLES)[number];
```
**`Role2` = `"admin" | "editor"`.** Index a readonly tuple by `number` and you get the union of its elements — the array-to-union idiom. Without `as const`, `ROLES` is `string[]` and `Role2` collapses to `string`.

---

## G. any / unknown / assertions

**G1.**
```ts
const a: any = "hello";
a.toFixed(2);
const u: unknown = "hello";
u.toUpperCase();
```
**`a.toFixed(2)` compiles** (and crashes at runtime); **`u.toUpperCase()` errors.** That's the entire difference: `any` disables checking, `unknown` demands narrowing first. Boundaries take `unknown`.

**G2.**
```ts
try { risky(); } catch (e) {
  console.log(e.message);
  if (e instanceof Error) console.log(e.message);
}
```
**First log errors** — `e` is `unknown` (anything can be thrown). The `instanceof` check narrows it. Burn this shape in: it's every catch block you'll write.

**G3.**
```ts
const el = document.querySelector("#email") as HTMLInputElement;
el.value;
const u2 = {} as User;
u2.name.length;
```
**Both compile.** The first assertion is *reasonable* (you wrote the HTML; TS can't see it). The second is a lie — `{}` has no `name`, and `.length` will crash. Assertions don't create data; they silence the only thing that would have warned you.

**G4.**
```ts
const input: string | null = document.title || null;
const len1 = input!.length;
const len2 = input?.length ?? 0;
```
**Both compile.** `!` *asserts* non-null (crash if wrong); `?.`+`??` *handles* null. Prefer handling; reserve `!` for invariants you can defend in review.

---

## H. as const / satisfies / narrowing recap

**H1.**
```ts
const req1 = { method: "POST" };
const req2 = { method: "POST" } as const;
fetch("/x", { method: req1.method });
declare function only(method: "GET" | "POST"): void;
only(req1.method);
only(req2.method);
```
**`only(req1.method)` errors** — `req1.method` widened to `string`. `as const` kept `req2.method` as `"POST"`. When a literal must *stay* literal, freeze it.

**H2.**
```ts
type Theme = Record<string, string | number>;
const t1: Theme = { pad: 8, color: "#fff" };
const t2 = { pad: 8, color: "#fff" } satisfies Theme;
t1.pad.toFixed(0);
t2.pad.toFixed(0);
```
**`t1.pad.toFixed` errors** (annotation widened `pad` to `string | number`); **`t2.pad.toFixed` compiles** (satisfies checked the shape but kept `pad: number`). Check without widening — that's the whole pitch.

**H3.**
```ts
function setVolume(v: number | "max") {
  if (v === "max") return setRaw(100);
  return setRaw(v);          // type of v?
}
```
**`v: number`** in the last line — comparing against the literal eliminated it. Narrowing works on literal unions mixed with primitives too.

---

## Scorecard

Misses in: A/B → reread Topics 36–37 · C → 38–39 · D → 40 · E → 41 · F → 42 · G → 43/45 · H → 99.
The single highest-value redo: **C4, C5, F5, G1** — discriminated unions, the never tripwire, array→union, and any-vs-unknown are the four ideas the rest of TypeScript hangs on.
