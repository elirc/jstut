# Part 7 — TypeScript Fundamentals

TypeScript is JavaScript plus a static type system: you annotate (or let the compiler infer) the shape of your data, and the compiler catches whole classes of bugs before the code runs. All JavaScript from Parts 1–6 is valid TypeScript — TS adds a layer, it doesn't replace anything. Types are erased at compile time; the runtime behavior is plain JS.

---

## 36. Type Annotations & Inference

### Definition

A **type annotation** (`: type`) declares what a variable, parameter, or return value may hold; the compiler rejects code that violates it. **Inference** means TypeScript figures out most types itself from the values you assign — good TS code annotates the *boundaries* (function signatures, API data) and lets inference handle the middle.

### Use case 1: annotations where they matter, inference where they don't

```ts
// ✅ annotate function boundaries — they're your contracts:
function applyDiscount(price: number, percent: number): number {
  return price * (1 - percent / 100);
}

// ✅ let inference do the rest:
const sale = applyDiscount(80, 25);   // inferred: number
const name = "Ada";                   // inferred: string
const tags = ["a", "b"];              // inferred: string[]

applyDiscount("80", 25);              // ❌ compile error: string is not number
name.toUpperCsae();                   // ❌ compile error: typo caught instantly
```

**Explanation:** The payoff is immediate: typos, wrong argument types, and wrong argument *order* become red squiggles instead of runtime bugs. Don't annotate what inference already knows (`const n: number = 5` is noise) — annotate parameters and exported function returns, where the type is a promise to other code.

### Use case 2: arrays, optionals, and `null` honesty

```ts
const scores: number[] = [];
scores.push(95);
scores.push("oops");                  // ❌ caught

function findUser(id: number): User | undefined {   // honest: might not find one
  return users.find(u => u.id === id);
}

const u = findUser(42);
u.name;                               // ❌ error: u is possibly undefined
if (u) u.name;                        // ✅ checked first — TS now knows it's a User
u?.name;                              // ✅ or optional chaining (Topic 3)
```

**Explanation:** With `strictNullChecks` on (it should always be on — Topic 44), `null`/`undefined` must appear in the type to be allowed in the value. The compiler then *forces* you to handle the missing case before using the value — eliminating "cannot read property of undefined", the most common JS runtime crash, as a class of bug.

---

## 37. Object Types: `interface` & `type` Aliases

### Definition

`interface` and `type` both name the shape of an object: which properties exist, their types, which are optional (`?`) or read-only (`readonly`). They're interchangeable for most object shapes; `type` additionally names unions, intersections, and other non-object types, while `interface` supports declaration merging and reads slightly better for OO-style hierarchies. Pick one as your team default (commonly: `interface` for object shapes, `type` for everything else) and don't agonize.

### Use case 1: modeling a domain object

```ts
interface User {
  id: number;
  name: string;
  email: string;
  nickname?: string;            // optional — may be absent
  readonly createdAt: Date;     // can't be reassigned after creation
}

const ada: User = {
  id: 1,
  name: "Ada",
  email: "ada@example.com",
  createdAt: new Date(),
};                              // nickname omitted — fine, it's optional

ada.createdAt = new Date();     // ❌ readonly
ada.role = "admin";             // ❌ Property 'role' does not exist on type 'User'
```

**Explanation:** Once `User` exists, every function that takes or returns one is checked against it, and editors autocomplete its fields everywhere. `?` makes the property's type `string | undefined` — callers must handle the absence. Defining interfaces for your core domain objects is the single highest-leverage TS habit.

### Use case 2: composing types

```ts
interface Timestamps {
  createdAt: Date;
  updatedAt: Date;
}

interface Post extends Timestamps {           // interface inheritance
  title: string;
  body: string;
}

type Point = { x: number; y: number };
type Point3D = Point & { z: number };          // intersection — type's equivalent

type UserId = number;                          // alias a primitive for readability
type Handler = (req: Request) => Response;     // alias a function type
```

**Explanation:** `extends` and `&` both build bigger shapes from smaller ones — share `Timestamps` across every persisted entity instead of repeating two fields in twenty interfaces. `type` also names function signatures and primitives, which `interface` can't; `type Handler = ...` makes higher-order code far more readable.

---

## 38. Union Types, Literal Types & Narrowing

### Definition

A **union** (`A | B`) means "one of these types." A **literal type** is a specific value used as a type (`"pending"`, `404`, `true`); unions of literals model enumerations: `type Status = "pending" | "active" | "banned"`. **Narrowing** is how you use a union: runtime checks (`typeof`, `===`, `in`, `instanceof`) that TypeScript understands, refining the type inside each branch.

### Use case 1: literal unions instead of magic strings

```ts
type OrderStatus = "pending" | "paid" | "shipped" | "cancelled";

function advance(status: OrderStatus): OrderStatus {
  if (status === "pending") return "paid";
  if (status === "paid") return "shipped";
  return status;
}

advance("paid");      // ✅ — and your editor autocompletes the options
advance("payed");     // ❌ compile error — typo caught
```

**Explanation:** In plain JS, `"payed"` would flow silently through the system until something downstream misbehaved. A literal union makes the set of legal values part of the contract — typos die at compile time, autocomplete shows valid options, and renaming a status refactors safely. Prefer literal unions over TS `enum` (they're simpler and just strings at runtime).

### Use case 2: narrowing with `typeof` and `in`

```ts
function formatId(id: string | number): string {
  if (typeof id === "string") {
    return id.toUpperCase();      // here id IS a string — string methods allowed
  }
  return id.toFixed(0);           // here it can only be number
}

type Cat = { meow: () => void };
type Dog = { bark: () => void };
function speak(pet: Cat | Dog) {
  if ("meow" in pet) pet.meow();  // `in` check narrows by property
  else pet.bark();
}
```

**Explanation:** TypeScript follows your control flow: after `typeof id === "string"`, the `string` branch *knows* it has a string. This is the heart of TS — runtime checks and compile-time types working together. You write the same defensive checks good JS already had; TS just verifies you didn't miss one.

---

## 39. Discriminated Unions — Modeling States

### Definition

A **discriminated union** is a union of object types that share one literal-typed property (the **discriminant**, conventionally `type`, `kind`, or `status`). Checking that one property narrows to the exact member — making illegal state combinations *unrepresentable*. This is the most important TS modeling pattern.

### Use case 1: async UI state without impossible combinations

```ts
type FetchState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }          // data EXISTS only on success
  | { status: "error"; error: string };     // error EXISTS only on error

function render(state: FetchState<User[]>) {
  switch (state.status) {
    case "idle":    return "Click to load";
    case "loading": return "Spinner...";
    case "success": return state.data.map(u => u.name).join(", ");  // data is safe here
    case "error":   return `Failed: ${state.error}`;
  }
}
```

**Explanation:** The naive version — `{ loading: boolean; data?: T; error?: string }` — allows nonsense like `loading: true` *with* an error, and forces `data!` assertions everywhere. The discriminated union allows only the four real states, and `state.data` simply doesn't exist (compile error) outside the `success` branch. Model states this way and a whole category of UI bugs disappears.

### Use case 2: exhaustiveness — the compiler catches forgotten cases

```ts
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "rect"; w: number; h: number };

function area(shape: Shape): number {
  switch (shape.kind) {
    case "circle": return Math.PI * shape.radius ** 2;
    case "rect":   return shape.w * shape.h;
    default: {
      const _exhaustive: never = shape;     // ❌ errors if any kind is unhandled
      throw new Error(`Unknown shape: ${_exhaustive}`);
    }
  }
}
// Later, someone adds { kind: "triangle"; ... } to Shape:
// → area() INSTANTLY fails to compile until the new case is handled.
```

**Explanation:** `never` is the type of "impossible" — if every case is handled, `shape` in `default` is `never` and the assignment type-checks. Add a new union member and every switch missing it breaks the build, pointing at exactly the code to update. This turns "grep the codebase and hope" refactors into compiler-guided checklists.

---

## 40. Typing Functions

### Definition

Function types specify parameter types, return type, optional/default parameters, and rest parameters. Callbacks get function-type annotations (`(item: T) => boolean`). TypeScript checks both *definitions* (your implementation honors the signature) and *call sites* (callers pass the right things).

### Use case 1: full signatures, optionals, defaults

```ts
function paginate(
  items: string[],
  page: number,
  perPage: number = 10,                       // default → optional for callers
  filter?: (item: string) => boolean,         // optional callback
): { results: string[]; total: number } {
  const filtered = filter ? items.filter(filter) : items;
  const start = (page - 1) * perPage;
  return { results: filtered.slice(start, start + perPage), total: filtered.length };
}

paginate(allItems, 1);
paginate(allItems, 2, 25, s => s.startsWith("A"));
```

**Explanation:** The signature documents and enforces the whole contract — a reader (or your editor's tooltip) knows exactly how to call it without opening the body. The return type annotation on exported functions is worth writing explicitly: it stops implementation changes from silently changing your public API.

### Use case 2: function types as named contracts; `void` and `async`

```ts
type Comparator<T> = (a: T, b: T) => number;
type Listener = (event: string) => void;          // void: return value is ignored

const byPrice: Comparator<Product> = (a, b) => a.price - b.price;
products.sort(byPrice);

async function loadUser(id: number): Promise<User> {   // async ⇒ always Promise<...>
  const res = await fetch(`/api/users/${id}`);
  return res.json() as Promise<User>;                  // see Topic 45 for safer options
}
```

**Explanation:** Naming function types (`Comparator<T>`) makes HOF-heavy code self-documenting and reusable. `void` means "caller won't use the return value." `async` functions must declare `Promise<T>` — and the compiler then enforces `await`/`.then` at every call site, catching the classic "forgot to await" bug as a type error.

---

## 41. Generics

### Definition

**Generics** are type parameters — placeholders (`<T>`) that let one function, type, or class work over many types *without losing type information*. Where `any` throws type safety away, a generic carries the caller's type through: `firstOf(users)` returns `User | undefined`, `firstOf(nums)` returns `number | undefined`, from one implementation.

### Use case 1: generic functions

```ts
function firstOf<T>(arr: T[]): T | undefined {
  return arr[0];
}

const u = firstOf(users);     // T inferred as User → u: User | undefined
const n = firstOf([1, 2, 3]); // T inferred as number

// Compare the alternatives:
// firstOf(arr: any[]): any          → result is any, type safety gone
// one function per type             → copy-paste hell
```

**Explanation:** You rarely *specify* `<T>` at the call site — TypeScript infers it from the argument. The generic preserves the link between input and output types, so everything downstream of `firstOf(users)` still knows it's dealing with `User`. This "type flows through" property is what generics are *for*.

### Use case 2: generic constraints and generic types

```ts
// Constraint: T must have an id — so we can use it:
function indexById<T extends { id: number }>(items: T[]): Map<number, T> {
  return new Map(items.map(item => [item.id, item]));
}
indexById(users);            // ✅ users have ids
indexById(["a", "b"]);       // ❌ strings don't satisfy { id: number }

// Generic interfaces — typed wrappers:
interface ApiResponse<T> {
  data: T;
  status: number;
  errors: string[];
}
const res: ApiResponse<User[]> = await getJson("/api/users");
res.data[0].name;            // fully typed all the way down
```

**Explanation:** `extends` constrains what `T` may be, letting the implementation rely on certain members while staying generic over everything else. Generic interfaces (`ApiResponse<T>`, `FetchState<T>` from Topic 39, `Promise<T>`, `Map<K, V>`) are how libraries stay reusable *and* type-safe — and you'll write your own the first time two API wrappers differ only in their payload type.

---

## 42. Utility Types

### Definition

TypeScript ships built-in **utility types** that transform existing types: `Partial<T>` (all optional), `Required<T>`, `Pick<T, K>` / `Omit<T, K>` (subset of keys), `Readonly<T>`, `Record<K, V>` (object map), `ReturnType<F>`, `Awaited<T>`. They let you *derive* related types from one source of truth instead of maintaining near-duplicates by hand.

### Use case 1: derive, don't duplicate

```ts
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
}

type UserUpdate = Partial<Omit<User, "id">>;   // any subset of fields, except id
type PublicUser = Omit<User, "password">;       // safe to send to clients
type UserPreview = Pick<User, "id" | "name">;   // just what a list view needs

function updateUser(id: number, changes: UserUpdate) { /* ... */ }
updateUser(1, { name: "Grace" });               // ✅ partial is the point
updateUser(1, { id: 999 });                     // ❌ id was omitted — can't change it
```

**Explanation:** Without utilities you'd hand-write `UserUpdate`, `PublicUser`, and `UserPreview` — and they'd drift the first time `User` changes. Derived types update automatically: add a field to `User` and every `Omit`/`Pick`/`Partial` view follows. PATCH endpoints (`Partial`), response shaping (`Omit<_, "password">`), and list DTOs (`Pick`) are the everyday uses.

### Use case 2: `Record` and extracting types from values

```ts
type Role = "admin" | "editor" | "viewer";
const permissions: Record<Role, string[]> = {
  admin: ["read", "write", "delete"],
  editor: ["read", "write"],
  viewer: ["read"],
  // forget a role, or typo one → ❌ compile error
};

// keyof / typeof — types FROM values:
const config = { port: 3000, host: "localhost", debug: false };
type Config = typeof config;            // { port: number; host: string; debug: boolean }
type ConfigKey = keyof Config;          // "port" | "host" | "debug"

function getSetting<K extends ConfigKey>(key: K): Config[K] {
  return config[key];
}
getSetting("port");                     // typed as number
getSetting("hots");                     // ❌ typo caught
```

**Explanation:** `Record<Role, string[]>` guarantees the object covers *every* role with the right value type — add a role to the union and the compiler demands its entry. `typeof` (type-level) and `keyof` derive types from runtime values, so constants defined once stay the single source of truth. `getSetting` combines them: a lookup function whose return type depends on which key you pass.

---

## 43. `any` vs `unknown` vs `never` & Type Assertions

### Definition

`any` opts out of type checking entirely (it spreads — anything touching `any` becomes unchecked). `unknown` is the safe top type: it accepts any value but allows **no** operations until you narrow it. `never` is the empty type — "this can't happen" (exhaustiveness checks, functions that always throw). A **type assertion** (`value as T`) overrides the compiler's knowledge with yours — a tool to minimize, not a habit.

### Use case 1: `unknown` at trust boundaries

```ts
function handleMessage(raw: string) {
  const msg: unknown = JSON.parse(raw);    // we genuinely don't know the shape

  // msg.type                              // ❌ can't touch unknown unchecked
  if (
    typeof msg === "object" && msg !== null &&
    "type" in msg && typeof (msg as { type: unknown }).type === "string"
  ) {
    // narrowed enough to proceed safely
  }
}

// catch variables are unknown (good!) — errors aren't always Error objects:
try { risky(); }
catch (err) {
  const message = err instanceof Error ? err.message : String(err);
}
```

**Explanation:** Data from `JSON.parse`, network responses, and `catch` blocks is *actually* unknown at runtime — typing it `any` is a lie that defers crashes; `unknown` forces verification first. The manual checks are verbose, which is why real codebases use a schema validator (Topic 45) at these boundaries.

### Use case 2: assertions — sparingly, and the `!` escape hatch

```ts
const input = document.querySelector("#email") as HTMLInputElement;
input.value;                       // ✅ querySelector returns Element | null;
                                   //    you know more than the compiler here

const btn = document.querySelector("#save")!;   // ! asserts "not null" — same risk

// ❌ the abuse pattern: assertions instead of modeling
const user = {} as User;           // compiles! …and has none of User's fields
user.name.length;                  // 💥 runtime crash the compiler can't prevent
```

**Explanation:** An assertion is you telling the compiler "trust me" — correct when you hold knowledge it can't (the element's tag in your own HTML), dangerous when you're silencing a legitimate complaint. `{} as User` is the canonical abuse: it compiles and crashes. If you're asserting often, the types are wrong — fix the model instead. Treat each `as` and `!` as a small loan against runtime safety.

---

## 44. `tsconfig`, Strict Mode & the Toolchain

### Definition

`tsconfig.json` configures the compiler: which files, what output, and — most importantly — how strict the checking is. `"strict": true` enables the full suite (notably `strictNullChecks` and `noImplicitAny`) and should be on for every new project. `tsc` type-checks and/or compiles; in practice bundlers (Vite, esbuild) strip types fast and `tsc --noEmit` runs as the separate "check" step.

### Use case 1: a sensible modern config

```jsonc
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,                    // non-negotiable on new code
    "target": "ES2022",                // JS level to emit/assume
    "module": "NodeNext",              // proper ESM resolution in Node
    "moduleResolution": "NodeNext",
    "outDir": "dist",
    "noUncheckedIndexedAccess": true,  // arr[i] is T | undefined — honest!
    "skipLibCheck": true               // don't re-check node_modules' types
  },
  "include": ["src"]
}
```

```bash
npx tsc --noEmit     # type-check only — the command CI runs
```

**Explanation:** Without `strict`, TypeScript silently infers `any` everywhere and ignores `null` — you get the syntax of safety without the substance. `noUncheckedIndexedAccess` extends honesty to array indexing (`arr[5]` *might* be undefined). The split workflow — bundler transpiles for speed, `tsc --noEmit` checks for correctness in CI — is the standard setup.

### Use case 2: migrating a JS codebase incrementally

```jsonc
{
  "compilerOptions": {
    "allowJs": true,        // .js and .ts coexist
    "checkJs": true,        // even check the JS using JSDoc + inference
    "strict": false         // start loose…
    // then ratchet up: enable noImplicitAny → strictNullChecks → strict,
    // converting files to .ts as you touch them
  }
}
```

```js
// Even pure JS files get checking via JSDoc types:
/** @param {number} price @param {number} percent @returns {number} */
function applyDiscount(price, percent) { return price * (1 - percent / 100); }
```

**Explanation:** You don't rewrite a codebase to adopt TS — `allowJs` lets both live together, files convert one at a time, and JSDoc annotations give un-migrated JS real checking in the meantime. The ratchet rule: new code meets the strict bar; old code improves when touched. Most "we tried TS and gave up" stories skipped this incremental path.

---

## 45. TypeScript Meets the Real World: API Data & Third-Party Types

### Definition

The type system is erased at runtime — `fetch` responses, env vars, and DB rows arrive untyped no matter what you declare. The discipline: **validate at the boundary** (runtime check once, e.g. with a schema library like Zod), then trust types inside. Third-party packages bring types either bundled or via the `@types/*` packages from DefinitelyTyped.

### Use case 1: typed API data — the honest way

```ts
// ❌ a polite fiction — nothing checks the server actually sent this shape:
const user = (await res.json()) as User;

// ✅ schema validation (Zod): define once, get runtime check + static type
import { z } from "zod";

const UserSchema = z.object({
  id: z.number(),
  name: z.string(),
  email: z.string().email(),
});
type User = z.infer<typeof UserSchema>;        // the TS type, derived for free

async function fetchUser(id: number): Promise<User> {
  const res = await fetch(`/api/users/${id}`);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return UserSchema.parse(await res.json());   // throws clearly if shape is wrong
}
```

**Explanation:** `as User` can't catch the server renaming a field — you crash later, far from the cause. A schema is one definition yielding both the runtime validator and (via `z.infer`) the static type, so they can never drift. Validate where untyped data enters (API responses, request bodies, env config, queue messages); everything inside the boundary then deserves its types.

### Use case 2: types for third-party packages

```bash
npm install express
npm install -D @types/express     # express ships no types — community ones
npm install zod                   # zod ships its own — no @types needed
```

```ts
import type { Request, Response } from "express";   // type-only import — erased at build

// Augmenting a library's types (e.g. req.user from your auth middleware):
declare global {
  namespace Express {
    interface Request { user?: { id: number; role: string } }
  }
}
// now this type-checks everywhere:
app.get("/me", (req: Request, res: Response) => res.json(req.user));
```

**Explanation:** If imports show `any` or the editor complains a module has no types, you're missing an `@types/` dev dependency. `import type` makes explicit that an import exists only for the type-checker. Declaration merging (the `declare global` block) is how you teach the compiler about properties *your* middleware adds — the typed version of Topic 33's `req.user` pattern.

---

**Next:** [Part 8 — React Fundamentals](08-react-fundamentals.md)
