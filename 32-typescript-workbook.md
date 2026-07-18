# TypeScript Workbook — Build the Fundamentals

Seven exercises with hint ladders, full solutions, and explanations. Use the [TS Playground](https://www.typescriptlang.org/play) with `strict` on. The goal each time: make illegal states fail to *compile*.

---

## Exercise 1 — Type a Domain From Scratch

**Task:** Model a task tracker: a `Task` has an id, title, optional description, a status (todo/doing/done), creation date, and tags. Then write `createTask(title, tags?)` that produces a valid new task, and make `id` and `createdAt` impossible to modify after creation.

<details><summary>Hints</summary>

1. Status: a literal union, not `string`.
2. Impossible to modify → `readonly`.
3. `createTask` supplies defaults: status `"todo"`, empty tags, `crypto.randomUUID()`, `new Date()`.
</details>

**Solution:**

```ts
type Status = "todo" | "doing" | "done";

interface Task {
  readonly id: string;
  title: string;
  description?: string;
  status: Status;
  readonly createdAt: Date;
  tags: string[];
}

function createTask(title: string, tags: string[] = []): Task {
  return {
    id: crypto.randomUUID(),
    title,
    status: "todo",
    createdAt: new Date(),
    tags,
  };
}

const t = createTask("Learn TS");
t.status = "doing";        // ✅ legal transition
t.status = "blocked";      // ❌ compile error — not a Status
t.id = "fake";             // ❌ compile error — readonly
```

**Why it works:** the type *is* the spec: every illegal value (`"blocked"`, mutated `id`) is now a red squiggle instead of a code-review catch. `description?` makes absence legal and forces handlers to deal with `string | undefined`. Note `createTask` centralizes construction — invariants live in one place, and adding a field later means the compiler lists every construction site that needs updating.

**Extension:** add `type TaskPatch = Partial<Pick<Task, "title" | "description" | "status" | "tags">>` and `updateTask(task: Task, patch: TaskPatch): Task` returning a new object (spread). Notice you *can't* accidentally allow `id` in the patch.

---

## Exercise 2 — Narrow Unknown Input Honestly

**Task:** You receive `payload: unknown` from a webhook. It *should* be `{ type: "user.created", user: { id: number; email: string } }`. Write `parseWebhook(payload)` that returns the typed event or `null` — no `as`, no `any`.

<details><summary>Hints</summary>

1. You must check shape at runtime: `typeof`, `!== null`, `in`.
2. Write a type guard returning `payload is WebhookEvent`.
3. Each nested level needs its own object check before reaching in.
</details>

**Solution:**

```ts
interface WebhookEvent {
  type: "user.created";
  user: { id: number; email: string };
}

function isWebhookEvent(x: unknown): x is WebhookEvent {
  if (typeof x !== "object" || x === null) return false;
  if (!("type" in x) || x.type !== "user.created") return false;
  if (!("user" in x)) return false;

  const user = (x as { user: unknown }).user;
  return (
    typeof user === "object" && user !== null &&
    "id" in user && typeof (user as { id: unknown }).id === "number" &&
    "email" in user && typeof (user as { email: unknown }).email === "string"
  );
}

function parseWebhook(payload: unknown): WebhookEvent | null {
  return isWebhookEvent(payload) ? payload : null;
}

const evt = parseWebhook(JSON.parse(body));
if (evt) console.log(evt.user.email);     // fully typed — earned, not asserted
```

**Why it works:** `unknown` forces the verification; the guard's `x is WebhookEvent` return type teaches the compiler that a `true` result means the shape holds. Every property is checked before use — tedious, which is the honest cost of trusting external data. The narrow `as { user: unknown }` casts step *down* to unknown for further checking (safe), never *up* to the target type (a lie).

**The payoff line:** this tedium is exactly why Zod exists — `WebhookSchema.safeParse(payload)` replaces the whole guard, and `z.infer` writes the interface. Do it by hand once so the library isn't magic.

---

## Exercise 3 — Discriminated-Union State Machine

**Task:** Model a file upload: `idle` → `uploading (progress%)` → `success (url)` or `failure (error, retryCount)`. Write `render(state)` (exhaustive) and `transition` helpers that make illegal moves uncompilable — e.g., you can't read `url` while uploading.

<details><summary>Hints</summary>

1. One `status` literal per state; attach each state's data only to its variant.
2. `render`: switch on `status` with a `never` default.
3. Transitions: functions that take *specific* variants — `succeed(s: Uploading): Success`.
</details>

**Solution:**

```ts
type UploadState =
  | { status: "idle" }
  | { status: "uploading"; progress: number }
  | { status: "success"; url: string }
  | { status: "failure"; error: string; retryCount: number };

function render(s: UploadState): string {
  switch (s.status) {
    case "idle":      return "Drop a file";
    case "uploading": return `Uploading… ${s.progress}%`;
    case "success":   return `Done: ${s.url}`;
    case "failure":   return `Failed (${s.retryCount}×): ${s.error}`;
    default: {
      const exhaustive: never = s;
      throw new Error(`Unhandled state ${JSON.stringify(exhaustive)}`);
    }
  }
}

// Transitions accept only the states they're legal FROM:
const start   = (_: Extract<UploadState, { status: "idle" | "failure" }>): UploadState =>
  ({ status: "uploading", progress: 0 });
const succeed = (_: Extract<UploadState, { status: "uploading" }>, url: string): UploadState =>
  ({ status: "success", url });

declare const s: UploadState;
if (s.status === "uploading") succeed(s, "https://...");  // ✅
// succeed(s, "...")  // ❌ without the check — could be idle/failure
```

**Why it works:** `progress` exists only while uploading, `url` only on success — the *type system* enforces what comments used to beg for. The `never` default future-proofs `render`. `Extract<Union, {status: ...}>` selects variants by their tag, letting transition functions demand callers prove the current state first (the `if` narrows, then the call compiles). This exact shape is Topic 51's fetch state and Topic 101's reducer actions — learn it once, use it everywhere.

---

## Exercise 4 — Generic `pick` and `groupBy`, Fully Typed

**Task:** (a) `pick(obj, keys)` returning an object with only those keys — `pick(user, ["id", "name"])` must type as `{ id: number; name: string }`, and a wrong key must not compile. (b) Type the JS workbook's `groupBy` generically.

<details><summary>Hints</summary>

1. Two parameters: `T` and `K extends keyof T`; return `Pick<T, K>`.
2. Accept `keys: K[]`; build with `Object.fromEntries` (one cast at the end is acceptable — explain why).
3. groupBy: `<T, K extends PropertyKey>(items: T[], fn: (t: T) => K): Record<K, T[]>`.
</details>

**Solution:**

```ts
function pick<T extends object, K extends keyof T>(obj: T, keys: K[]): Pick<T, K> {
  return Object.fromEntries(
    keys.map(k => [k, obj[k]])
  ) as Pick<T, K>;          // fromEntries returns a loose type; we KNOW better here
}

const user = { id: 1, name: "Ada", password: "pw" };
const dto = pick(user, ["id", "name"]);   // { id: number; name: string }
dto.password;                              // ❌ compile error — not picked
pick(user, ["email"]);                     // ❌ compile error — not a key

function groupBy<T, K extends PropertyKey>(
  items: T[],
  keyFn: (item: T) => K
): Record<K, T[]> {
  const out = {} as Record<K, T[]>;
  for (const item of items) {
    const k = keyFn(item);
    (out[k] ??= []).push(item);
  }
  return out;
}

const byStatus = groupBy(tasks, t => t.status);
// Record<"todo" | "doing" | "done", Task[]> — keys derived from the callback!
```

**Why it works:** `K extends keyof T` is the load-bearing constraint — it checks the key *arguments* and powers the precise `Pick<T, K>` return. The `as` at the end is the honest kind: `Object.fromEntries`' library type is looser than what we provably built; the cast records that judgment in one audited spot rather than infecting callers. In `groupBy`, `K extends PropertyKey` (string|number|symbol) lets the *callback's return type* drive the result keys — note how `byStatus` got the exact literal-union keys for free.

---

## Exercise 5 — Type-Safe API Client (boundaries, Awaited, Zod-style)

**Task:** Write `getJson<T>(url, validate)` where `validate: (x: unknown) => T` — so every call site must say how raw JSON becomes a `T`. Then build `getUser(id)` on top, and derive `User` from the validator rather than writing it twice.

<details><summary>Hints</summary>

1. `res.json()` should be typed `unknown`, not `any` — annotate it.
2. The validator is just Exercise 2's guard turned into parse-or-throw.
3. `type User = ReturnType<typeof parseUser>` — single source of truth.
</details>

**Solution:**

```ts
async function getJson<T>(url: string, validate: (x: unknown) => T): Promise<T> {
  const res = await fetch(url);
  if (!res.ok) throw new Error(`HTTP ${res.status} for ${url}`);
  const raw: unknown = await res.json();      // honest type for foreign data
  return validate(raw);                        // T is EARNED here
}

function parseUser(x: unknown) {
  if (typeof x !== "object" || x === null) throw new Error("not an object");
  const o = x as Record<string, unknown>;
  if (typeof o.id !== "number" || typeof o.name !== "string")
    throw new Error("bad user shape");
  return { id: o.id, name: o.name };           // narrowed by the checks above
}

type User = ReturnType<typeof parseUser>;      // { id: number; name: string }

const getUser = (id: number) => getJson(`/api/users/${id}`, parseUser);

const u = await getUser(1);    // u: User — typed because it was VERIFIED
```

**Why it works:** the generic parameter `T` is *produced by the validator*, not asserted — `getJson` cannot be called without saying how to verify the shape, making the unsafe path (`as User`) structurally unavailable. `ReturnType<typeof parseUser>` derives the type from the one function that defines the shape: change the parser, the type follows. With Zod this whole file shrinks to `const User = z.object({...}); type User = z.infer<typeof User>; UserSchema.parse(raw)` — same architecture, less typing.

---

## Exercise 6 — Build Your Own Utility Types

**Task:** Without using the built-ins, implement: `MyPartial<T>`, `MyReadonly<T>`, `MyPick<T, K>`, `MyRecord<K, V>`, `Nullable<T>` (every field `| null`), and `MyReturnType<F>`. Verify each against the real one.

<details><summary>Hints</summary>

1. The first four are mapped types: `[K in keyof T]` with modifiers.
2. `MyRecord`: map over `K in K` where `K extends PropertyKey`.
3. `MyReturnType` needs a conditional + `infer`.
</details>

**Solution:**

```ts
type MyPartial<T>  = { [K in keyof T]?: T[K] };
type MyReadonly<T> = { readonly [K in keyof T]: T[K] };
type MyPick<T, K extends keyof T> = { [P in K]: T[P] };
type MyRecord<K extends PropertyKey, V> = { [P in K]: V };
type Nullable<T>   = { [K in keyof T]: T[K] | null };
type MyReturnType<F> = F extends (...args: any[]) => infer R ? R : never;

// Verification — these should all be assignable both ways:
type T1 = MyPartial<{ a: number; b: string }>;     // { a?: number; b?: string }
type T2 = Nullable<{ a: number }>;                  // { a: number | null }
type T3 = MyReturnType<() => Date>;                 // Date
```

**Why it works:** read `[K in keyof T]: T[K]` as a loop: *for each key K of T, a property of T's type at K* — then each utility is one tweak: add `?`, add `readonly`, restrict the key set, replace the value type, union with `null`. `MyReturnType` shows the other primitive: a conditional that pattern-matches "is F a function?" and captures the return slot with `infer R`. Build these once by hand and every hover-tooltip hieroglyph in library code decomposes into these two moves.

**Extension:** `MyOmit<T, K> = MyPick<T, Exclude<keyof T, K>>` — and implement `Exclude` too (`T extends U ? never : T`), noting it relies on union distribution.

---

## Exercise 7 — Migrate a JS Module (the realistic one)

**Task:** Convert this JavaScript to strict TypeScript. Preserve behavior; let the types surface the two latent bugs.

```js
// cart.js
export function totalWithDiscount(cart, discountCode) {
  let total = 0;
  for (const item of cart.items) total += item.price * item.qty;
  if (discountCode == "SAVE10") total = total * 0.9;
  if (cart.coupon) total -= cart.coupon.amount;
  return total.toFixed(2);
}
```

<details><summary>Hints</summary>

1. Define `Item`, `Coupon`, `Cart` interfaces — which fields are optional?
2. What's the actual return type of the original? Is that what callers expect?
3. `==` vs `===`; and what if `discountCode` is undefined?
</details>

**Solution:**

```ts
interface Item { price: number; qty: number }
interface Coupon { amount: number }
interface Cart {
  items: Item[];
  coupon?: Coupon;                       // optional — was the truthiness check
}

export function totalWithDiscount(cart: Cart, discountCode?: string): number {
  let total = cart.items.reduce((sum, i) => sum + i.price * i.qty, 0);

  if (discountCode === "SAVE10") total *= 0.9;
  if (cart.coupon) total -= cart.coupon.amount;   // narrowing handles undefined

  return Math.round(total * 100) / 100;           // BUG 1 fixed: was a STRING
}
```

**Why it works — and the bugs:** **Bug 1:** `toFixed` returns a `string`; the original silently handed callers `"42.30"`, and somewhere downstream `total + shipping` became `"42.305"`. Annotating the return `number` made the compiler refuse `toFixed` — types surfaced a real production-class bug. **Bug 2:** `discountCode == "SAVE10"` with `==` invited coercion surprises and the parameter could be missing entirely; the typed signature (`discountCode?: string`) plus `===` makes both explicit. Meanwhile `coupon?:` documents what the old truthy-check *implied*, and the narrowing inside `if (cart.coupon)` proves the access is safe. This is the migration experience in miniature: most of the work is *writing down what the code already believed* — and the compiler pays you back by finding where the beliefs were false.

---

## What to do next

- Redo 3 and 6 from memory in a few days — discriminated unions and mapped types are the two muscles worth overtraining.
- Take the JS workbook's emitter (Exercise 8 there) and type it fully: `on<E extends keyof Events>(event: E, fn: (payload: Events[E]) => void)` — a typed event map is the capstone that combines literal keys, generics, and lookups.
