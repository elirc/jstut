# Part 16 — Advanced TypeScript

Companion to [Part 7](07-typescript-fundamentals.md). The type-level features you need to *read* library types (every hover tooltip in a modern codebase) and to model APIs precisely — standard material for mid-senior TS interviews.

---

## 96. Mapped Types & Key Remapping

### Definition

A **mapped type** iterates over a union of keys — usually `keyof T` — producing a new type per key: `{ [K in keyof T]: ... }`. Modifiers add/remove `?` and `readonly`. This is literally how the utility types you already use are built (`Partial`, `Readonly`, Topic 42); writing your own is the next step.

### Use case 1: build the utilities yourself (the interview ask)

```ts
type MyPartial<T>  = { [K in keyof T]?: T[K] };          // add ?
type MyRequired<T> = { [K in keyof T]-?: T[K] };         // -? REMOVES optionality
type MyReadonly<T> = { readonly [K in keyof T]: T[K] };
type MyPick<T, K extends keyof T> = { [P in K]: T[P] };

// A practical custom one — same shape, every field nullable:
type Nullable<T> = { [K in keyof T]: T[K] | null };
type DraftUser = Nullable<User>;     // a form where nothing is filled in yet
```

**Explanation:** Read `[K in keyof T]: T[K]` as a type-level `for...of`: for each key `K` of `T`, a property of type `T[K]` (indexed access — "the type of T's K property"). The `-?`/`-readonly` modifiers *strip* the flags. Being able to write `MyPartial` from memory is a common screening question because it proves you understand mapped iteration and indexed access rather than just consuming utilities.

### Use case 2: key remapping with `as`

```ts
// Generate a getters interface from a data shape:
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

interface User { id: number; name: string }
type UserGetters = Getters<User>;
// { getId: () => number; getName: () => string }

// Filter keys by VALUE type — keep only the string fields:
type StringKeysOnly<T> = {
  [K in keyof T as T[K] extends string ? K : never]: T[K];
};
type UserStrings = StringKeysOnly<{ id: number; name: string; bio: string }>;
// { name: string; bio: string }       (remapping a key to `never` deletes it)
```

**Explanation:** `as` inside a mapped type renames each key — combined with template literal types (Topic 98) it generates derived APIs (`getX`, `onXChange`, `setX`) that stay in sync with the source type automatically. The `never`-filtering trick is the standard idiom for "keep only keys whose values match a condition." These two patterns account for most of the intimidating types you hover over in libraries — once you can read them, library source stops being magic.

---

## 97. Conditional Types & `infer`

### Definition

A **conditional type** branches at the type level: `T extends U ? X : Y`. **`infer`** declares a type variable *inside* the condition, extracting a piece of a matched type — "if T is an array, give me its element type." Together they're the engine behind `ReturnType`, `Awaited`, `Parameters` — and the part of TS most often probed in senior interviews.

### Use case 1: extraction — building ReturnType and friends

```ts
type ElementOf<T>   = T extends (infer E)[] ? E : never;
type MyReturnType<F> = F extends (...args: any[]) => infer R ? R : never;
type UnwrapPromise<T> = T extends Promise<infer V> ? V : T;

type A = ElementOf<string[]>;                          // string
type B = MyReturnType<typeof JSON.parse>;              // any
type C = UnwrapPromise<Promise<User>>;                 // User
type D = UnwrapPromise<number>;                        // number — non-promise passthrough

// The practical payoff — type your API layer from its implementation:
async function fetchDashboard() {
  return { user: await getUser(), stats: await getStats() };
}
type DashboardData = Awaited<ReturnType<typeof fetchDashboard>>;
// the response type maintains ITSELF as fetchDashboard evolves
```

**Explanation:** `infer R` means "whatever type sits in this position, capture it as R." The `DashboardData` pattern is the everyday use: instead of hand-writing a response interface that drifts from the implementation, derive it — change the function, every consumer's type updates. `Awaited`, `ReturnType`, and `Parameters` are exactly these conditionals, shipped in the standard library.

### Use case 2: distribution over unions (the tricky part)

```ts
type ToArray<T> = T extends unknown ? T[] : never;
type R1 = ToArray<string | number>;     // string[] | number[]  — distributed!
                                         // NOT (string | number)[]

// This is how Exclude / Extract work:
type MyExclude<T, U> = T extends U ? never : T;
type Status = "active" | "deleted" | "banned";
type Visible = MyExclude<Status, "deleted">;   // "active" | "banned"
// each member is tested separately; matches become never and drop out

// Suppress distribution when you DON'T want it — wrap in a tuple:
type NoDistribute<T> = [T] extends [unknown] ? T[] : never;
type R2 = NoDistribute<string | number>;       // (string | number)[]
```

**Explanation:** When the checked type is a *naked* type parameter, the conditional applies to each union member independently and the results union back together — that's "distribution," and it's why `Exclude` can filter union members (non-matches survive, matches become `never` and vanish from the union). The `[T] extends [U]` wrapper is the standard trick to opt out. Interviewers use distribution to separate people who've memorized utilities from people who understand the machinery.

---

## 98. Template Literal Types

### Definition

Template literal types apply string-template syntax at the type level: `` type Greeting = `hello ${Name}` ``. Combined with unions (which distribute — every combination is generated) and the intrinsic helpers (`Capitalize`, `Uppercase`, ...), they type string *patterns*: route paths, event names, CSS values, key conventions.

### Use case 1: typed string patterns from unions

```ts
type Entity = "user" | "order";
type Action = "created" | "updated" | "deleted";
type EventName = `${Entity}:${Action}`;
// "user:created" | "user:updated" | ... — all 6 combinations, autocompleted

function on(event: EventName, handler: () => void) { /* ... */ }
on("order:created", h);     // ✅
on("order:exploded", h);    // ❌ compile error

type Margin = `${number}px` | `${number}rem`;
const m: Margin = "12px";   // ✅      const bad: Margin = "12";  // ❌
```

**Explanation:** Event-name strings are classic stringly-typed bug territory — a typo'd `"order:craeted"` subscribes to nothing, silently. The template type makes the *convention itself* checked and autocompleted, and it scales automatically: add `"invoice"` to `Entity` and three new valid event names exist everywhere. This is the type behind typed event emitters and typed route helpers in modern libraries.

### Use case 2: parsing strings at the type level — route params

```ts
// Extract :params from an Express-style path — recursive conditional + infer:
type PathParams<P extends string> =
  P extends `${string}:${infer Param}/${infer Rest}`
    ? { [K in Param | keyof PathParams<`/${Rest}`>]: string }
    : P extends `${string}:${infer Param}`
      ? { [K in Param]: string }
      : {};

function get<P extends string>(path: P, handler: (params: PathParams<P>) => void) {}

get("/users/:userId/orders/:orderId", (params) => {
  params.userId;       // ✅ string — derived FROM the path text
  params.orderId;      // ✅
  params.userid;       // ❌ compile error — no such param
});
```

**Explanation:** `infer` inside a template literal pattern-matches the string's structure, recursing through each segment — the compiler literally parses `"/users/:userId/orders/:orderId"` and synthesizes `{ userId: string; orderId: string }`. You'll write types like this rarely, but you *use* them daily: this exact technique powers typed routers (tRPC, Hono, TanStack Router) and Prisma's string-derived types — and walking through one is a credible senior interview answer to "what's the most advanced TS you understand?"

---

## 99. `as const`, `satisfies` & Branded Types

### Definition

Three precision tools. **`as const`** freezes a literal's types: arrays become readonly tuples, strings stay literal types instead of widening to `string`. **`satisfies`** checks a value against a type *without* changing its inferred type — validation without widening. **Branded types** make structurally identical types (two `string` IDs) incompatible on purpose.

### Use case 1: `as const` — stop the widening

```ts
const ROLES = ["admin", "editor", "viewer"] as const;
// without as const: string[]      with: readonly ["admin", "editor", "viewer"]

type Role = (typeof ROLES)[number];        // "admin" | "editor" | "viewer"
// ONE runtime array → derived union type → validation + types stay in sync:
const isRole = (s: string): s is Role => (ROLES as readonly string[]).includes(s);

const config = { env: "prod", retries: 3 } as const;
// { readonly env: "prod"; readonly retries: 3 } — exact literals preserved
```

**Explanation:** TS normally widens (`"admin"` → `string`) because most variables get reassigned; `as const` says "this is exactly, permanently these values." The `ROLES`-array-to-union pattern is the standard way to have one source of truth serve runtime (iteration, validation) *and* the type system — the counterpart of Zod's `z.infer` (Topic 45) for simple cases, and the practical replacement for most `enum` uses.

### Use case 2: `satisfies` and brands

```ts
// satisfies: validate the shape, KEEP the precise inference:
const palette = {
  primary: "#0055ff",
  danger: [255, 0, 0],
} satisfies Record<string, string | [number, number, number]>;

palette.danger.map(c => c / 255);   // ✅ TS knows danger is the TUPLE
// with `: Record<...>` annotation instead, danger would be string | tuple — map() errors

// Branded types: stop mixing up same-shaped values:
type UserId  = number & { readonly __brand: "UserId" };
type OrderId = number & { readonly __brand: "OrderId" };
const userId = (n: number) => n as UserId;     // cast at the boundary, once

function getOrdersFor(id: UserId) { /* ... */ }
declare const oid: OrderId;
getOrdersFor(oid);                  // ❌ compile error — right shape, wrong MEANING
getOrdersFor(userId(7));            // ✅
```

**Explanation:** The `satisfies` distinction — *check against* a type vs *become* that type — fixes a real annoyance: annotations widen your carefully specific values; `satisfies` validates while preserving them (config objects are its home turf). Brands solve the opposite problem: TS is structural, so `UserId` and `OrderId` as plain `number`s are interchangeable — and `getOrdersFor(orderId)` is a real bug class. The phantom `__brand` property exists only at the type level (zero runtime cost) and makes the compiler enforce *semantic* distinctions.

---

## 100. Function Overloads & Advanced Generics

### Definition

**Overloads** declare multiple call signatures for one implementation — different argument patterns yielding different return types. Advanced generic technique centers on *placement* (put the type parameter where inference can grab it), constraints with defaults, and knowing when a union parameter beats an overload.

### Use case 1: overloads — when the return type depends on the call

```ts
// Signatures (what callers see), most specific first:
function parseInput(input: string): ParsedQuery;
function parseInput(input: string[]): ParsedQuery[];
// Implementation (must cover all signatures; its own signature is hidden):
function parseInput(input: string | string[]): ParsedQuery | ParsedQuery[] {
  return Array.isArray(input) ? input.map(parseOne) : parseOne(input);
}

const one = parseInput("a=1");            // ParsedQuery     — not a union!
const many = parseInput(["a=1", "b=2"]);  // ParsedQuery[]

// The DOM types you use daily are overloads:
// createElement("div") → HTMLDivElement;  createElement("a") → HTMLAnchorElement
```

**Explanation:** A single union signature would return `ParsedQuery | ParsedQuery[]`, forcing every caller to narrow — overloads give each call pattern its precise result. Order matters (TS picks the first matching signature), and the implementation signature is invisible to callers. Use them only when *return type varies by argument*; if just the inputs vary, one union parameter is simpler. Often a generic does the job with less ceremony — `createElement<K extends keyof HTMLElementTagNameMap>` style mappings replace long overload lists.

### Use case 2: generics that infer well

```ts
// ✅ K is inferred FROM the argument — precise key checking + return type:
function pluck<T, K extends keyof T>(items: T[], key: K): T[K][] {
  return items.map(item => item[key]);
}
const names = pluck(users, "name");     // string[]
pluck(users, "nmae");                    // ❌ typo caught — K must be a real key

// Generic defaults — usable before/without explicit args:
interface ApiResponse<T = unknown> { data: T; status: number }
const raw: ApiResponse = { data: somethingUnknown, status: 200 };  // T defaults

// Common mistake — a type parameter used ONCE is usually pointless:
function logIt<T>(value: T): void { console.log(value); }   // 🤔 just use unknown
```

**Explanation:** `K extends keyof T` is the workhorse constraint of typed data access — it ties one parameter's *valid values* to another parameter's *type*, giving autocomplete and typo-catching for key arguments (Topic 42's `getSetting` was this pattern). The design heuristics worth internalizing: a type parameter earns its place by *connecting* two positions (argument↔argument or argument↔return); used once, replace it with `unknown`. Defaults (`<T = unknown>`) keep generic types ergonomic for callers who don't care yet.

---

**Next:** [Part 17 — Advanced React](17-advanced-react.md) · **Back to:** [Table of Contents](README.md)
